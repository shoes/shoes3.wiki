In order to build Shoes for old versions of OSX you need dependent libraries that are properly compiled. This is hard to do if, for example you want to build Shoes 10.9 from 10.10 or 10.11.  The homebrew package manager is not up to that task. Trust me. So, we're going to do something similar to Windows - Build them ourselves. We do that in Linux too if we are building Shoes for distribution but in that apt-get works.

Basic Idea:
* Get 10.9, Xcode and xcode command line tools installed in a VM in Parallels (or OracleBox - it can be done). 
* install homebrew for a few dependencies.
* Compile Ruby and it's dependencies and install into /usr/local. 
* Compile all the Shoes dependencies into /usr/local
* Build Shoes. 
Simples! Except it isn't.

## OSX 10.9 install in OracleBox.

This is a giant pain in the ass! Give yourself 40GB of disk space and a couple of days. Maybe more.
Even more time if you want to mount an NFS disk. You might as well create two VM's 'test' and 'develop'.
Test doesn't need the NFS stuff or the Xcode. 20GB is fine for a Test VM.

### get an 10.9 iso

Because I use the free beer OracleBox there are hackintosh hurdles. One google word: Niresh

### install xcode and command line tools

This takes longer than installing OSX! Gawd awful slow.  You'll need an Apple ID to get it. I have one because I'm using a real Mac.  I decided to get Xcode 6.1.1 and the relevant command line tools. It's the last Xcode (Dec 1, 2014) that I'm sure was building Shoes properly for 10.9 (darwin13)

### get NFS or CIFS (samba) working in the VM and host.

It is very helpful (critical!) to get a fast way of moving files between your virtual machine and the VM host or some other system. 

## Ruby build
OSX 10.9 has most of the things we need for a decent Ruby (2.1.7 in this case). By default, it includes Tcl and Tk gems which we don't want. It doesn't build gdbm but Shoes doesn't use it (sdbm is fine) 

Then there is openssl. brew will build it (a pre built binary is my guess). I couldn't get it to build so I installed brew and used it to get openssl built (openssl-1.0.2d)

`brew install pkg-config` while you're at it.
`brew install xz`

Building Ruby is not that difficult. Download 2.1.7 (this example). I put the tar ball in ~/deps
`cd` into there. untar it `tar -xvf ruby-2.1.7.tar.gz`. Create this `osx-ruby.sh` file in ~/deps
```
#! /bin/bash
# copy this to the ruby dir or soft link it.
# execute it instead of ./configure
./configure \
  --enable-shared \
  --enable-load-relative \
  --disable-install-doc \
  --with-openssl-dir=/usr/local/opt/openssl \
  --without-tk --without-tcllib --without-tcltk \
  --prefix="/usr/local"
```
Then do the `make` and if everything looks good to you, `sudo make install`

We need to get ruby gems updated to something current. So check to make sure your path has /usr/local/bin ahead of everything and `ruby -v` returns the correct version. We also want to tell gems to not install documentation. This should be done as root so `sudo -s` and 
```
echo "gem: --no-document" >>/usr/local/etc/gemrc
gem install rubygems-update
update_rubygems
```
Exit sudo. (^D)

A note about sudo: (I give myself rw permissions to /usr/local just like brew does) so it might not be required to `sudo make install` then again, maybe it is. Of course, you'll do a `gem -v` to verify. 2.4.8 for me (instead of 2.2.5). 

Sometimes I need to do `sudo chown -R <myname> /usr/local/*` where <myname> is your account name. Before you go security crazy remember this a VM and all we use if for is building Shoes and possibly only once. Shortcuts are acceptable

## Shoes deps.
Note: I have the Shoes source code in a nfs share on my Ubuntu ~/Projects which is mounted in the Virtual Machine as ~/Projects. NFS performance sucks in OSX and it sucks even more in a OSX VM like I'm using for 10.9. There is a ~/Projects/shoesdeps/src/ that contains all the source code for building the deps for Windows with configure scripts that put the `make install` into ~/Projects/mingw

### gettext-0.19.4
Download and expand. I'm trusting you to figure out how to download, expand and where to put it. I also have issues with nfs getting locked so I'm copying/saving/expanding the source tar balls in my VM local ~/deps. In this case I had a gettext-latest.lz so we have to expand it with ?? How do you do that?

You might be tempted to `brew install gettext` because unzipping a tar.lz is a little difficult on Mavericks. That is a bad idea - `brew uninstall gettext`. Damn kegs.

Create script `osx-gettext.sh`:
```
! /bin/bash
# execute it instead of ./configure
export dest="/usr/local"
./configure \
  --prefix=${dest}
```
cd into gettext-0.19.4
'make clean' 
'../osx-gettext.sh`
`make`
`make install`

