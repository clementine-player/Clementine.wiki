These instructions follow the `build_mac` job in [`.github/workflows/all.yml`](https://github.com/clementine-player/Clementine/blob/master/.github/workflows/all.yml), which builds the official macOS DMG on a `macos-26` runner. If they stop working, check that file: it is the source of truth.

Both Apple Silicon and Intel Macs are supported. The commands below use `brew --prefix`, so you don't need to hard-code `/opt/homebrew` or `/usr/local`.

## 1. Install the tools

Install the Xcode command line tools and [Homebrew](https://brew.sh):

```
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## 2. Get the source and install dependencies

The repository includes a `Brewfile` that lists every dependency, including Qt 6, GStreamer and its plugins, Boost, protobuf, chromaprint, fftw and libmtp. Install them all with `brew bundle`:

```
git clone https://github.com/clementine-player/Clementine
cd Clementine
brew bundle
```

`brew bundle` also upgrades any Homebrew packages you already have installed that depend on these formulae, so don't be surprised if it upgrades unrelated tools as well. To stop it deleting the old versions afterwards, set `HOMEBREW_NO_INSTALL_CLEANUP=1`.

## 3. (Optional) Download visualisation presets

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

## 4. Configure

```
cd bin
BREW_PREFIX="$(brew --prefix)"
cmake .. \
  -Wno-dev \
  -DCMAKE_BUILD_TYPE=Release \
  -DENABLE_LIBGPOD=OFF \
  -DCMAKE_PREFIX_PATH="${BREW_PREFIX}/opt/qt" \
  -DGETTEXT_MSGMERGE_EXECUTABLE="${BREW_PREFIX}/opt/gettext/bin/msgmerge" \
  -DGETTEXT_MSGFMT_EXECUTABLE="${BREW_PREFIX}/opt/gettext/bin/msgfmt" \
  -DGETTEXT_XGETTEXT_EXECUTABLE="${BREW_PREFIX}/opt/gettext/bin/xgettext"
```

## 5. Build

```
make install -j$(sysctl -n hw.ncpu)
make dmg -j$(sysctl -n hw.ncpu)
```

* `make install` doesn't install anything into your system. It compiles Clementine and copies the icon, `qt.conf` and certificates into `bin/clementine.app/Contents/Resources`, plus the presets if you downloaded them.
* `make dmg` re-signs the app bundle and packages it as `bin/clementine-<version>.dmg`.

If you only want to run Clementine locally, you can skip the DMG and run `make sign` instead. `make install` adds files to the bundle after it has been signed, and `make sign` fixes the signature.

Every build copies the Homebrew libraries and GStreamer plugins into the bundle (`dist/macdeploy.py`) and then signs it. When no signing identity is configured, the signature is ad-hoc. Apple Silicon won't launch an app with a broken signature, so this happens even for local builds.

The build prints a lot of output you can ignore:

* Many `install_name_tool: warning: changes being made to the file will invalidate the code signature` messages appear. These are expected, because the bundle is re-signed straight afterwards.
* `hdiutil` shows a deprecation warning while it creates the DMG.

## 6. Run

```
./clementine.app/Contents/MacOS/clementine
```

To check that playback works, run the same smoke test as CI:

```
./clementine.app/Contents/MacOS/clementine --play-and-exit 30 ../tests/data/beep.mp3
echo $?
```

Exit code `0` means the file played. The console will also show some `QObject: Cannot create children for a parent that is in a different thread` warnings, which don't affect the result.

To check that the bundle's signature is valid, run:

```
codesign --verify --deep --strict clementine.app
```

## Signing and notarisation (maintainers only)

You don't need a certificate. An ad-hoc-signed build runs fine on the Mac that built it. To make a DMG that runs on other Macs, pass `-DAPPLE_DEVELOPER_ID="Developer ID Application: Name (TEAMID)"` and `-DAPPLE_NOTARIZE_API_KEY_PATH=/path/to/api_key.json` to `cmake`, then run `make notarize-dmg` after `make dmg`. See [`dist/CODE_SIGNING.md`](https://github.com/clementine-player/Clementine/blob/master/dist/CODE_SIGNING.md) for how CI sets this up.
