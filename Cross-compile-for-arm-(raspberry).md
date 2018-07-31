Like all Shoes building, cross compiling is mostly about getting the dependencies correct and that can be a lot of effort - several days work if you are documenting as you go.  You can download all the dependencies here and skip down to building Shoes or you can do it the hard way and gain some knowledge. Before you skip, see the requirements.

Requirements for cross building
1. Linux host (I'm using Mint 18.1, based on ubuntu and debian). You can do it with homebrew on OSX OR or use a virtual machine on OSX or Windows and install a nice linux in the VM. 
2. Ruby installed on host (I use rvm)
3. A place to put everything. I use ~/Projects/shoesdeps/rpi
3. a Pi2 or Pi3, networked.
   Ssh is nice to have. My pi mounts ~/Projects with NFS. A Linux VM on top of Windows might be able to export NFS. Let me know if it does. 

## Ruby Dependencies
### zlib
arm-zlib.sh
```sh
#! /bin/bash
# execute it instead of ./configure
export dest="/home/ccoupe/Projects/shoesdeps/rpi"
export CROSS=arm-linux-gnueabihf
export CC=${CROSS}-gcc
export LD=${CROSS}-ld
export AS=${CROSS}-as
export TARGETMACH=arm-linux-gnueabihf
export BUILDMACH=x86_64-linux-gnu
export CPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
export INCLUDE_PATH=${dest}/include
export LIBRARY_PATH=${dest}/lib
export BINARY_PATH=${dest}/bin
./configure --prefix=${dest}
```
### gdbm
arm-gdbm.sh
```sh
#! /bin/bash
# execute it instead of ./configure
export dest="/home/ccoupe/Projects/shoesdeps/rpi"
export CC=arm-linux-gnueabihf-gcc
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
./configure \
  --build=x86_64-linux-gnu \
  --host=arm-linux-gnueabihf \
  --enable-shared \
  --enable-libgdbm-compat \
  --prefix=${dest}
```
### yaml
arm-yaml.sh
```sh
#! /bin/bash
# execute it instead of ./configure
export dest="/home/ccoupe/Projects/shoesdeps/rpi"
export CC=arm-linux-gnueabihf-gcc
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
./configure \
  --enable-shared \
  --build=x86_64-linux-gnu \
  --host=arm-linux-gnueabihf \
  --prefix="$dest"
```
### ffi
arm-fff.sh
```sh
#! /bin/bash
# execute it instead of ./configure
export dest="/home/ccoupe/Projects/shoesdeps/rpi"
export CC=arm-linux-gnueabihf-gcc
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
./configure \
  --build=x86_64-linux-gnu \
  --host=arm-linux-gnueabihf \
  --prefix=${dest}
```
### openssl
arm-openssl.sh 
```sh
#! /bin/bash
# execute it instead of ./Configure
# NOTE: THIS DOESN'T BUILD SHARED
export dest=/home/ccoupe/Projects/shoesdeps/rpi
export CPPFLAGS="-I${dest}/include"
export LDFLAGS=-L${dest}/lib
export CC=arm-linux-gnueabihf-gcc
export AR=arm-linux-gnueabihf-ar 
export RANLIB=arm-linux-gnueabihf-ranlib
./Configure \
  shared os/compiler:arm-linux-gnueabihf \
  -I${dest}/include \
  --prefix="${dest}"
```
This one is problematic. It doesn't build the shared libraries. I copied libcrypto.so and libssl.so and the links
from the Pi's /usr/lib/arm-linux-gnueabihf and/or /lib/arm-linux-gnueabihf. 

### readline
arm-readline.sh 
```sh
#! /bin/bash
# execute it instead of ./configure
export dest="/home/ccoupe/Projects/shoesdeps/rpi"
export CC=arm-linux-gnueabihf-gcc
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
./configure \
  --enable-shared \
  --build=x86_64-linux-gnu \
  --host=arm-linux-gnueabihf \
  --prefix="$dest"
```
Ruby failed to find this lib when configuring. Shoes doesn't need it so move on without it.
## Ruby 2.3.7
arm-ruby.sh
```sh
#! /bin/bash
# execute it instead of ./configure
export dest="/home/ccoupe/Projects/shoesdeps/rpi"
export CC=arm-linux-gnueabihf-gcc
export CFLAGS="-I${dest}/include -I${dest}/lib/libffi-3.2.1/include"
export LDFLAGS="-L${dest}/lib"
./configure \
  --build=x86_64-linux-gnu \
  --host=arm-linux-gnueabihf \
  --enable-shared \
  --enable-load-relative \
  --disable-install-doc \
  --without-tk --without-tcllib --without-tcltk \
  --prefix=${dest}/ruby237
```
```make ``` and ```make install```

Note that the destination is a little different because I like to keep Ruby separate from the other deps.
After make install you should try your new arm ruby. If it works then you'll have some confidence. On the pi, cd into that nfs mounted directory (/home/ccoupe/Projects/shoesdeps/rpi/ruby237/ in this example)
```bin/ruby -v``` and ```bin/ruby -e 'puts RUBY_PLATFORM'```

## Shoes Dependencies
### atk
## Shoes

