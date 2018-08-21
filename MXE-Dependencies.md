## MXE
MXE a [great project](https://mxe.cc) to build the dependent libraries used by Shoes and other FOSS projects for Windows cross compiling. That build process has always been painful with Shoes. MXE can ease that pain and it enables some interesting options for the future.  MXE runs on Linux and OSX. It's not tied to any particular Linux or package manager. 

Of course, MXE has its own set of rules but we get benefits from those rules by giving up some our notions of what is correct. One gain to be explored in the future is cross building Shoes/Windows on OSX as well as Linux.  It could be just as simple as the linux steps below - Simpler if we do some MXE work. 

### Installation

cd to where you want things. For me, it's a ~/Projects/shoesdeps which is a nfs export and a samba mount. 
```sh
git clone https://github.com/mxe/mxe.git
cd mxe
```
We want to default to just building 32 bit shared libraries - because that's what Shoes on Windows uses. Edit the settings.mk file and add the MXE_TARGETS setting. Mine looks like
```sh
# This variable controls the targets that will build.
#MXE_TARGETS := i686-w64-mingw32.static i686-w64-mingw32.shared x86_64-w64-mingw32.static x86_64-w64-mingw32.shared
MXE_TARGETS := i686-w64-mingw32.shared
```
Now build one of the  some smallish dependencies used by Ruby -  zlib and then we can poke around to see what's where.: 
```sh
ccoupe@bronco:~/Projects/shoesdeps/mxe$ make zlib
```
The very first build of any MXE package is going to build the gcc cross compilers and that takes time. (10 to 30 minutes). Notice that it builds zlib for both the i686-w64-mingw32.shared arch and the build machine, x86_64-pc-linux-gnu, Lets find the dll. 
```sh
find . -name 'zlib*'
./usr/i686-w64-mingw32.shared/bin/zlib1.dll
./usr/i686-w64-mingw32.shared/include/zlib.h
./usr/i686-w64-mingw32.shared/installed/zlib
./usr/i686-w64-mingw32.shared/lib/pkgconfig/zlib.pc
....
```
There it is: the dll, the .h and the .pc . And log files and patches and source tar ball. Celebrate!

Now lets do some Ruby dependencies that have mxe packages:  ffi, openssl and bzip.

### libffi, openssl, bzip2
```sh
make libffi
make openssl
make bzip2
ls usr/i686-w64-mingw32.shared/bin/*.dll
```
Note: We're going to have to build gdbm and yaml ourselves. We have choices - we could just compile them and install them where MXE puts things. That also happens to be the value for the `Deps:` entry in the mxe-custom.yaml. 

The other option would be to create a [MXE package](https://mxe.cc/#creating-packages) for gdbm and yaml. That requires learning and testing which we can do by using the first method - brute force.
$mxe `mkdir shoes; cd shoes` Since I have scripts, tarballs and patches already... 

### gdbm

untar and cd in.  

mxe/shoes/gdbm-1.17$ `patch -p1 <../gdbm.patch.1` and then `../cross-gdbm.sh` . That script is
```sh
#! /bin/bash
# execute it instead of ./configure
export dest="/home/ccoupe/Projects/shoesdeps/mxe/usr"
export arch=i686-w64-mingw32.shared
export CC="${dest}/bin/${arch}-gcc"
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
./configure \
  --build=x86_64-linux-gnu \
  --host="${arch}" \
  --enable-shared \
  --enable-static \
  --enable-libgdbm-compat \
  --prefix=${dest}/${arch}
```
`make` and `make install`.  That uses the mxe built compiler, not the one ubuntu got from apt-get in system space. I changed the host triplet to 'i686-w64-mingw32.shared' because that's what mxe does but I have strong reason to believe it won't make a difference. Then Again, mysterious bugs can have mysterious causes. 

That should work once we get to building ruby and then shoes. We could create the MXE equivalent script per their instructions or we could brute force yaml and Ruby and test that Windows doesn't hate that Ruby. 

### yaml
Yaml fails without some patches. This would be a good candidate to learn about the MXE packaging process since the msys2 pacman system has all the details - and the patches. For now, mxe-yaml.sh is:
```sh
#! /bin/bash
# execute it instead of ./configure
export dest="/home/ccoupe/Projects/shoesdeps/mxe/usr"
export arch=i686-w64-mingw32.shared
export CC="${dest}/bin/${arch}-gcc"
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/bin -lyaml -L${dest}/lib"
export PKG_CONFIG_PATH="${dest}/lib/pkgconfig"
./configure \
  --build=x86_64-linux-gnu \
  --host=i686-w64-mingw32.shared \
  --enable-shared \
  --prefix="${dest}/${arch}"
```
### readline
   mxe can do this. `make readline` .Drags in termcap.

### ruby-2.3.7
I like to separate Ruby from the rest of the deps. I'll put it in mxe/ruby237/bin|lib|include and the source (ruby-2.3.7.tar.gz) in mxe/shoes, plus a copy of rubygems-2.7.7.tgz. Un-tar both. Configure ruby-2.3.7 with
```sh
#! /bin/bash
# execute it instead of ./configure
export dest="/home/ccoupe/Projects/shoesdeps/mxe/usr"
export arch=i686-w64-mingw32.shared
export CC="${dest}/bin/${arch}-gcc"
export CFLAGS="-I${dest}/include -I${dest}/lib/libffi-3.2.1/include"
export LDFLAGS="-L${dest}/lib"
export PKG_CONFIG_PATH="${dest}/lib/pkgconfig"
./configure \
  --build=x86_64-linux-gnu \
  --host=i686-w64-mingw32 \
  --enable-shared \
  --enable-load-relative \
  --disable-install-doc \
  --without-tk --without-tcllib --without-tcltk \
  --prefix=/home/ccoupe/Projects/shoesdeps/mxe/ruby237
```
Notice the --prefix is not like the others. It failed to find openssl so it didn't get built in to Ruby but it's good enough to test that Ruby on a windows system:  
```sh
E:\shoesdeps\mxe\ruby237\bin>ruby.exe -v
ruby 2.3.7p456 (2018-03-28 revision 63024) [i386-mingw32]

E:\shoesdeps\mxe\ruby237\bin>irb.cmd
irb(main):001:0> RUBY_PLATFORM
=> "i386-mingw32"
irb(main):002:0> quit
```
That's very encouraging!  Time to fix the Ruby openssl problem. is it 1.0.2k vs 1.1.0i - MXE has libcrypto-1_1.dll and libssl-1_1.dll

It's also time to figure out how to integrate MXE into the Shoes workflow. I know some of the other Gtk3 dependencies that MXE builds are not what I would do, e.g.  fontconfig uses expat instead of libxml2. I don't want to modify their fontconfig script and push it to git by mistake.  I don't want to put Ruby in their care either and Shoes has it's own build system that doesn't fit MXE's scheme. Then again, it's already better than what I was doing. 

Perhaps a 'shoesdeps' master project with dependencies for all the regular mxe packages plus my custom packages  like 'shoes_fontconfig'

**Update:** Ruby configure didn't like the openssl-1.1.0i. 1.0.2k has a funky configuration - I had to use the ubuntu installed mingw compiler for 1.0.2 . Happily it can mix with the MXE compiler output. 
```sh
#! /bin/bash
# execute it instead of ./Configure
export dest=/home/ccoupe/Projects/shoesdeps/mxe/usr
export arch=i686-w64-mingw32.shared
export CPPFLAGS="-I${dest}/${arch}/include"
export LDFLAGS=-L${dest}/${arch}/lib
./Configure \
  --cross-compile-prefix=i686-w64-mingw32- mingw zlib-dynamic shared \
  -I${dest}/${arch}/include \
  --prefix="${dest}/${arch}"
```
### libgif 

MXE: `make giflib' 

But, if you mistakenly want to do it the harder way: 
```sh
#! /bin/bash
# execute it instead of ./configure
export dest="/home/ccoupe/Projects/shoesdeps/mxe/usr"
export arch=i686-w64-mingw32.shared
export CC="${dest}/bin/${arch}-gcc"
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
export PKG_CONFIG_PATH="${dest}/lib/pkgconfig"
./configure \
  --build=x86_64-linux-gnu \
  --host=i686-w64-mingw32 \
  --prefix=${dest}/${arch}
```
It Works. 

### sqlite3
This can be done with an mxe `make sqlite`

### rsvg 
mxe `make librsvg` . This brings in libxml2, libcroco, and libgsf (?)

### gtk3
This just requires an mxe `make gtk3` and some time. That gtk draws in some libraries that haven't been used by Shoes on previous dependency builds. Consider that a positive even if it bloats Shoes a Windows a bit.

## Shoes

### Rakefile 