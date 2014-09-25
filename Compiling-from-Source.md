## Introduction

You probably don't need to compile Clementine yourself. [We already provide downloads](http://www.clementine-player.org/downloads) for Debian, Ubuntu, Fedora, Windows and Mac OS X. If you don't want to use one of the above packages, or you want to compile the latest version of Clementine from git, then read on.

The instructions below are for Linux. Compiling for [Windows](https://github.com/clementine-player/Clementine/wiki/Compiling-from-Source-(Windows)) or [Mac OS X](https://github.com/clementine-player/Clementine/wiki/Compiling-from-Source-(Mac-OS-X)) is a little more complicated.

## Prerequisites

You need CMake and the development packages for these libraries:

* boost
* gettext
* libgstreamer
* libgstreamer-plugins-base
* liblastfm
* Qt 4
* taglib
* libfftw3 or libchromaprint
* GLEW
* libqjson
* libsqlite3
* libprotobuf and protobuf-compiler
* libgpod (optional, for iPod support)
* libplist (optional, for iPod support)
* libusbmuxd (optional, for iPod support)
* libmtp (optional, for MTP support)
* libgio (optional, for various device support)
* libcdio (optional, for CD support)
* libspotify (optional, for Spotify support)
* libqca (optional, for Spotify support)
* libsparsehash (optional, for Google Drive/Dropbox/Box/Ubuntu One/Skydrive support)
* libpulse (optional, for choosing output devices)

On Ubuntu you can install everything you need with:

    sudo apt-get install liblastfm-dev libtag1-dev gettext libboost-dev \
        libboost-serialization-dev libqt4-dev qt4-dev-tools libqt4-opengl-dev \
        cmake libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
        libglew1.5-dev libqjson-dev libgpod-dev libplist-dev \
        libusbmuxd-dev libmtp-dev libcdio-dev \
        protobuf-compiler libprotobuf-dev libqca2-dev libqca2-plugin-ossl \
        libfftw3-dev libsparsehash-dev libsqlite3-dev libpulse-dev \
        libqtwebkit-dev

On Fedora:

    su -c "yum install gcc-c++ liblastfm-devel taglib-devel gettext boost-devel \
        qt-devel cmake gstreamer1-devel gstreamer1-plugins-base-devel glew-devel \
        libgpod-devel qjson-devel libplist-devel \
        usbmuxd-devel libmtp-devel protobuf-devel protobuf-compiler qca2-devel \
        llibcdio-devel qca-ossl fftw-devel sparsehash-devel sqlite-devel \
        pulseaudio-libs-devel libqtwebkit-dev sha2-devel"

On openSUSE:

    sudo zypper install cmake libqt4-devel gcc gcc-c++ boost-devel liblastfm-devel \
        gettext-tools glew-devel taglib-devel gstreamer-1_0-devel \
        gstreamer-1_0-plugins-base-devel libmtp-devel ligpod-devel \
        libqjson-devel libplist-devel \
        libusbmuxd-devel libcdio-devel fftw3-devel protobuf-devel \
        libprotobuf-lite6 sqlite-devel libpulse-devel libqtwebkit-dev

On Mandriva:

    su -c "urpmi gcc-c++ gcc libqt4-devel cmake libtaglib-devel boost-devel gettext \
        liblastfm-devel libgstreamer-devel libgstreamer-plugins-base-devel \
        libglew-devel libqjson-devel libgpod-devel \
        libplist-devel libmtp-devel libusbmuxd-devel qt4-linguist libcdio-devel \
        fftw3-devel sqlite-devel libqtwebkit-dev"

On Pardus:

    sudo pisi it boost-devel gettext-devel gstreamer-devel liblastfm-devel \
        taglib-devel qt-devel cmake gst-plugins-base-devel glew-devel \
        libqjson-devel libgpod-devel libplist-devel \
        usbmuxd-devel libmtp-devel glibc-devel pkgconfig \
        libxml2-devel libusb-devel glib2-devel sqlite-devel \
        libcdio-devel libX11-devel kernel-headers zlib-devel fftw3-devel

On Gentoo:

Gentoo provides a `clementine-9999` ebuild. You need to allow it to be installed via `package.keywords`/`package.unmask` then install it (all steps are done as root or with sudo):

1. `mkdir -p /etc/portage/package.keywords /etc/portage/package.unmask`
2. `echo 'media-sound/clementine **' >> /etc/portage/package.keywords/clementine`
3. `echo 'media-sound/clementine' >> /etc/portage/package.unmask/clementine`
4. Set up USE flags for Clementine in `/etc/portage/package.use/`. Available: `cdda dbus lastfm mms mtp udev wiimote ayatana debug googledrive ios ipod moodbar projectm`
4. `emerge --ask --verbose media-sound/clementine`

## Compiling

This is the easy bit!

    mkdir bin
    cd bin
    cmake ../
    make
    sudo make install

If you wish to have debug symbols, use

    cmake  -DCMAKE_BUILD_TYPE=Debug ../

instead of

    cmake ../

It's a good idea to run cmake from a **separate build directory**. There's a `bin` directory provided for you. This is a good idea because it avoids cluttering the source directories with generated files, and it lets you completely wipe the build files with `rm -rf bin/*`.