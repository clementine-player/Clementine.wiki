### Introduction

The method described here uses fink for any tools that aren't directly related to the final clementine binary (such as cmake, libtool, stow, etc.)  Most other dependencies live in Clementine git and are compiled from source.

### Required frameworks

Download and install these frameworks:

- [Growl framework](http://growl.info/downloads#devdownloads)
- [Sparkle framework](http://sparkle.andymatuschak.org/)

### Xcode

Download and install the latest version of Xcode from the app store.  Once Xcode is installed, open it, go to the Preferences dialog, click the Downloads tab and install the "Command Line Tools" component.

### Fink setup (for OS X <= 10.6)

Fink should be configured to use the unstable repository and to build 64-bit packages.

If you haven't used fink before:

- [Download, bootstrap, and update fink](http://www.finkproject.org/download/srcdist.php).
- Run `fink configure` and choose answer "y" to enable the unstable tree.
- Run `fink selfupdate`

Then to install all the dependencies:

    fink install cmake stow autoconf automake1.11 gcc4.2 gettext gettext-tools make pkgconfig unzip libtool14 libtool14-shlibs

Be careful not to install any other dependencies from fink.  If any of the packages that get compiled below are installed with fink **you must remove them or Clementine may link to the wrong versions**.


### Homebrew setup (for OS X 10.7+)

If you haven't used homebrew before:
 * [Follow the instructions](https://github.com/mxcl/homebrew/wiki/installation).

Then:

    brew install cmake gettext intltool pkg-config stow wget autoconf

### Compiling dependencies

I've gathered up all the source packages that are required for Clementine, and put them in the git repository.  You can [browse them here](https://github.com/clementine-player/Dependencies).  We're going to check them out into `/src`, and compile each package into `/target`.

You can do all this as root, or as a normal user if you chown -R /src and /target.

    mkdir -p /src /target/stow
    git clone https://github.com/clementine-player/Dependencies.git /src

Now you're ready to start compiling:

    cd /src/macosx
    make

This will take some time - anywhere from 20 minutes to an hour depending on how many processors you have.  Each package will get compiled with -j2, you can change that by editing the Makefile.  You can compile *different packages* in parallel by passing -j when you call make, but I sometimes get the dependencies wrong so it might not always work.

### Clementine

The version of clang/libc++ shipped by Apple has a bug causing an infinite loop in Clementine. You can download a working version of clang (3.4+) from [llvm.org](http://llvm.org/releases/download.html). To make cmake use it:

    export CC=clang
    export CXX=clang++
    export PATH=/path/to/clang-3.4/bin:$PATH

Compile Clementine:

    mkdir bin
    cd bin
    PKG_CONFIG_PATH=/target/lib/pkgconfig:/usr/local/Library/Homebrew/pkgconfig cmake .. \
        -DCMAKE_OSX_ARCHITECTURES=x86_64 \
        -DBOOST_ROOT=/target \
        -DPROTOBUF_LIBRARY=/target/lib/libprotobuf.dylib \
        -DPROTOBUF_INCLUDE_DIR=/target/include/ \
        -DPROTOBUF_PROTOC_EXECUTABLE=/target/bin/protoc \
        -DSPOTIFY=/target/libspotify.framework \
        -DGLEW_INCLUDE_DIRS=/target/include \
        -DGLEW_LIBRARIES=/target/lib/libGLEW.dylib \
        -DLASTFM_INCLUDE_DIRS=/target/include/ \
        -DLASTFM_LIBRARIES=/target/lib/liblastfm.dylib \
        -DFFTW3_DIR=/target \
        -DCMAKE_INCLUDE_PATH=/target/include \
        -DQT_QMAKE_EXECUTABLE=/target/bin/qmake
    make
   
Copy icon file and resources:

    make install

Generate a disk image:

    make dmg