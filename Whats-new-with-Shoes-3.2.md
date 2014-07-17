For developers, there are many changes and you may not like them. I didn't either but it was the right thing to do.

Back when Ruby went to 1.9.3, Shoes compiled against 1.9.3 started to throw up error messages on the Linux terminal window. Mostly harmless (perhaps), but really annoying. That's what I wanted to fix first with Shoes and it lead to many changes. The problem was when Shoes asks ruby to initialize, ruby starts loading files (require) and it was hard coded to load from where Ruby was installed, **not** from Shoe's ruby copy. That cause encoding .so libs and some gem handling to be loaded from there and not from Shoes. That also caused some mostly hidden confusion with gem handling internals. There's another problem with - you can't copy a Ruby (Shoes) to another machine unless it already had a Ruby installed that would supply the internal requires. A Shoes linked to /home/ccoupe/.rvm/rubyies/ruby-1.9.3/ is not likely to work if your name isn't ccoupe and you use rvm.  That explains why Linux .runs never worked reliably. (It's also happens on OSX but the error messages are hidden). 

There is an option when you build Ruby to disable that and load from where the caller lives. That's --enable-load-relative, but it's not used often in my checks of Linux Rubies. You **can't depend** on your installed Ruby to be compiled for what Shoes needs. To distribute Shoes binaries, you have to compile your own Ruby, link to it and use it to copy from when when building a Shoes app/distribution. 

There was one more problem. That hard coded place that ruby init looks for is 'lib/ruby/1.9.3' and Shoes 3.1 (and 3.0) had the ruby files in ruby/1.9.3 (or something like that). This used to get patched up in cache.rb when Shoes starts up but all this happens before one line of Shoes gets a chance to run. So files were moved around to be consistent with what Ruby wants. **Demands** is a better word. In fact there was a lot of cache.rb that attempted to fool Ruby instead of work with Ruby. I'll probably forget to write up what happens when compiling Shoes extensions like ftsearch and chipmunk. 

I know some of you will think I'm wrong about having to build your own ruby. Perhaps you are more clever than I and you can bend Ruby C to your will. 

### First rule: Build your own Ruby to link with Shoes. 

Despite what you might hear, Ruby is fairly easy to build from source. What you might not want to do is install it over the top of your Ruby(s). Sadly, if the `make install` isn't run that Ruby isn't set up run. Not my rules. Of course if you're cross compiling an arm Ruby or Windows ruby you can even attempt to install it on a Linux box (without some magic - see below).

### Second rule: You distribute TIGHT_SHOES. 

Once I realized what Ruby  1.9.3/2.+ is doing I came up with something I call LOOSE_SHOES.  This is a Shoes that will only build and run on your system. Only a small chance in hell it will work for anybody else. It doesn't have it's own copy of Ruby it links to what you used to compile with. It doesn't have copies of libjpeg and libgif and so on. That makes it really fast to compile and it's small. Since it uses your Ruby, it has access to the gems you've installed. It also uses symlinks to lib/shoes/lib so if you working on Shoes Ruby code, you don't have to compile Shoes to test it. I did write an installer task to copy it to ~/.shoes/federales and set up a menu entry (Linux). The rake files won't let you package or distribute a LOOSE_SHOES. I'm sure you can see why.  Loose Shoes doesn't live in the sandbox.  

What I wanted to do from the very beginning was use my Ubuntu (intel box) to build Shoes for Raspberry. I thought it might be something the 'pi' crowd would like. (you can build from source on a pi if you have some spare hours). I wanted to cross compile Shoes. Then I realized that even X86_64 and i686 Shoes would have to be cross compiled for Linux distribution. And I could leverage my earlier attempt at trying to cross compile the Windows Shoes. 

I've spent a lot of time poking around the the Shoes rakefiles and the kindest thing I can say is _they work_. I tried to clean them up but now there are 5 platforms (loose) and 3 (tight) that only seem similar. To quote Larry the Cable Guy, "Lord, I apologize".

The default build is LOOSE Shoes. You still have to figure which packages to install for your Linux.  To build a Shoes you can copy to someone else, You have to do a lot of work. It's not hard work but it does take time to get it set up.  The rakefile has some new tasks with Shoes 3.2

You use linux:setup:xxxx to say you're cross compiling. Then rake build,clean and package use a different set of rakefiles. use the linux:setup:clean option to go back to normal. Even osx builds are done this way (on OSX)

### Rule 3 Chroot is your friend.

You _could_ set up Virtual Machines for each platform and then log in and build shoes there. I felt that was not an elegant way to build Shoes in an automated fashion. Before you tell me I'm wrong, just let me tell you that I have a cron job that runs once a week and builds all five platforms in under 5 minutes  of wall time (and most of that is in Windows NSIS installer)

I run Ubuntu Linux. It and other Debian derivatives have 'deboostrap' which will populate a chroot with just enough of a Debian system to run apt-get. You have to login to the chroot to do anywork - like running `apt-get update` or building Ruby. Understanding is hard until the light bulb goes on and then you'll giggle with joy. Even better, I have a schroot version of chroot.  You can read all about with some google searches or even my posts at the Shoes 3.2 blog 

The raspberry pi chroot is a little different. You have to install qemu properly so that when in that chroot the arm code (raspbian linux) runs in the qemu emulator. Then debootstrap raspian and build your own ruby with --enable-load-relative. It's not fast, but it might be faster than the native pi and how often do you build need to build Ruby?  Because it is slow, I don't run the Shoes build in the raspberry pi chroot. I just copy the libs in there and use a cross compile running on X86_64. 

MinGW/Windows build doesn't have a chroot. It does have a directory like a chroot where everything is downloaded and cross compiled if needed. Gtk2 binaries are available MinGW - use them. Cross compling your own Ruby for Windows is a major pain in the ass and even harder if you want a full Ruby (openssl, gdbm) extensions.  You don't have to do very often, once it's working.

### Rule 4: RbConfig::Config is a curse word.
### Gems
### Cobbler