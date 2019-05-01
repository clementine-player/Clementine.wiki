## Introduction

Compiling all of Clementine's dependencies for OS X is a painful process so the supported method is to use a Linux Docker Container to cross-compile. The [clementine/mac](https://hub.docker.com/r/clementine/mac/) image is prebuilt with all the dependencies necessary to build Clementine.

If you're not familiar with Docker, start [here](https://docs.docker.com/engine/getstarted/).

## Starting the docker container

`docker run -i -t clementine/mac:1.2 /bin/bash`

## Clementine

Compile Clementine:

    git clone --depth 1 https://github.com/clementine-player/Clementine
    cd /Clementine
    mkdir bin
    cd bin
    PATH=$PATH:/target/bin PKG_CONFIG_PATH=/target/lib/pkgconfig cmake .. \
    -DCMAKE_TOOLCHAIN_FILE=/src/macosx/Toolchain-Darwin.cmake \
    -DCMAKE_OSX_ARCHITECTURES=x86_64 \
    -DQT_HEADERS_DIR=/target/include \
    -DQT_LIBRARY_DIR=/target/lib \
    -DQT_BINARY_DIR=/target/bin \
    -DQT_USE_FRAMEWORKS=ON \
    -DCMAKE_CFLAGS="-m64 -I/target/include --stdlib=libc++ -Qunused-arguments -isysroot /Developer/SDKs/MacOSX10.10.sdk" \
    -DCMAKE_CXX_FLAGS="-m64 -I/target/include --stdlib=libc++ -Qunused-arguments -isysroot /Developer/SDKs/MacOSX10.10.sdk" \
    -DCMAKE_EXE_LINKER_FLAGS="-Wl,-syslibroot,/Developer/SDKs/MacOSX10.10.sdk -m64 -L/target/lib -lc++" \
    -DQT_MKSPECS_DIR=/target/mkspecs \
    -DSPOTIFY=/target/libspotify.framework \
    -DQT_QMAKE_EXECUTABLE=/target/bin/qmake \
    -DQT_MAC_USE_COCOA=ON

If you wish to have debug symbols, also add:

    -DCMAKE_BUILD_TYPE=Debug
   
Copy icon file and resources:

    make install

Create a `.dmg` disk image:

    make dmg

You can use `docker cp` to extract the final disk image. `docker ps` will show your containers: (run from Host)

`docker ps`

`docker cp wonderful_villani:/Clementine/bin/clementine-1.3.1-500-g9eb92ee.dmg ./clementine.dmg`