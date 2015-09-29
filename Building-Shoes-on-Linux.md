Building Shoes on Linux
=======================

## Please heed these warnings

* You should **not** use the Ruby that comes with your Linux distro except for the next step.
* You should install rvm or a similar ruby manager.
* You will read the rvm instructions and setup your bashrc or bash profile. 
* If you intend to create a Shoes that you can redistribute or embed (aka Tight Shoes) **You must** build Ruby from source or have rvm do it. Ruby **must be built** with the `--enable-load-relative setting`. It's not that difficult to build Ruby although you may have install other dependencies to get Ruby setup your way so that's kind of annoying. 
* You should build Shoes 3.2 with Ruby 2.1.x although Shoes 3.2 will work with 1.9.3 and up.

## This is a long post with 5 sections. You'll be scrolling around. 
* Dependencies
* Building Loose Shoes
* Building Tight Shoes
* Building Ruby
* Outdated info that might be useful

## Dependencies

There's no way to sugar coat this. It's annoying. It's very annoying and you'll probably fail a time or two and you have old instructions from here.  That's just going to happen but You can work through it. 

## Build Loose Shoes
This pretty easy. Edit make/linux/env.rb and change APP['GTK'] to GTK2 if you know what you don't want or have Gtk3.  Then `rake`

## Build Tight Shoes

This is a Shoes (Linux) that you can package up and distribute to someone else. It's not as easy. 
Have I told you to install rvm and get it working and then rebuild Ruby from source with `-C --enable-load-relative`? **It's essential**. Check the rvm build logs to see what's been compiled into your Ruby.

### Building Ruby
Shoes 3.2 uses the Ruby 'dbm' gem to maintain the downloaded image cache. Linux systems usually have something that Ruby can use. If not, you'll have to install gdbm and rebuild Ruby to find it.  

## old stuff where you might find clues but **you should not** willy nilly execute.

One should note that in the following, ```${SHOES_DIR}``` is just wherever you want to install your shoes installation to. If you are unsure what to use, just use ```~/shoes``` here. You can make this file hidden (to keep your filesystem navigator from getting cluttered) by using "~/.shoes" instead.

Linux users should install dependencies through the distro’s package manager (these are the yum, apt-get and so on commands you will see below).

## Building on Fedora

The following has been tested on Fedora 7, but should work on Fedora 6, CentOS v5 and RHEL5 as well: Warning out of date. 

    git clone git://github.com/shoes3/shoes.git ${SHOES_DIR}
    cd ${SHOES_DIR} 
    gem install bundler
    sudo yum install -y giflib-devel cairo-devel libpixman-devel pango-devel libjpeg-devel gtk2-devel libcurl-devel ruby-devel 
    bundle install
    rake

## Building on Debian - out of date

    git clone git://github.com/shoes3/shoes.git ${SHOES_DIR} 
    cd ${SHOES_DIR} 
    gem install bundler
    sudo apt-get install libcairo2-dev libpixman-1-dev libpango1.0-dev libungif4-dev libjpeg62-dev libgtk2.0-dev libsqlite3-dev libcurl4-openssl-dev portaudio19-dev ruby1.9.1-full rake 
    bundle install
    rake

## Building on Ubuntu 

    # Install dependencies
    sudo apt-get install git-core libcairo2-dev libpixman-1-dev libpango1.0-dev libgif-dev libjpeg-dev libgtk2.0-dev libsqlite3-dev libxslt1-dev makeself libxslt-dev libxml2-dev
    
    # Install RVM (see https://rvm.beginrescueend.com/rvm/install/ for detailed instruction) 
    bash < <(curl -s https://rvm.beginrescueend.com/install/rvm)
    echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm" # Load RVM function' >> ~/.bash_profile
    source ~/.bash_profile
    
    # Test RVM install (should output 'rvm is a function')
    type rvm | head -1
    
    # Install ruby and required gems
    rvm install 2.1.5
    rvm use 1.9.2
    gem install bundler
    
    # Clone Shoes source and build
    git clone git://github.com/shoes3/shoes.git ${SHOES_DIR}
    cd ${SHOES_DIR}
    rvm use 1.9.2
    bundle install
    rake

### Ubuntu notes

- Older Ubuntus may get  apt-get errors with portaudio19-dev, which was previously known as libportaudio19-dev.


## Generically:

    git clone git://github.com/shoes/shoes.git 
    cd shoes 
    gem install bundler
    bundle install
    rake

## Building on Arch Linux

There is a package available in [AUR](http://aur.archlinux.org/packages.php?ID=16598). If you have `yaourt` installed, just 

    $ yaourt -S shoes-git

Otherwise, build it like any other package from the AUR.

# How to Run

Once installed (wherever you set ```#{SHOES_DIR}``` to), you can run shoes by entering the command ```#{SHOES_DIR}/dist/shoes```. 

If you would prefer a desktop link that will start shoes for you, you can create a custom application launcher which points to this command. In Ubuntu, you can do this by right clicking on the desktop and selecting "Create Launcher" from the drop-down. Enter in "Shoes" for the name and the command ```#{SHOES_DIR}/dist/shoes``` into the "command" section. Note though that if you use a ```~``` in ```#{SHOES_DIR}```, you must replace that with the actual location of your _home folder_. If your username is ```bob``` on the computer, then you would replace ```~``` with ```/home/bob/``` in the command you enter into this field. Once you click "OK" you should be able to run shoes straight from your desktop. (You can also go through a similar process in order to make the application launchable from you Applications Menu).