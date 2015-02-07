# Shoes 3.2 Instructions
This is not as simple as anyone would like. There are many tasks and things to remember. If you are not comfortable with the Windows cmd shell then you will become frustrated. Sorry.

Shoes has dependencies, primarily Ruby, GObject/GLib, Gtk2 and a few others. That's **after** you get the development stuff setup.  Here's outline of what we need to do:
* Development setup
* Dependencies
* Get Shoes and modify Rakefiles
* Build and test Shoes
* Profit!

One more thing. There's always one more thing. I'm using a Windows 7 in an OracleBox VM. It's known to work on a native Windows 8.1. It _might_ work on XP  I install stuff to C:, just like a normal Windows system.

I also have an E: which is a network share mapped to a CIFS (Samba) server that holds my Projects directory (folder). That's where the Shoes source code is (shoes3.2) and the shoes deps directories live (shoesdeps/mingw). You don't have to imitate my setup but you do have to remember how mine might differ from yours as you read further. 

## Development setup
Shoes uses the Ruby provided by the RubyInstaller Project. That includes a minimal MinGW project [[Msys]].  This is the easy step if you don't get all clever. You want to select the 32 bit installer. It runs fine on 64 bit systems. It's what we use. Select the  [Ruby 2.1.5](http://rubyinstaller.org/downloads/). **Do NOT select the (x64)**. Install ruby. Accept the defaults.

Now we need the C Compiler. Shoes uses the Development Kit which is what the RubyInstaller and the dependencies in the next section are written for. **We don't support the Microsoft compilers.** Don't bother trying or asking about them.

The naming convention for the MinGW C compiler may be a bit confusing. Make sure you get the 32 bit 4.7.2 or higher devkit **but not the 64 bit**. The compiler is named 'mingw-w64-32' **(you want)** and mingw-w64-64 (you don't want. Do the right thing here or we'll mock you after many wasted hours of frustration on your part. From the [download page](http://rubyinstaller.org/downloads/) select the correct one. Install it. Accept the defaults.

Play around with your ruby. If you don't know how to test that your new ruby is OK enough then you should find a book or online tutorial to help you - it will not get simpler from here on. Know your limits. Remember your goal. Move cautiously and with knowledge. 

You'll want to download the [7-zip program](http://www.7-zip.org/) and install it. 

You should probably install git and get a free account at github.com. You don't have to, but you should.

### pkg-config
You'll need a pkg-config. I used pkg-config-lite and I installed it where they said to in c:\MinGW\bin. That said, pkg-config in the gtk bundle works fine. For me.

### NSIS
nsis is the installer builder. [Get it here.](http://code.google.com/p/unsis/downloads/list)

## Dependencies
Now it gets ugly. There's a couple of ways to do this correctly and many ways to get it wrong. Expect trouble. Dependencies are Libraries (.dll) and Header files (.h). and other Windows required stuff. You need a directory to put the stuff in. I use E:\shoesdeps\mingw. If you want to use C:\shoesstuff or c:\sandbox that's your choice. It would be best not to use a space in the names. OK?  Where ever it is, lets call it DEPSDIR for short. 

### Easy way
Download the pre-compiled libraries and headers [from here.](http://shoes.mvmanila.com/public/shoesdeps/mingw.zip) It will expand into a `mingw` directory. Thats is DEPSDIR, `e:\projects\shoesdeps\mingw` for me. Remember where that is - we need to edit a file or too later to enter that information. 

Skip past the Hard way discussion.
### Hard way
The hard way to fill up your DEPSDIR would be to download all the source code to _another_ folder and build all the libraries and install them to DEPSDIR. That could take hours (or days if you start build the gtk2 stuff).

Here's a secret. Those deps won't change change anytime soon (if ever) Nor do they really affect what Shoes does or doesn't do. So you can copy them from someone who has done the work. That's what I did.
I downloaded and expanded the gtk2 bundle [My courtesy copy](http://shoes.mvmanila.com/public/shoesdeps/mingw/gtk+-bundle_2.24.10-20120208_win32.zip)

Expand that zip into your DEPSDIR. You should see the usual Linux style directories: bin,lib,share,include and so on. 

That's not complete enough to build Shoes. We need libgif, libjpeg and sqlite3.   The best way is to find and download the latest source and build them - which is a pain in the behind if you don't know what your doing or you don't know which version to download. To save you some effort, you can get the gif and jpeg source used in Shoes 3.2 from [shoes 3.2  blog site](http://shoes.mvmanila.com/public/shoesdepsrc)

I like to keep things nice and tidy so when I compile and install the lib it goes into the DEPDIRS include and bin and lib directories along with the stuff in the gtk+ bundle.  You could put them somewhere else and modify the rakefile (make/tightmingw/env.rb ) but that gets kind of ugly and it's already ugly.

### Find and Download libgif.
* I'm going to use [this one from my website](http://shoes.mvmanila.com/public/shoesdeps/mingw/giflib-4.2.3.tar.bz2). Drag it from you Download folder to place.  Expand it to someplace. 
* Get an **msys shell** (cmd shell won't work here) and cd to where ever you extracted and uncompressed `giflib-4.2.3`. I'm going to use my locations instead of the generic DEPSDIR  (e:/shoesdeps/mingw) for the rest of the example
* ./configure --prefix=/e/shoesdeps/mingw

That will churn for awhile and tell you it can't find the compiler in your path. Guess we need to set up msys


## Get Shoes Source and modify Rakefiles

Read [[Shoes Rakefiles]] for a background on target
## Build and test Shoes
* cshoes.exe and shoes.exe
* uninstall

## Build installer
* stub
* NSIS

# Old Instructions
(taken from [here](https://github.com/ashbb/shoes_hack_note/blob/master/md/hack019.md))

Building Shoes for Windows
====================

Install Ruby 1.9 [i386-mingw32]
-------------------------------

- download and execute [rubyinstaller-1.9.2](http://rubyinstaller.org/downloads/) (Now [p136](http://rubyforge.org/frs/download.php/73722/rubyinstaller-1.9.2-p136.exe) is the latest)


Install MSysGit
---------------

- download and execute [msysGit](http://code.google.com/p/msysgit/downloads/list) ([Git-1.7.1-preview20100612.exe](http://code.google.com/p/msysgit/downloads/detail?name=Git-1.7.1-preview20100612.exe&can=2&q=) or [msysGit-netinstall-1.7.1-preview20100612.exe ](http://code.google.com/p/msysgit/downloads/detail?name=msysGit-netinstall-1.7.1-preview20100612.exe&can=2&q=))


Create c:\shoes_dev directory
----------------------------

Right now, C:\shoes_dev is hardcoded in the rakefile, so it has to go here.

- open Windows' console window
- cd c:\
- git clone git://github.com/ashbb/rubyinstaller.git shoes_dev


Create c:\shoes_dev\sandbox directory
------------------------------------

- cd c:\shoes_dev
- mkdir downloads
- download [all files](http://www.rin-shun.com/shoes/MinGW/downloads/) into c:\shoes_dev\downloads
-- You can do this by typing `$ cd c:/shoes_dev/downloads && wget -cm -nd http://www.rin-shun.com/shoes/MinGW/downloads/`
- cd c:\shoes_dev
- rake

Note: If the rake command fails with an error that looks like this:

<pre>
"C:/shoes_dev/sandbox/extract_utils/7z.exe" x -y -o"C:/shoes_dev/sandbox/portaudio"  "c:/temp/extract_sandbox_4892/pa_snapshot.tar" > NUL
rake aborted!
Command failed with status (2): ["C:/shoes_dev/sandbox/extract_utils/7z.exe...]
</pre>

see the Troubleshooting section below.

Note: Updated the above [dependencies list](http://www.rin-shun.com/shoes/MinGW/downloads/). Now you can build Shoes on both Windows XP and 7!

Create c:\shoes_dev\sandbox\deps_cairo_1.8.10 directory
------------------------------------------------------

- cd c:\shoes_dev\sandbox
- mkdir deps_cairo_1.8.10
- download [deps_cairo_1.8.10.zip](http://www.rin-shun.com/shoes/MinGW/deps/) file and unzip that into c:\shoes_dev\sandbox\deps_cairo_1.8.10


Create c:\shoes_dev\sandbox\deps_vlc_0.8 directory
------------------------------------------------------

- cd c:\shoes_dev\sandbox
- mkdir deps_vlc_0.8
- download [deps_vlc_0.8.zip](http://www.rin-shun.com/shoes/MinGW/deps/) file and unzip that into c:\shoes_dev\sandbox\deps_vlc_0.8

Note: If you have [deps-win32-1.6.4-1.20.5_vlc.zip](http://github.com/downloads/shoes/shoes/deps-win32-1.6.4-1.20.5_vlc.zip). The vlc subdirectory is the same as deps_vlc_0.8.


Build Shoes with Video support
------------------------------

- cd c:\shoes_dev\sandbox
- git clone git://github.com/ashbb/shoes.git
- cd c:\shoes_dev
- rake interpreter:shoes:compile VIDEO=1

That's it! The c:\shoes_dev\sandbox\shoes\dist\shoes.exe is there. :-D

**NOTE**: When you use Policeman with Video support on Windows XP, launch with `--nolayered` option like this: `shoes --nolayered`


Build Shoes without Video support
---------------------------------

- cd c:\shoes_dev\sandbox
- git clone git://github.com/ashbb/shoes.git
- cd c:\shoes_dev
- rake interpreter:shoes:compile

That's it! The c:\shoes_dev\sandbox\shoes\dist\shoes.exe is there. :-D


Package Shoes
-------------

- cd c:\shoes_dev\sandbox\shoes
- set NSIS=C:\Program Files\NSIS  (See also [this](http://github.com/ashbb/shoes_hack_note/tree/master/md/hack006.md))
- rake installer

That's it! The C:\shoes_dev\sandbox\shoes\pkg\shoes-0.r1488.exe is there.   
You can install Shoes just one click. ;-)


Snapshot
--------

![building-shoes-with-mingw.png](http://github.com/ashbb/shoes_hack_note/raw/master/img/building-shoes-with-mingw-1.png)

<pre>
Shoes.app :title => 'Building Shoes with MinGW', 
  :width => 330, :height => 200 do
  
  background hotpink..orange, :angle => 90
  style Shoes::Caption, :stroke => white
  stack do
    caption strong("RELEASE_NAME: #{Shoes::RELEASE_NAME}")
    caption strong("RELEASE_ID: #{Shoes::RELEASE_ID}")
    caption strong("REVISION: #{Shoes::REVISION}")
    caption strong("RUBY_PLATFORM: #{Shoes::RUBY_PLATFORM}")
    caption strong("RUBY_VERSION: #{Shoes::RUBY_VERSION}")
  end
end
</pre>

Troubleshooting
------------------------
If, when you do "rake", you get an error that looks like:

<pre>
"C:/shoes_dev/sandbox/extract_utils/7z.exe" x -y -o"c:/temp/extract_sandbox_xxxx" "C:/shoes_dev/downloads/pa_snapshot.tar.gz" > NUL
"C:/shoes_dev/sandbox/extract_utils/7z.exe" x -y -o"C:/shoes_dev/sandbox/portaudio" "c:/temp/extract_sandbox_xxxx/pa_snapshot.tar" > NUL
rake aborted!
Command failed with status (2): ["C:/shoes_dev/sandbox/extract_utils/7z.exe...]
</pre>

(where xxxx is your temp directory's number) and C:/shoes_dev/sandbox/portaudio is empty, and instead of C:/temp/extract_sandbox_xxxx/pa_snapshot.tar you have C:/temp/extract_sandbox_xxxx/portaudio/ that contains uncompressed files, zip that directory:

<pre>
> "C:/shoes_dev/sandbox/extract_utils/7z.exe" a -tzip portaudio.zip "C:/temp/extract_sandbox_xxxx/portaudio"
</pre>

and put the resulting portaudio.zip in C:/shoes_dev/downloads, then change C:/shoes_dev/config/ruby_installer.rb line 257 to say:

<pre>
 :files => ['portaudio.zip']
</pre>
 
and try running rake again.


Note
----
- add Shoes icon ... done!
- launch Shoes without Windows' console
- merge the latest Shoes code ... done!
- update dependencies ... done! (Ruby 1.9.1p378 and libjpeg v8, so far)