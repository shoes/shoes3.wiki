I'm using OracleBox on a Mac Mini but you could do in anything that has a VM capability. I'm not going to discuss how to set up the VM in any detail

I picked Debian because the UI is simple, old school and we don't want to fight GUI's just to get a couple of command line terminals. I prefer apt to other package managers. 

We'll start with getting a Debian netinst iso. Download [The 7.8 64 bit.](http://cdimage.debian.org/debian-cd/7.8.0/amd64/iso-cd/debian-7.8.0-amd64-netinst.iso). 

Create a 64 bit VM and Mount the .iso in the VM manager so the new VM will boot from the iso. Go through the delightful old time installer. It even knows its in a VM! It does take some time to download but we the time to plan the next steps. We'll probably have to remove the dvd (iso) and reboot. Then we'll have login, find a terminal, find a webrowser and check that we are communicating. I'll want to change the VM screen size to be a bit larger. Sounds simple. It was.

We even have gcc-4.7.2.5
We don't have sudo but we do have su
* enable sudo  -- google for instruction
* sudo apt-get install git
* sudo apt-get install build-essentials
* sudo apt-get install ruby     # this is 1.9.3 
* sudo apt-get install curl
* Install rvm   [Follow these instructions.](https://rvm.io/rvm/install) You'll have to deal with .bashrc/.profile mess yourself
* git clone https://github.com/Shoes3/shoes3.git
* rvm install 2.1.5 -C --enable-load-relative --enable-shared
* rvm use 2.1.5 --default
* sudo apt-get install libgtk2.0-dev libungif4-dev libjpeg8-dev 
* 