# Msys2 And Shoes

This is likely to be preferred way to build Shoes, Ruby and anything they might need from on Windows. Msys2 is a pretty complete implementation of Linux distro - with some odd twists. 

For reference, guidelines [are here](https://wiki.geany.org/howtos/win32/msys2) Geany has many similarities to Shoes in its requirements - it's also a good cross platform text editor, just enough goodness without being an overbearing IDE. 

## Msys2 Layout

There are 3 shells you can start and they set the $PATH differently. One for msys2 internals - you don't that want that one and one for build 64 bit things. We don't want that one either because Shoes and Ruby on Windows is easier on 32 bits. So after Msys2 is installed then open that 32 bit shell.  

In that 32 bit shell we need to install all kinds of packages (aka dependencies) and Msys2 has pacman which make this easy. **Beware** you're going to get the latest of everything,  and like homebrew on OSX that may not be what you want for older system compatibility. We'll see if we like that situation.

We need to install lots of packages with pacman before we build Ruby and build Shoes.  The Geany instructions are good enough but I'll show a slightly different script. Remember, you want to be in the Msys 32 bit Shell!
```sh
# toolchain
pacman -S mingw-w64-i686-binutils mingw-w64-i686-gcc mingw-w64-i686-gdb
# make and Autotools
pacman -S make pkgconfig autoconf automake libtool intltool
# gtk familiy
pacman -S mingw-w64-i686-gtk3
# Please install git (again)
pacman -S git bison
# necessary for GTK bundle and installer steps
pacman -S rsync
```

After some head scratching I've decided against sandboxing and any special we'll need to build for Shoes will go into
/usr/local/bin, lib, include, etc, ...

That way we don't have to deal with setting the msys2 $PATH - saving many hours of huh? time.

Lets start with something slightly difficult. Build our own Ruby. If we can do this we can build anything. 

### Ruby 2.2.6 

Can it be done? Yes Proof: 
```text
Cecil@bronco7 MINGW32 /c/shoesdeps/mingw/bin
$ ./ruby.exe -v
ruby 2.2.6p396 (2016-11-15 revision 56800) [i386-mingw32]
```
It's not _that hard_ to do but it does takes time (msys2/gcc is not the fastest animal on the planet) and you might need to do it over until its what you want. That's why we have a little configure scrip in /c/shoesdeps/src/msys2-ruby.sh:
```txt
$ more msys2-ruby.sh
#! /bin/bash
# execute this instead of ./configure
export dest="/usr/local"
./configure \
  --enable-shared \
  --enable-load-relative \
  --disable-install-doc \
  --without-tk --without-tcllib --without-tcltk \
  --prefix=${dest}
```
so `cd` into the expanded ruby-2.2.6 dir and do `../msys2-ruby.sh 
```txt
cd ruby-2.2.6
../msys2-ruby.sh
make
make install
```
After a while and some long console output that you **should** pay attention to, you'll get a ruby.exe that didn't install the doc and doesn't have tk/tcl. You don't need them for Shoes so don't build them. If you paid attention then you'll wonder about why the dbm module didn't build. pty didn't either and

