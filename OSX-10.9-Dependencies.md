In order to build Shoes for old versions of OSX you need dependent libraries that are properly compiled. This is hard to do if for example you want to build Shoes 10.9 from 10.10 or 10.11.  The homebrew package manager is not up to the task. Trust me. So, we're going to do something similar to Windows - Build them ourselves. We do that in Linux too if we are building Shoes for distribution but in that apt-get works.

Basic Idea:
* Get 10.9 and xcode command line tools installed in a VM in Parallels (or Oraclebox - it can be done). * Compile Ruby and it's dependencies and install into /usr/local. 
* Compile all the Shoes dependencies into /usr/local
* Build Shoes. 
Simples! Except it isn't.

OSX 10.9 has most of the things we need for a decent Ruby (2.1.7 in this case). By default, it includes Tcl and Tk gems which we don't want. It doesn't build dbm but we don't use it (Sdbm is fine) 

Then there is openssl. brew will build it (a pre built binary is my guess). I couldn't get it to build so I installed brew and used it to get openssl built (openssl-1.0.2d) 

Build Ruby is that difficult. Download 2.1.7 (this example). I put the tar ball in ~/build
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
We need to get ruby gems updated to something current. So check to make sure your path has /usr/local/bin ahead of everything and `ruby -v` returns the correct version. `sudo sh` and 
```
gem install rubygems-update
update_rubygems
```
A note about sudo: (I give myself rw permissions to /usr/local just like brew does) so it might not be required to `sudo make install` then again, maybe it is. 

