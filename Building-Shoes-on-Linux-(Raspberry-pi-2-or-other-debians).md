This was almost too easy

My new Raspberry Pi 2, using Raspbian already has ruby 1.9.3 and git installed. Gcc is Debian 4.6.3-14+rpi1. 

I mounted the Shoes directory with NFS but it you want to download it from git
* `git clone https://github.com/Shoes3/shoes3.git`
* `cd shoes3`

While 1.9.3 is usable with Shoes3.2, it doesn't have rake. Might as well install rvm and Ruby 2.1.5 and a recent Rubygems version. 

Rvm 
`gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3`
`\curl -sSL https://get.rvm.io | bash -s stable`

logout and log back in and make sure ~/.rvm is in your PATH. Then do
`rvm install 2.1.5 -C --enable-load-relative`
which will trundle off and download some ruby dependencies before starting the build. 

```Installing required packages: gawk, libreadline6-dev, libssl-dev, libyaml-dev, libsqlite3-dev,
 sqlite3, autoconf, libgdbm-dev, libncurses5-dev, automake, libtool, bison, libffi-dev
```
Thank you RVM!

It will then proceed to downloading the ruby source, configure it (a slow process), compiling it (slower process). That was plenty of time to get another terminal open and install the Shoes dependencies at the same time.
`sudo apt-get install libgtk2.0-dev libungif4-dev libjpeg8-dev`
When they both finish I can build Loose Shoes. Just cd into the Shoes source directory
and 'rake'. That's it. `./dist/shoes` and it its running.

 