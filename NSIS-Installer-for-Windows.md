Shoes uses the NSIS program to create installers for Windows. It is sufficiently strange that it needs some additional documentation.

##  NSIS 3
I'm using NSIS 3.03 which was released a few days ago. It includes long strings patch needed for Shoes and provides for Multiple Language scripts (with unicode support) should Shoes ever get multi-lingual install scripts.

Building it is a bit of a puzzle but it can be done. I do it on Linux but OSX could do it if you work hard. You need the mingw cross compilers and a thing called `scons` which is python based make or rake. It wants a Zlib1 (aka libz) that has been cross compiled to a windows dll.

### ZLib
Get zlib-1.2.11.tar.gz, untar it and cd into it. It too has a unique build process. Create a script like this
```sh
!/bin/bash
PREFIXDIR=$HOME/Projects/nsis/Zlib-1.2.11-win32-x86
make -f win32/Makefile.gcc BINARY_PATH=$PREFIXDIR/bin INCLUDE_PATH=$PREFIXDIR/include LIBRARY_PATH=$PREFIXDIR/lib SHARED_MODE=1 PREFIX=i686-w64-mingw32- install
```
Run the script from inside zlib-1.2.11 directory and the dll will be placed in that PREFIXDIR.

### NSIS 3.03 

NSIS could be told many things that don't make a lot of sense to me. Just create a script - I call mine nsis.sh and chmod +x the script. Cd into the nsis-3.03-src directory and run the script.
```sh
scons PREFIX=/home/ccoupe/Projects/nsis/nsis3 ZLIB_W32=/home/ccoupe/Projects/nsis/Zlib-1.2.11-win3
2-x86 VERSION=3.03 UNICODE=yes NSIS_MAX_STRLEN=8192 install
``` 
That will build the Linux version (makensis) and the Windows version (makensis.exe) in the nsis3 directory. If you change the PREFIX to /usr/local then it would install there but you'd have to sudo and I like to avoid that. Of course, you have to call on makensis with a full path instead of depending on $PATH and /usr/local. We have a fix.

### xwin7-custom.yaml (Shoes 3.3.7 or better)
Add two lines.
```ruby
Installer: nsis
InstallerLoc: /home/ccoupe/Projects/nsis/nsis3/bin/makensis
```
