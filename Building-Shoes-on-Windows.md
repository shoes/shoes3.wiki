# Shoes 3.2 Instructions
This is not as simple as anyone would like. There are many tasks and things to remember. Shoes has dependencies, primarily Ruby, GObject/GLib, Gtk2 and a few others. That's **after** you get the development stuff setup.  Here's outline of what we need to do:
* Development setup
* Dependencies
* Get Shoes and modify Rakefiles
* Build and test Shoes
* Profit!

## Development setup
Shoes uses the Ruby provided by the [[RubyInstaller Project]]. That includes a minimal MinGW project [[Msys]]. We also need the MinGW compiler.  This is the easy step if you don't get all clever. You want to select the 32 bit installer. It runs fine on 64 bit systems. It's what we use. Select the Ruby 2.1.5. Install it. 

Now we need the Compiler. Shoes uses the [[DevKit]] The naming convention may be a bit confusing.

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