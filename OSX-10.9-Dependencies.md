In order to build Shoes for old versions of OSX you need dependent libraries that are properly compiled. This is hard to do if for example you want to build Shoes 10.9 from 10.10 or 10.11.  The homebrew package manager is not up to the task. Trust me. So, we're going to do something similar to Windows - Build them ourselves. We do that in Linux too if we are building Shoes for distribution but in that apt-get works.

Basic Idea:
* Get 10.9 and xcode command line tools installed in a VM in Parallels (or Oraclebox - it can be done). * Compile Ruby and it's dependencies and install into /usr/local. 
* Compile all the Shoes dependencies into /usr/local
* Build Shoes. 
Simples! Except it isn't.

## OSX 10.9 install in OracleBox.

This is a giant pain in the ass! Give yourself 40GB of disk space and a couple of days. Maybe more.
Even more time if you want to mount an NFS disk. You might as well create two VM's 'test' and 'develop'.

Test doesn't need the NFS stuff. Bare bones there. 

### get an 10.9 iso
### install xcode and command line tools
### decide how badly you want to upgrade xcode. 
### get NFS or CIFS (samba) working, if needed. It is.
### Suffer if you ma

## Ruby build
OSX 10.9 has most of the things we need for a decent Ruby (2.1.7 in this case). By default, it includes Tcl and Tk gems which we don't want. It doesn't build dbm but we don't use it (Sdbm is fine) 

Then there is openssl. brew will build it (a pre built binary is my guess). I couldn't get it to build so I installed brew and used it to get openssl built (openssl-1.0.2d) 

Building Ruby is not that difficult. Download 2.1.7 (this example). I put the tar ball in ~/build
`cd` into there. untar it `tar -xvf ruby-2.1.7.tar.gz`. Create this `osx-ruby.sh` file in ~/build
```
#! /bin/bash
# copy this to the ruby dir or soft link it.
# execute it instead of ./configure
./configure \
  --enable-shared \
  --enable-load-relative \
  --disable-install-doc \
  --with-openssl-dir=/usr/local/opt/openssl \
  --without-tk --without-tcllib --without-tcltk \
  --prefix="/usr/local"
```
We need to get ruby gems updated to something current. So check to make sure your path has /usr/local/bin ahead of everything and `ruby -v` returns the correct version. `sudo -s` and 
```
gem install rubygems-update
update_rubygems
```
A note about sudo: (I give myself rw permissions to /usr/local just like brew does) so it might not be required to `sudo make install` then again, maybe it is. Of course, you do a `gem -v` to verify. 2.4.8 for me (install of 2.2.5). Good enough.

## Shoes deps.
Note: I have the Shoes source code in a nfs share on my Ubuntu ~/Projects which is mounted in the Virtual Machine as ~/Projects. Big surprise. NFS performance sucks in OSX and it sucks even more in a OSX VM like I'm using for 10.9. There is a ~/Projects/shoesdeps/src/ that contains all the source code for building the deps for Windows with configure scripts that put the `make install` into ~/Projects/mingw

There is a ~/Projects/shoesdeps/10.9 directory that has the /bin, /etc/, lib/ opt/ share/ that I'll copy from from my 10.9 VM but that's for later. (Remember to maybe not copy Cellar stuff) so lets build the deps. Cd to where the source code is (~/Projects/shoesdeps/src for me).

### pkg-config

yes you need to do this.

### gettext-0.19.4
Download and expand. I'm trusting you to figure out how to download, expand and where to put it. I also have issues with nfs getting locked up so sometimes I copy the source in my VM local ~/build.

Create script `osx-gettext.sh`:
```
! /bin/bash
# execute it instead of ./configure
export dest="/usr/local"
./configure \
  --prefix=${dest}
```
cd into gettext-0.19.4
'make clean' 
'../osx-gettext.sh`
`make`
`sudo make install`

This probably won't go as well as I've shown here.  Work through it. It gets easier from here.