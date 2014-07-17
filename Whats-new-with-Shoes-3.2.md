For developers, there are many changes and you may not like them. I didn't either but it was the right thing to do.

Back when Ruby went to 1.9.3, Shoes compiled against 1.9.3 started to throw up error messages on the Linux terminal window. Mostly harmless (perhaps), but really annoying. That's what I wanted to fix first with Shoes and it lead to many changes. The problem was when Shoes asks ruby to initialize, ruby starts loading files (require) and it was hard coded to load from where Ruby was installed, **not** from Shoe's ruby copy. That cause encoding .so libs and some gem handling to be loaded from there and not from Shoes. That also caused some mostly hidden confusion with gem handling internals. There's another problem with - you can't copy a Ruby (Shoes) to another machine unless it already had a Ruby installed that would supply the internal requires. A Shoes linked to /home/ccoupe/.rvm/rubyies/ruby-1.9.3/ is not likely to work if your name isn't ccoupe and you use rvm.  That explains why Linux .runs never worked reliably. (It's also happens on OSX but the error messages are hidden). 

There is an option when you build Ruby to disable that and load from where the caller lives. That's --enable-load-relative, but it's not used often in my checks of Linux Rubies. You **can't depend** on your installed Ruby to be compiled for what Shoes needs. To distribute Shoes binaries, you have to compile your own Ruby, link to it and use it to copy from when when building a Shoes app/distribution. I know some of you will think I'm wrong. Perhaps you are more clever than I. 

**First rule:** Build your own Ruby to link with Shoes. 

Despite what you might hear, Ruby is fairly easy to build from source. What you might not want to do is install it over the top of your Ruby(s). Sadly, if the `make install` isn't run that Ruby isn't set up run. Not my rules. Of course if you're cross compiling an arm Ruby or Windows ruby you can even attempt to install it on a Linux box (without some magic - see below).

Second rule: You distribute TIGHT_SHOES. 

Once I realized what Ruby  1.9.3/2.+ is doing I came up with something I call LOOSE_SHOES.  This is a Shoes that will only build and run on your system. Only a small chance in hell it will work for anybody else. It doesn't have it's own copy of Ruby it links to what you used to compile with. It doesn't have copies of libjpeg and libgif and so on. That makes it really fast to compile and it's small. Since it uses your Ruby, it has access to the gems you've installed. It also uses symlinks to lib/shoes/lib so if you working on Shoes Ruby code, you don't have to compile Shoes to test it. I did write an installer task to copy it to ~/.shoes/federales and set up a menu entry (Linux). The rake files won't let you package or distribute a LOOSE_SHOES. I'm sure you can see why.  Loose Shoes doesn't live in the sandbox.  

What I wanted to do from the very beginning was use my Ubuntu (intel box) to build Shoes for Raspberry. I thought it might be something the 'pi' crowd would like. (you can build from source on a pi if you have some spare hours). I wanted to cross compile Shoes. Then I realized that even X86_64 and i686 Shoes would have to be cross compiled for Linux distribution. And I could leverage my earlier attempt at trying to cross compile the Windows Shoes. 

I've spent a lot of time poking around the the Shoes rakefiles and the kindest thing I can say is _they work_. I tried to clean them up but now there are 5 platforms (loose) and 3 (tight) that only seem similar. To quote Larry the Cable Guy, "Lord, I apologize".

The default build is LOOSE Shoes. You still have to figure which packages to install for your Linux.  To build a Shoes you can copy to someone else, You have to do a lot of work. It's not hard work but it does take time to get it set up.  The rakefile has some new tasks with Shoes 3.2

`ccoupe@bronco:~/Projects/shoes3.2$ rake -T`
`rake build                      # Does a full compile, for the OS you're ru...`
`rake clean                      # Remove any temporary products`
`rake clobber                    # Remove any generated file`
`rake default                    # Same as `rake build'`
`rake install                    # Install Shoes in your  ~/.shoes Directory`
`rake linux:setup:clean          # Remove cross compile setup`
`rake linux:setup:crosspi        # Cross compile to Raspberry pi`
`rake linux:setup:mingw32        # Cross compile to MingW32 (Gtk)`
`rake linux:setup:msw32          # Cross compile to Windows Native GUI`
`rake linux:setup:x32            # Cross compile to i686 32bit linux`
`rake linux:setup:x86            # Cross compile to x86_64-linux`
`rake osx:deps:homebrew:install  # Install OS X dependencies using Homebrew`
`rake osx:setup:clean            # Setup to build Shoes just for my Mac (def...`
`rake osx:setup:gtk2             # Setup to Fail! Shoes/Gtk2/OSX 10.9+`
`rake osx:setup:mavericks        # Setup to build a distributable Shoes`
`rake package                    # Package Shoes for distribution`

You use linux:setup:xxxx to say you're cross compiling. Then build,clean,package use a different set of rakefiles. use the :clean option to go back to normal. Even osx builds are done this way (on OSX)