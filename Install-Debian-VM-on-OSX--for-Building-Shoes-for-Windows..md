I'm using OracleBox on a Mac Mini but you could do in anything that has a VM capability. I'm not going to discuss how to set up the VM in any detail

I picked Debian because the UI is simple, old school and we don't want to fight GUI's just to get a couple of command line terminals. I prefer apt to other package managers. 

We'll start with getting a Debian netinst iso. Download [The 7.8 64 bit.](http://cdimage.debian.org/debian-cd/7.8.0/amd64/iso-cd/debian-7.8.0-amd64-netinst.iso). 

Create a 64 bit VM and Mount the .iso in the VM manager so the new VM will boot from the iso. Go through the delightful old time installer. It even knows its in a VM! It does take some time to download but we the time to plan the next steps. We'll probably have to remove the dvd (iso) and reboot. Then we'll have login, find a terminal, find a webrowser and check that we are communicating. I'll want to change the VM screen size to be a bit larger. Sounds simple. It was. I chose to only allocated 128MB to the video system which isn't enough for the fancy gnome3 system to run so I got the fallback GUI. Yay!

We have gcc-4.7.2.5. We don't have sudo but we do have su
* enable sudo  -- google for instruction

## Lets get a Ruby 
* `sudo apt-get install git`
* `sudo apt-get install build-essentials`
* `sudo apt-get install ruby`     # this got me 1.9.3 
* `sudo apt-get install curl`     # because rvm says to
* Install rvm   [Follow these instructions.](https://rvm.io/rvm/install) You'll have to deal with .bashrc/.profile mess yourself

## Tight Shoes
* `rvm install 2.1.5 -C --enable-load-relative --enable-shared`
* `rvm use 2.1.5 --default`
* `sudo apt-get install libgtk2.0-dev libungif4-dev libjpeg8-dev` 
* `git clone https://github.com/Shoes3/shoes3.git`
* `cd shoes3`
* `rake`
* `test with `dist/shoes``

Now you have Loose Shoes. You can run from ~/shoes3/dist/shoes or you could install it into the menu with a 'rake install'. I had to log out and back in for Shoes to show in the Programming menu (debian)

## Cross Compile
Now we want to setup for Tight Shoes - a Shoes you can distribute. In this example we want to go more extreme we want to build for Windows, not Linux.  We have several tasks ahead. We'll need to cross compile Ruby and before we do that we have to cross compile some libraries that Ruby wants. Then we have to get the Shoes dependent libs (gtk2, gif, jpeg) built for Windows and finally we can build Shoes for Windows.  Don't despair. It's not that hard. 

###
Let's get the gcc cross compiler.

`sudo apt-get install gcc-mingw-w64-i686`  That's gcc 4.6.3 - we might need to know that.

### Set up the cross building directories

We need a directory that the mingw compiler and the Shoes rakefiles can use to find all the stuff that might be in Linux /usr.  Places like /usr/bin and /usr/include and /usr/lib. Only we don't it to be /usr because that's what we are running on and is write protected from us stuffing mingw libs in a running Linux system.

`mkdir -p ~/shoesdeps/mingw`

We also need a directory to download all the source code libraries to and then when we build them, they'll get installed 