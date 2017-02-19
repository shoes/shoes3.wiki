# Msys2 And Shoes

This is likely to be the preferred way to build Shoes, Ruby and anything they might need on Windows. Msys2 is a fairly complete implementation of Linux a commandline - with some odd twists. 

For some reference, guidelines [are here](https://wiki.geany.org/howtos/win32/msys2). Geany has many similarities to Shoes in its requirements - it's also a good cross platform text editor, just enough goodness without being an overbearing IDE. I prefer it although I do use vim for small things (and its part of msys2 - yay! to the sky gods)

## Msys2 Layout

There are 3 shells you can start and they set the $PATH differently. One for msys2 internals - you don't that want that one and one for build 64 bit things. We don't want that one either because Shoes and Ruby on Windows is easier on 32 bits. So after Msys2 is installed then open that 32 bit shell.  

In that 32 bit shell we need to install all kinds of packages (aka dependencies) and Msys2 has pacman which make this easy. **Beware** you're going to get the latest of everything,  and like homebrew on OSX that may not be what you want for older system compatibility. We'll see if we like that situation.

We need to install lots of packages with pacman before we build Ruby and build Shoes.  The Geany instructions are good enough but I'll show a slightly different version that has some extras. Remember, you want to be in the Msys 32 bit Shell!
```sh
# toolchain
pacman -S mingw-w64-i686-binutils mingw-w64-i686-gcc mingw-w64-i686-gdb
# make and Autotools
pacman -S make pkgconfig autoconf automake libtool intltool
# gtk familiy
pacman -S mingw-w64-i686-gtk3
# Please install git (again) and bison (used by Ruby)
pacman -S git bison 
# Get more 
pacman -S mingw-w64-i686-giflib mingw-w64-i686-libjpeg mingw-w64-i686-libyaml
# because I may want it.
pacman -S rsync
```
### Paths

Msys2 has an slightly odd layout for Linux people. The main location is C:\msys64 or '/msys64' if your in the shell. You want to remember that. Inside are what you would expect to see in a Linux root or '/'. Things like dev/ and 
/usr - **wait** there is no lib/ or bin/ or /include. That's not normal.  Magic is in the /msys64/mingw32/ directory

Paths take many forms: Windows, msys2 and Ruby/rake each has it's own way of dealing with Windows paths. This complicates things mightily in building Shoes. I can't fix it. You can't fix it. We can adjust to it. 

### Sandbox

I prefer (have to) to build all Shoes dependent libraries myself. This is a time consuming pain in the behind but it's not hard, just tedious - we have scripts to do each.  These libraries are outside of msys2 and pacman's knowledge or control. My sandbox is C:\shoesdeps and I'm going to have directories in there - ruby, gems, mingw and src. `src` will be downloaded and expanded tar balls with some configure scripts. `ruby` will contain a ruby we build so we know what's in it.  `mingw`  where the built dependent libs live. `gems` is for pre-compiled ruby gems.

If you are lucky you can download a 100MB file that has all of that pre-complied. otherwise it going to take a few days to build everything yourself. Look for the [download here](https://shoes.mvmanila.com/public/shoesdeps/mingw/) I going to pick mingw-shoes-3.3.3 in this tutorial. If there is a newer one, you'd probably want to use that.
So, fire up the msys32 window and we'll copy that big file from where the browser put it and expand it with tar  - it does take some time.
```text
Cecil@bronco7:/c/shoesdeps$ cp /c/Users/Cecil/Downloads/mingw-shoes-3.3.3.gz .
Cecil@bronco7:/c/shoesdeps$ tar zxf mingw-shoes-3.3.3.gz
```
You'll probably get a screen full of errors complaining about symbolic links. Ignore. Don't worry. Let's see what in `mingw`
```text
Cecil@bronco7:/c/shoesdeps$ cd mingw/
Cecil@bronco7:/c/shoesdeps/mingw$ ls
bin  etc  include  lib  libexec  man  README.txt  share  ssl
```
That looks a lot like a minimal linux `/usr`. It is. I know some of you will want see what is in `bin/` (gtk-demo.exe for a hint) but Shoes doesn't use those many of the exes and many of them may not run or will confuse you - we don't need that! You might see a ruby.exe too. Please ignore that unless you know better - it's older than we want.

### Ruby 2.2.6 

We need a Ruby that we can copy into Shoes and to run the build process and at the moment that is ruby 2.2.6. Msys2/Pacman only supplies ruby 2.4 and we can't use that new a version. So we have to build from source. If we can do this we can build almost anything we might need.

Can it be done? Yes! Proof: 
```text
Cecil@bronco7 MINGW32 ~
$ ruby -v
ruby 2.2.6p396 (2016-11-15 revision 56800) [i386-mingw32]
```
It's not _that hard_ to do but it does takes time (msys2/gcc is not the fastest animal on the planet) and you might need to do it over until its what you want. So download the [ruby source here](https://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.6.tar.gz),copy or move it into `src` and expand it with `tar -zxf ruby-2.2.6.tar.gz` command . Now create a little configure script in /c/shoesdeps/src/msys2-ruby.sh
```txt
$ more msys2-ruby.sh
#! /bin/bash
# execute this instead of ./configure
export dest="/shoesdeps/ruby"
./configure \
  --enable-shared \
  --enable-load-relative \
  --disable-install-doc \
  --without-tk --without-tcllib --without-tcltk \
  --prefix=${dest}
```
**Notice that** `export dest="/shoesdeps/ruby"` line in the configure script? It's important path magic to understand. For unknown reasons **you can't** have a Windows drive letter: at the front. It defaults to a hidden 'C:' and can't be changed by you or me.

Now `cd` into the expanded ruby-2.2.6 dir and do `../msys2-ruby.sh`
```txt
cd ruby-2.2.6
../msys2-ruby.sh
make
make install
```
After a while and some long console output that you **should** pay attention to, you'll get a ruby.exe that didn't install the doc and doesn't have tk/tcl. You won't need them for Shoes so don't build them. If you paid attention then you'll wonder about why the dbm module didn't configure, nor did pty and syslog. dbm is old and painful and we've got gdbm and sdbm which will be fine for Shoes. pty and syslog are not possible on Windows. 

### set $PATH

We need to put our new Ruby ahead of anything that might be installed by Msys2 and you.  Msys3 has vim and you can install nano with a `pacman -s nano` if you prefer. So `cd` to your Msys3 home msys dirctory and edit the .bash_profile and at the bottom, you'll want something like this and save it.
```txt
#PS1='\[\e[1;32m\]\u:\[\e[1;34\]\w \$ \e[0m'
PS1='\u@\h:\w\$ '
export PATH=/C/shoesdeps/ruby/bin:$PATH
export EDITOR=/usr/bin/vim
set -o noclobber
```

You will need to open a new shell window to see the effect. That PS1 setting is what I like, you do what you like. That's cosmetic. The important point is to prepend our ruby/bin directory to the $PATH.

### update the gem handling

Ruby never comes with the lastest version of rubygems and I prefer to use something more current so download rubygems

```txt
Cecil@bronco7 MINGW32 /c/shoesdeps/src
$ tar zxf rubygems-2.6.8.tgz
Cecil@bronco7 MINGW32 /c/shoesdeps/src
$ cd rubygems-2.6.8/
Cecil@bronco7 MINGW32 /c/shoesdeps/src/rubygems-2.6.8
$ ruby setup.rb
RubyGems 2.6.8 installed
Cecil@bronco7 MINGW32 /c/shoesdeps/src/rubygems-2.6.8
$ gem.bat -v
2.6.8
...

## Gems for Shoes

Shoes needs to include some gems. You can install gems into that new Ruby with `gem.bat install` and they would be included in the Shoes you build. Thats also a way to get newer gems than Shoes will work with and create subtle problems for you and your users.  

Or you can download [pre-built gems](http://shoes.mvmanila.com/public/shoes/shoesdeps/mingw) Select  msys2-gems-3.3.3.tgz in this case and then the copy it into your C:\shoesdeps\gems\built . Don't worry, there are many ways to stitch things together. 

```text
Cecil@bronco7:/C/shoesdeps$ mkdir -p gems/built
Cecil@bronco7:/C/shoesdeps$ cd gems/built
Cecil@bronco7:/C/shoesdeps/gems/built$ cp /C/Users/Cecil/Downloads/msys2-gems-3.3.3.tgz .
Cecil@bronco7:/C/shoesdeps/gems/built$ tar zxf msys2-gems-3.3.3.tgz
Cecil@bronco7:/C/shoesdeps/gems/built$ cd msys2/
Cecil@bronco7:/C/shoesdeps/gems/built/msys2$ ls
activesupport-5.0.0.1  mini_portile2-2.0.0           sqlite3
byebug-8.2.1           multi_json-1.12.1             thread_safe-0.3.5
chipmunk               nokogiri-1.6.7.1-x86-mingw32  tzinfo-1.2.2
concurrent-ruby-1.0.2  picky-4.31.3                  url_escape-2009.06.24
ftsearch               rack_fast_escape-2009.06.24   win32-shortcut-0.2.5
hpricot                rb-readline-0.5.3             yajl-ruby-1.3.0
i18n-0.7.0             serialport-1.3.1
```

## Building Shoes

So, we've got a Ruby to build with, **and** a ruby to distribute. (two different things, perhaps). We need Shoes source code and a place to put it.  Most people should 
```text
git clone https://github.com/Shoes3/shoes3.git
```
and cd into that shoes3 directory. I happen to have my shoes3 source code on  a network drive,  E:\shoes3

### msys2-custom.yaml

Building Shoes is configured with msys2-custom.yaml. Mine happens to be:
```text
Cecil@bronco7:/e/shoes3$ more msys2-custom.yaml
Ruby: C:/shoesdeps/ruby
Deps: C:/shoesdept/mingw
Gemloc: C:/shoesdeps/gems
Extloc: C:/shoesdeps/gems
Exts:
#  - ftsearch
  - chipmunk
Gems:
  - hpricot
  - sqlite3
InclGems:
  - sqlite3
  - nokogiri-1.6.7.1-x86-mingw32
  - mini_portile2-2.0.0
  - byebug-8.2.1
  - rb-readline-0.5.3
  - win32-shortcut-0.2.5
  # picky needs:
  - activesupport-5.0.0.1
  - concurrent-ruby-1.0.2
  - i18n-0.7.0
  - multi_json-1.12.1
  - picky-4.31.3
  - rack_fast_escape-2009.06.24
  - thread_safe-0.3.5
  - tzinfo-1.2.2
  - url_escape-2009.06.24
  - yajl-ruby-1.3.0
MS-Theme: true
Debug: false
GtkVersion: 3
```

Now let's build Shoes. Cd to where ever the Shoes source code is stored and see what options you have.

```text
Cecil@bronco7:~$ cd /e/shoes3
Cecil@bronco7:/e/shoes3$ rake.bat -T
rake build                     # Build using your OS setup
rake clean                     # Remove any temporary products
rake clobber                   # Remove any generated file
rake default                   # Same as `rake build'
...
rake package                   # Package Shoes for distribution
...
rake win32:setup:clean         # remove win32 setup
rake win32:setup:msys2         # Windows build with msys2
rake win32:setup:win7          # Windows build with devkit
```
I only show the options available for Windows and normal building. `rake` defaults to `rake build` so we have to tell it what the default is. We do that by telling it to use msys2 or devkit. Since this is a msys2 tutorial we're going to select that one.
```text
Cecil@bronco7:/e/shoes3$ rake.bat win32:setup:msys2
echo TGT_ARCH=msys2 >crosscompile
```
It is a very good idea to `rake.bat clean` now. This removes anything leftover from the last build. Now we can build
Shoes with a `rake.bat` which is going to take some time with a lot of messages displayed. There are progress messages - doing this and warning messages (most of you can ignore warnings). error messages stop things and and you'll have to figure out what's missing or wrong (in that custom.yaml?)

Success looks like
```text
Copying prebuilt gem C:/shoesdeps/gems/built/msys2/yajl-ruby-1.3.0
Lib copy = lib
copy_files_to_dist dir=E:/shoes3
copy_deps_to_dist dir=E:/shoes3
Cecil@bronco7:/e/shoes3$
```
Can we run the new Shoes we built? It was placed in a msys2 sub-directory. 
```text
Cecil@bronco7:/e/shoes3$ ./msys2/cshoes.exe
```
Congratulations if you get the Shoes splash screen. Way to go.