## Basics

You have to install the dependencies for your platform first but can should skim this first so you'll know what to do after those dependencies are setup. 

While most open source projects use the autoconf system (./configure, ./make, ./make install), Shoes uses rake and it 
needs to be told some things (many things actually) because it doesn't explore your system looking for C compilers, libraries (dependencies) and which version of Ruby you want to use and where it is. We just can't do that. 

Most people will need to **setup** a build target to match their build system and what they want to build for. Do  `$ rake -T` for all the possible options - you won't be able to do all of them -- If you are on Windows the next command is `rake win32:setup:win7`. If you are on OSX , then `rake osx:setup:xmavericks` is your choice.  If you are running Linux then `rake linux:setup:x86_64_linux`, `rake linux:setup:i686_linux`, or `rake linux:setup:pi2` depending on what you are build with. 

Yes, there are many other tasks shown - Ignore them - half probably don't work for you and the ones that do will be discussed later.

In the autoconf paradigm you've _partially_  done a './configure`. Now you need to do the rest by creating a custom.yaml file where you specify where Ruby is, where you put the dependent libs and which gems you want and where they are. Some people put them on the E: drive or the C:drive or drive:? with a name of their choice. Nearly Impossible learn that from a script. win7-custom.yaml allows yours to be different than mine. Also true of xmavericks-custom.yaml. Linux is a little easier but it needs a x86_64-linux.custom.yaml | i686-linux.yaml | pi2-custom.yaml. Copy one and modify to fit your situation.  

With a proper custom.yaml and the correct rake setup command then you've done the equivalent of ./configure in the autoconf world. In that world there's usually 'make distclean' or make 'realclean' that undoes the configure -- start anew, I did something really wrong for configure.  Shoes has `rake clobber` If you use that then you need to start again with the proper `rake *:setup:*` command. 

Now you can do `rake` and `rake clean`, just like `make` and `make clean` in a autoconf open source project. 

On the first 'rake', our scripts will determine you haven't done what we call the 'setup' which copies a butt load of code and files to a semi-permanent directory in your shoes3 directory (win7, xmavericks, x86_64-linux....) it also copies the gems you asked for.  This only happens once - unless you do `rake clobber` (to really start over). Inside the Rakefile(s) that location is TGT_DIR

The `rake`  will proceed to compile C/Cocoa files that are newer than the object files in TGT_DIR/tmp which will be all of them on the first 'rake' If it ends w/o fatal error messages, you can run it `win7\cshoes.exe`  or `./cshoes` for osx or ./x86_64-linux/shoes for Linux (or ./pi2/shoes or ...)

Congratulations! 

## Where fun begins:

If you want fix a bug in Shoes or add some code then just edit the C file, `rake` will only compile that file and link a new shoes you can test. If you edit the static-manual-en.txt or one of .rb files in lib/ and `rake`, we still have to do a link but the manual change/ruby will be copied to the setup (aka TGT_DIR} without the multiple minutes of doing the setup copy and all the compiles of things that didn't change,  30 secs vs 2 minutes (or 20 minutes on a pi2)

You can do as many `rake` as you like as you update and test things and just like the autoconf `make` it only compiles/copies what is needed and nothing more. Note: like autoconf there maybe bugs in the scripts so be developer wise. 

`rake clean` clears out the object file - so that will cause a recompile of everything (but the setup is still good) `rake clobber` removes the setup (e.g. ./configure)

### Performance Issues.

I build Shoes from a network drive seen in Windows (samba/CFS mount) or NFS mount (pi, osx). Write speed is not an NFS feature and the pi network device is not a speed demon. R/W from a flash chip(pi) is very not speedy either and Shoes building does a lot of I/O. Samba is fast enough, for me.  Anyway, that TGT_DIR which would normally be in your shoes3 source directory can be redirected. For example, I have an external USB drive on the pi3 as /mnt/backup which is many time faster than NFS. Still slow but not gawd awful. In the shell (.bashrc or .profile or somewhere) I set `export NFS_ALTP=/mnt/backup/build/` and most of the writes(setup, compile output, horsing around) go to there.  That trailing '/' on the export is important if you're going to use this feature.






 