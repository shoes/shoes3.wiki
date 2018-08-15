There are several sections for this document
1. Cross Compiler Tool Setup
2. Msys2 and Ruby Dependencies
3. Ruby 
4. Shoes

## Cross Compiler Tool Setup

## Msys2 and Ruby Dependencies
This is tedious. It gets hard when things break and you don't know what to do. Fortunately, the msys2 folks have lots of good info if you know what to do with it. They have patches and configuation instructions. We just have to make them work. 

`git clone https://github.com/Alexpux/MINGW-packages.git` Inside MINGW-packages are the packages. Let's try bzip2 which is an oddball that they have cleaned up.

### bzip
 `cd MINGW-packages/mingw-w64-bzip2` and list the contents. `more PKGBUILD`. Open another terminal and cd to where you have the bzip2-1.0.6 created when you did a `tar xf bzip2-1.0.6.tar.xz` 

Now do the patches in the order they do it in the prepare() function.
`patch -p1 <../../MINGW-packages/mingw-w64-bzip2/bzip2-1.0.4-bzip2recover.patch` Repeat for the other patches. Because they modified autoconf files (created them in this case) they say to run `autoreconf -fi` 

I use a script to configure for the cross compile based on their script and what I know is needed.
```sh
#! /bin/bash
# execute it instead of ./configure
export dest="/home/ccoupe/Projects/shoesdeps/msys2"
export CC=i686-w64-mingw32-gcc
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
./configure \
  --build=x86_64-linux-gnu \
  --host=i686-w64-mingw32 \
  --enable-shared \
  --prefix=${dest}
```
Run that in the bzip2-1.0.6 directory and when it finishes, follow their instructions to do `make all-dll-shared` .That should compile and link things. Then `make install` and check in that --prefix {dest} dir to see if you have the exe's and dll's you expect. 

Because we are cross compiling we can't call their prepare and build functions as written. So, it is tedious. 

### libz - mingw-w64-zlib
Another one with non-standard instructions. We need to figure out what to do. (we can always start over
```
patch -p1 <../../MINGW-packages/mingw-w64-zlib/01-zlib-1.2.11-1-buildsys.mingw.patch
patch -p2 <../../MINGW-packages/mingw-w64-zlib/03-dont-put-sodir-into-L.mingw.patch
patch -p1 <../../MINGW-packages/mingw-w64-zlib/04-fix-largefile-support.patch 
cd contrib/minizip
git am ../../../../MINGW-packages/mingw-w64-zlib/010-unzip-add-function-unzOpenBuffer.patch
```
We have a failure! Do `git am --abort`. Time to think.... We don't need the contrib/minizip so lets proceed and build w/o it or that patch group.  Here's my script:
```sh
#! /bin/bash
# execute it instead of ./configure
export dest="/home/ccoupe/Projects/shoesdeps/msys2"
export CC=i686-w64-mingw32-gcc
export CPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
export INCLUDE_PATH=${dest}/include
export LIBRARY_PATH=${dest}/lib
export BINARY_PATH=${dest}/bin
# for ver 1.2.8:
#make -fwin32/Makefile.gcc
#make install -fwin32/Makefile.gcc SHARED_MODE=1
# for ver 1.2.11:
export CHOST="i686-w64-mingw32"
./configure --prefix=${dest} --shared
make -j1 all
```
and then do a `make install` after that finishes. Check for the Dll and .h file in the correct place.



## Ruby

## Shoes