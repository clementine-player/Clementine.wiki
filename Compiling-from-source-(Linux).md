## Introduction

You probably don't need to compile Clementine yourself. [We already provide downloads](http://www.clementine-player.org/downloads) for Debian, Ubuntu, Fedora, Windows and macOS. If you don't want to use one of the above packages, or you want to compile the latest version of Clementine from git, then read on.

The instructions below are for Linux. The Ubuntu and Fedora package lists follow the `test` and Fedora jobs in [`.github/workflows/all.yml`](https://github.com/clementine-player/Clementine/blob/master/.github/workflows/all.yml), which build Clementine on every change. If they stop working, check that file: it is the source of truth. Compiling for [Windows](https://github.com/clementine-player/Clementine/wiki/Compiling-from-Source-(Windows)) or [macOS](https://github.com/clementine-player/Clementine/wiki/Compiling-from-Source-(macOS)) is a little more complicated.

## Prerequisites

You need CMake and the development packages for these libraries:

* boost
* gettext
* libgstreamer
* libgstreamer-plugins-base
* libglib2.0
* Qt 6, with its Qt5Compat module
* taglib
* libfftw3
* libchromaprint
* GLEW
* libsqlite3
* libprotobuf and protobuf-compiler
* libgpod (optional, for iPod support)
* libplist (optional, for iPod support)
* libusbmuxd (optional, for iPod support)
* libmtp (optional, for MTP support)
* libgio (optional, for various device support)
* libcdio (optional, for CD support)
* libcrypto++
* libsparsehash (optional, for Google Drive/Dropbox/Box/Skydrive support)
* libpulse (optional, for choosing output devices)

On Ubuntu:

    sudo apt-get install -y cmake g++ gettext git \
                    libasound2-dev libboost-dev libboost-serialization-dev \
                    libcdio-cdda2 libcdio-dev libchromaprint-dev libcrypto++-dev libdbus-1-dev \
                    libfftw3-dev libgl1-mesa-dev libglew-dev libglx-dev libgpod-dev \
                    libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
                    gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad \
                    libmtp-dev libplist-dev libprotobuf-dev protobuf-compiler libpulse-dev \
                    libsparsehash-dev libsqlite3-dev libtag1-dev libusbmuxd-dev libx11-dev libxcb1-dev \
                    qt6-base-dev qt6-base-private-dev qt6-l10n-tools qt6-tools-dev qt6-tools-dev-tools \
                    libqt6core5compat6-dev libqt6opengl6-dev

Other recent Ubuntu and Debian releases need much the same packages.

On Fedora:

    sudo dnf install --assumeyes \
      @development-tools gcc-c++ cmake git gettext pkgconfig \
      alsa-lib-devel boost-devel cryptopp-devel dbus-devel fftw-devel glew-devel \
      gstreamer1-devel gstreamer1-plugins-base-devel \
      libcdio-devel libchromaprint-devel libgpod-devel libmtp-devel libnotify-devel \
      libX11-devel libxcb-devel mesa-libGL-devel \
      protobuf-compiler protobuf-devel pulseaudio-libs-devel sparsehash-devel sqlite-devel taglib-devel \
      qt6-linguist qt6-qt5compat-devel qt6-qtbase-devel qt6-qtbase-private-devel qt6-qttools-devel \
      qtsingleapplication-qt6-devel qtsinglecoreapplication-qt6-devel


You can also optionally install ccache, to speed up compilation in some cases.
On Ubuntu:

    sudo apt-get install ccache

## Compiling

This is the easy bit!
If bin directory doesn't exist you might want to create it.

    cd bin
    cmake ../
    make -j$(nproc)
    sudo make install

If you wish to have debug symbols, use

    cmake  -DCMAKE_BUILD_TYPE=Debug ../

instead of

    cmake ../

It's a good idea to run cmake from a **separate build directory** like demonstrated above because it avoids cluttering the source directories with generated files, and it lets you completely wipe the build files with `rm -rf bin/*`. There's an empty `bin` directory provided for you already for this purpose.
