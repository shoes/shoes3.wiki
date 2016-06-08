# Shoes 3.2 Instructions
This is not as simple as anyone would like. There are many tasks and things to remember. If you are not comfortable with the Windows cmd shell then you will become frustrated. Sorry.

Shoes has dependencies, primarily Ruby, GObject/GLib, Gtk2 and a few others. That's **after** you get the development stuff setup.  Here's outline of what we need to do:
* Development setup
* Dependencies
* Get Shoes and modify Rakefiles
* Build and test Shoes
* Profit!

One more thing. I'm using a Windows 7 in an OracleBox VM. It's known to work on a native Windows 8.1. It _might_ work on XP  I install stuff to C:, just like a normal Windows system.

I also have an E: which is a network share mapped to a CIFS (Samba) server that holds my Projects directory (folder). That's where the Shoes source code is (shoes3.2) and the shoes deps directories live in(shoesdeps/mingw). You don't have to imitate my setup but you do have to remember how mine might differ from yours as you read further. 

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
Download the pre-compiled libraries and headers [from here.](http://shoes.mvmanila.com/public/shoesdeps/mingw/ming-Shoes-3.3.1.tar.gz) It will expand into a `ShoesDeps` directory. Thats is your DEPSDIR, `e:\projects\shoesdeps\mingw` for me. Remember where that is - we need to edit a file or two later to enter that information. 

Skip past the Hard way discussion(s).
### Hard way
Make your DEPSDIR folder (c:\sandbox or c\your-choice\of\location). 

Make another folder to hold all the downloaded and unzip'd and untarred stuff.  (you can use DEPSDIR)

Point your browser to [Shoes copy of src deps.](http://shoes.mvmanila.com/public/shoesdeps/src)

First get the gtk2 binary bundle and expand that zip into your DEPSDIR. You should see the usual Linux style directories: bin,lib,share,include and so on in DEPSDIR

That's not complete enough to build Shoes. We need libgif, libjpeg and sqlite3. While your there, grab those .sh scripts. Some of those are tarballs (tgz) use 7zip to expand them. 

I like to keep things nice and tidy so when I compile and install the lib it goes into the DEPDIRS include and bin and lib directories along with the stuff in the gtk+ bundle. 


* Get an **msys shell** (cmd shell won't work here). The best is to start a cmd shell and run C:\DevKit\myss.bat  We have to use the msys shell window now. 
* cd into where ever you extracted and uncompressed `giflib-4.2.3`. cd into giflib-4.2.3 (or the version you have) For me, that would be` $ cd /e/shoesdeps/mingw/gliblib-4.2.3`
*` $ ./configure --prefix=/e/shoesdeps/mingw`  (for me). That runs for a while displaying a lists of tests can configuration tests.  the --prefix= on the command like tells configure where to install after building libgif. 
* `$ make` which displays all the compiling stuff. 
*` $ make install` which copies things to that --prefix= location. 

There are many options to ./configure. I like to use a script to do the configure. Take a look at the cross-gif.sh script. That one won't work for you, it's part of a cross compiling setup but the important part is to document what you did in case you need to repeat it.

Now do something similar for the jpeg-9 directory. configure,make,make install. 

The sqlite3 directory is different. Copy the dll to DEPSDIR/bin, the two .h files to DEPSDIR/include and I suppose the .def goes in DEPSDIR/lib

Of course you could download and build sqlite3 [from source.](http://www.sqlite.org/download.html) Of course you'll read the INSTALL and README files several times. 

You could download the gtk2/gobj/glib/cairo/pango source that makes up the gtk+bundle. Expect to spend days and days on that path

## Get Shoes Source and modify Rakefiles

Download [Shoes Source](https://github.com/Shoes3/shoes3) - over in the right side are options to clone it with git or download a zip. If you decide to fix something and you want to send the fix back to us, that will be lot easier for you and us if you install git, get the github account, and clone. 

If you're using an IDE like NetBeans you'll have some additional fun getting things setup. 

Read [[Shoes Rakefiles]] for a background on targets, loose shoes and tight shoes. We are going to build Tight Shoes (one you can ship to someone else)

### set the target
Get a Command shell window. **Not** a msys shell (unless you feel lucky and you could).
* cd to the directory with the Shoes 3.2 source code. 
* `$ rake -T` will list all the targets (you can't build them all from windows) but it's nice test to make sure your in the properly place. 
* `$ rake win32:setup:tight`    that tells the rakefiles that any  build, package, clean or install commands will use that target.

### modify the target and build
Shoes 3.2.22 has a new way to do this: [[Custom.yaml]]
You need to modify the env.rb file in make/tightmingw/  You need to tell it where the DEPSDIR is look for this line near the top of file (line 3 at the moment):
`ShoesDeps = "E:/shoesdeps/mingw"`
It's Ruby Constant that contains a Ruby String. Replace with your DEPSDIR. Use the full path, not ../../ relative stuff. 

Down around line 89 are these three lines
```ruby
bindll = "#{ShoesDeps}/bin"
rubydll = "C:/Ruby21/bin"
devdll = "C:/Devkit/mingw/bin"
```
Set the rubydll to where your ruby bin is (it's got ruby dependent dlls in it like libyaml.dll)
Set the devdll to where Devkit mingw bin is - it has a libwinpthread-1.dll

* `$ rake`    or `$ rake build` if you like to type,  will start the build (compile, link, copy files)

If there are no errors, then in the tightmingw folder among many dll's will be cshoes.exe and shoes.exe. you can and should cd into tightmingw and see if they run. Both will give off warning messages about fontconfig and missing fonts. 

If the build died,  You have some debugging work. Fix what you think is wrong. If the build died while building ftsearch, chipmunk, hpricot or sqlite you must `$ rake clean` before trying another `$ rake`

## Build an Shoes installer
This is **not** the same as packaging a script or shy (which might include Shoes)
The procedures below are for when you want to build Shoes-3.2-gtk-32.exe and you don't want to use the normal Shoes you could have downloaded. 

There's another rake command, `$ rake stub` which compiles the target's stub. You probably don't want to change the stub or do the `rake stub` and you should expect and respect that any you change in the stub is going to cause all kinds of problems for you users and you. It's even possible the `rake stub` will fail to build.

`$ rake package` will build the target's Shoes installer (not your script/app installer, that's different). Package here means Shoes and nothing but Shoes. It uses the NSIS (Unicode version) and some .nsi files to create a Shoes installer from that tightmingw/ directory and puts it in the pkg/directory. There are good reasons why you might want to do this on your system. If you double click the installer in pkg/ it's going to run the shoes installer which copies Shoes into system space (by default) registers Shoes in the menus and sets the PATH for _new_ cmd shells. 

Beware! Be wery, wery careful! You and/or Windows will get confused about Shoes in system space and the Shoes in tightmingw/  Now would be a very good time to $ rake clean, close all the command shells, empty the recycle bin. You probably should reboot Windows so there is no chance the can find the unpackaged Shoes.

# Appendix/References
* git installation for windows
* netbeans for windows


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