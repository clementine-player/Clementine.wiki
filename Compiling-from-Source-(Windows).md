These instructions follow the `build_mingw` job in [`.github/workflows/all.yml`](https://github.com/clementine-player/Clementine/blob/master/.github/workflows/all.yml), which builds the official Windows installer on a `windows-latest` runner. If they stop working, check that file: it is the source of truth.

Clementine is built natively on Windows with [MSYS2](https://www.msys2.org/)'s **CLANG64** environment: clang, lld and libc++, linking against the Universal C Runtime. It's 64-bit only.

## 1. Install MSYS2

Install MSYS2 from [msys2.org](https://www.msys2.org/), then open the **MSYS2 CLANG64** shell from the Start menu. Run every command below in that shell unless it says otherwise, and bring MSYS2 up to date first:

```
pacman -Syu
```

If it closes the shell to finish updating, open the CLANG64 shell again and run `pacman -Syu` once more.

## 2. Install the dependencies

```
pacman -S --needed \
  base-devel git \
  mingw-w64-clang-x86_64-toolchain \
  mingw-w64-clang-x86_64-cmake \
  mingw-w64-clang-x86_64-ninja \
  mingw-w64-clang-x86_64-ntldd \
  mingw-w64-clang-x86_64-pkgconf \
  mingw-w64-clang-x86_64-qt6-base \
  mingw-w64-clang-x86_64-qt6-5compat \
  mingw-w64-clang-x86_64-qt6-tools \
  mingw-w64-clang-x86_64-qt6-svg \
  mingw-w64-clang-x86_64-taglib \
  mingw-w64-clang-x86_64-boost \
  mingw-w64-clang-x86_64-protobuf \
  mingw-w64-clang-x86_64-sqlite3 \
  mingw-w64-clang-x86_64-glew \
  mingw-w64-clang-x86_64-fftw \
  mingw-w64-clang-x86_64-chromaprint \
  mingw-w64-clang-x86_64-libcdio \
  mingw-w64-clang-x86_64-sparsehash \
  mingw-w64-clang-x86_64-gettext \
  mingw-w64-clang-x86_64-gstreamer \
  mingw-w64-clang-x86_64-gst-plugins-base \
  mingw-w64-clang-x86_64-gst-plugins-good \
  mingw-w64-clang-x86_64-gst-plugins-bad \
  mingw-w64-clang-x86_64-gst-plugins-ugly \
  mingw-w64-clang-x86_64-gst-libav
```

For MTP device support, also install `mingw-w64-clang-x86_64-libmtp`. Without it, CMake just turns MTP support off. iPod support isn't available: libgpod isn't packaged for CLANG64. `mingw-w64-clang-x86_64-ccache` is optional, and speeds up rebuilds.

## 3. Get the source

```
git clone https://github.com/clementine-player/Clementine.git
cd Clementine
```

### (Optional) Download visualisation presets

Without presets, the projectM visualisations fall back to a single built-in preset. To include the same presets as the release builds:

```
PRESETS_SHA=0180df21f5e0bd39b9060cc5de420ed2f1f9e509
git init -q 3rdparty/libprojectm/presets-cream
git -C 3rdparty/libprojectm/presets-cream fetch -q --depth=1 \
  https://github.com/projectM-visualizer/presets-cream-of-the-crop.git \
  "$PRESETS_SHA"
git -C 3rdparty/libprojectm/presets-cream checkout -q FETCH_HEAD
rm -rf 3rdparty/libprojectm/presets-cream/.git
```

## 4. Build

```
cd bin
cmake .. -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build .
```

This builds `bin/clementine.exe`. In the CLANG64 shell, where MSYS2's libraries are on the path, you can run it from there:

```
./clementine.exe
```

## 5. (Optional) Make the installer

To run Clementine outside MSYS2, or to make an installer, gather the program, its Qt and GStreamer plugins, and every DLL they need in `dist/windows`, as CI does. From the source directory:

```
cd dist/windows
cp ../../bin/*.exe ../../bin/projectm-presets.rcc .

mkdir -p platforms styles imageformats tls gio-modules gstreamer-plugins
cp /clang64/share/qt6/plugins/platforms/qwindows.dll platforms/
cp /clang64/share/qt6/plugins/styles/qmodernwindowsstyle.dll styles/
cp /clang64/share/qt6/plugins/imageformats/{qgif,qjpeg,qsvg}.dll imageformats/
cp /clang64/share/qt6/plugins/tls/qschannelbackend.dll tls/
cp /clang64/lib/gio/modules/libgiognutls.dll gio-modules/
cp /clang64/lib/gstreamer-1.0/*.dll gstreamer-plugins/

# Every DLL from /clang64/bin that the program or its plugins load
for f in *.exe platforms/*.dll styles/*.dll imageformats/*.dll tls/*.dll \
    gio-modules/*.dll gstreamer-plugins/*.dll; do
  ntldd -R "$f"
done | grep '=>' | awk '{print $3}' | grep -i 'clang64[\\/]bin[\\/]' \
  | sed 's/^.*[\\/]//' | sort -u | while read -r dll; do
  cp -n "/clang64/bin/$dll" .
done
```

The DLLs are found from the binaries themselves, rather than listed by name, because MSYS2's package versions change with every update. The plugins are included in the search because a plugin can need a DLL that nothing else uses. If it's missing, GStreamer silently drops that one plugin.

To check that the packaged app plays, run the same smoke test as CI:

```
./clementine.exe --play-and-exit 30 ../../tests/data/beep.mp3
echo $?
```

Exit code `0` means the file played.

The installer is made with [NSIS](https://nsis.sourceforge.io/). Install it, then, from a Windows command prompt or PowerShell (not the MSYS2 shell) in `dist\windows`:

```
makensis clementine.nsi
```

CMake wrote `clementine.nsi` there when you configured the build. It makes `ClementineSetup-<version>.exe` in the same directory.