This probably won't go as well as I've shown here.  It might take forever to configure (yes), build (yes) and install (yes). Work through it. Not everything is this hard. 
### libpng-1.16.16
Easy (not said often about png/gif). Create the `deps/osx-png.sh` script and `chmod +x` it.
```
#! /bin/bash
# execute it instead of ./configure
export dest=/usr/local
./configure \
  --prefix=${dest}
```
Then 
```
cd deps/libpng-1.6.16
../osx-png.sh
make
make install
```
NOTE: because I have access rights to write in /usr/local/* I don't need to sudo. 

BIG NOTE
I'm just going to show the configure script until the pattern changes (it will).

### jpeg-9
```
# execute it instead of ./configure
export dest="/usr/local"
./configure \
  --prefix=${dest}
```

### iconv-1.14
```
#! /bin/bash
# execute it instead of ./configure
export dest="/usr/local"
./configure \
  --prefix=${dest}
```

### libffi-3.2.1 ??
```
#! /bin/bash
# execute it instead of ./configure
export dest="/usr/local"
./configure \
  --prefix=${dest}
```

Is ffi needed? It's included in Ruby 2.1.7.

### libxml-2.9.2
```
#! /bin/bash
# execute it instead of ./configure
export dest="/usr/local"
./configure \
  --without-python \
  --prefix=${dest}
```
Got yah! This one doesn't run the install into the system python location when make install.

### glib-2.42.2
Wake up! This one is important and big and confusing. We may have to come back here doing something different. It is essential that you build your own gettext from source - DO NOT use homebrew!

```
export dest=/usr/local
export CFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
export PKG_CONFIG_PATH="${dest}/lib/pkgconfig"
export LIBFFI_CFLAGS="-I${dest}/lib/libffi-3.2.1/include"
./configure \
  --prefix="${dest}"
```
Yes, it does take forever to configure. And to build. The things we do for our "craft"!

### yaml-0.14 (may not be needed?) 
```
#! /bin/bash
# execute it instead of ./configure
export dest=/usr/local
./configure \
  --enable-shared \
  --prefix="$dest"
```

### giflib-4.2.3 
```
#! /bin/bash
# execute it instead of ./configure
export dest="/usr/local"
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
./configure \
  --prefix=${dest}
```

### freetype-2.5.5
```
#! /bin/bash
# execute it instead of ./configure
export dest="/usr/local/"
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
export LIBPNG_CFLAGS="-I ${dest}/include/libpng16"
export LIBPNG_LIBS="-L${dest}/lib -lpng16"
./configure \
  --enable-shared \
  --with-harfbuzz=no \
  --prefix=${dest}
```

### fontconfig-2.11.1
```
#! /bin/bash
# execute it instead of ./configure
export dest="/usr/local"
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
#export PKG_CONFIG_PATH="${dest}/lib/pkgconfig"
export FREETYPE_CFLAGS="-I${dest}/include/freetype2"
export LIBXML2_CFLAGS="-I${dest}/include/libxml2"
export LIBXML2_LIBS="-L/${dest}/lib -lxml2"
./configure \
  --enable-libxml2 \
  --prefix=${dest}
```

### pixman-0.32.6

Note: this library may not be needed. 
```
#! /bin/bash
# execute it instead of ./configure
export dest="/usr/local"
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
export PNG_CFLAGS="-I${dest}/include/libpng16"
export PNG_LIBS="-L${dest}/lib -lpng16"
./configure \
  --prefix=${dest}
```

### cairo-1.40.0

See the article [Tower of Cairo] for some hints about cairo. In this case it appears that
the configure does pick the quartz backend. So far, no X11 has been dragged in.

```
#! /bin/bash
# execute it instead of ./configure
export dest="/usr/local"
export CFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
export png_CFLAGS="-I${dest}/include/libpng16"
export png_LIBS="-L${dest}/lib -lpng16"
./configure \
  --enable-xcb=no \
  --enable-xlib=no \
  --enable-xlib-xrender=no \
  --prefix=${dest}
```

### harfbuzz-0.9.38

```
#! /bin/bash
# execute it instead of ./configure
export dest="/usr/local"
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
export PKG_CONFIG_PATH="${dest}/lib/pkgconfig"
export FREETYPE_CFLAGS="-I${dest}/include/freetype2"
./configure \
  --prefix=${dest}
```

### pango-1.38.0

I'm going to try 1.38.0 because it does away with pango-querymodules which has been a pain in the behind since forever.

```
# execute it instead of ./configure
export dest="/usr/local"
export CPPFLAGS="-I${dest}/include"
export LDFLAGS="-L${dest}/lib"
./configure \
  --with-cairo \
  --without-xft \
  --with-included-modules=yes \
  --disable-debug --disable-gtk-doc \
  --prefix=${dest
```

## Let's see what's missing. 
We need to create a new a yosemite-custom.yaml and make/yosemite/* from the mavericks files. Then
we modify mavericks build to ensure it uses 10.9 sdk and darwin13 arch. We'll have to update the main Rakefile to add Yosemite. 