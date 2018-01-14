Here's how I build everything. There are many ways to do this. Your choice is yours but lets discuss some requirements.  I have a command to build everything that I can put in cron ie invoke by hand. It calls scripts for each of the platforms I'm building. There is a pattern in each of those subordinate scripts - create the environment, connect to it, do a `rake <os>:setup:<target>`, `rake`, `rake package`, `rake clobber`

There are assumptions in that simple scheme you need to understand. The first is that all the 'builders, be they real boxes or virtual machines need to access the (1)source code and (2) they need a place to build to, **and** (3) we need a way to test that build and then we (4) need a way to copy it to the download site. I use an NFS server for (1) and (4) because Linux and osx machines can connec to NFS without a lot of trouble. Could you use a Windows/Samba/CIFS server- you could but you'll not be a happy camper.  

Consider those _Machines_ on the network. Some are real and some are Virtual Machines (VM) and some are/could be slightly less light weight chroots. But they are machines - with their own OS installed. If I can build Shoes for 6 (say) machines then there are 6 OS, virtual or physical, that have the build tools installed and the capability to connect to the source (1), deposit their build (4) and can be tested(3) if something goes wrong on a build - it will.

I have a physical Mac Mini with monitor/keyboard/mouse/desk-space and a Raspberry Pi3 with all the hardware it need to be a standalone computer.  I have  Virtual Machines (I use Oracle's Virtualbox) for the Window 7 testing and another VM for testing Win10 and a couple more VM for testing non debian Linux like Suse or Fedora/Red Hat. One can do this in OSX or FreeBSD instead of Linux.

A Mac system with a licensed ability to run Mac VM's (and you have valid Windows and OSX licenses) would be ideal. That is not what I have.  Let's look at the cron called script in ~/bin that I use to build everything.
```sh
#!/bin/bash
# Build all binary variations of shoes. This runs under
# my crontab so user name may not be set up for chroot
schroot -c debx86 -u ccoupe -- ~/bin/nbuild-shoes-x86_64
~/bin/nbuild-shoes-xwin7
# ssh to Mac mini and build. Fragile or brittle? You decide.
~/bin/nbuild-shoes-mavericks
~/bin/nbuild-shoes-yosemite
~/bin/nbuild-shoes-rpi
~/bin/nbuild-shoes-bsd
```
##  X86_64 Patterns for all
I change to a schroot and run a ~/bin/build-shoes-x86_64 (a bash script). Inside a schroot I'm no longer running Mint 18.1 - its a minimal Ubuntu 16.04 and I do mean minimal **but** I did have install linux in there with `debootstrap` and the `apt-get install` all the packages Shoes needs. Aside from the huge utility of debootstrap, schroots mount the users directory /home/ccoupe/ for me and it trims the $PATH variable down - it strips out all the Mint 18.1 rvm goodness - because I don't have rvm in the chroot. We may not even have ruby and if we do it's likely to be incorrect for our usage. Lets look at the nbuild-shoes-x86_64 script.
```sh
#!/bin/bash
echo "Build Shoes X86_64 for Linux"
cd /home/ccoupe/Projects/shoes3
rm -rf build_target
rake linux:setup:x86_64_linux
rake
rake package
rake clobber
ls -ld pkg/*-x86_64.install
```
I change directory to where the Shoes source is, clean up any left over build_target file, and tell rake to setup for an x86_64 build in Linux. Then it does the rake. You could run the Shoes here, if building by hand.The rake package creates the ...x86_64.install file and copy's it to the pkg/  This is the pattern for all builds, all architectures, all machines. 

### Where is Ruby
If you've been paying attention, you should ask "If is the ruby in this chroot is bad or non existent how can rake run? How does it know where the gems are?". When you did the `rake linux:setup:x86_64_linux` it created that `build_target` file and inside that file is `TGT_ARCH=x86_64-linux`. When you do the simple `rake` it sees you have a build_target file it reads it and uses that TGT_ARCH values to look for a "#{TGT_ARCH}-custom.yaml and loads it into rake. Mine looks like this:
```sh 
Ruby: /usr/local
Deps: 
Gemloc: /home/ccoupe/Projects/gems/rb23
Extloc: /home/ccoupe/Projects/gems/rb23
Exts:
Gems:
InclGems: 
  - chipmunk-6.1.3.4
  - sqlite3-1.3.13
  - mini_portile2-2.2.0
  - nokogiri-1.8.0
  - rb-readline-0.5.4
  - byebug-9.0.6
  - ffi-1.9.18
    # picky needs:
  - activesupport-5.1.2
  - concurrent-ruby-1.0.5
  - i18n-0.8.6
  - multi_json-1.12.1
  - picky-4.31.3
  - rack_fast_escape-2009.06.24
  - thread_safe-0.3.6
  - tzinfo-1.2.3
  - url_escape-2009.06.24
  - yajl-ruby-1.3.0
  # typhoeus
  - ethon-0.10.1
  - typhoeus-1.1.2
Debug: false
```
I've declared where my Ruby is, (/usr/local/[bin,lib,etc,share..]) which just happens to survive the $PATH rewrite of the schroot call. That also means I build the ruby by hand inside the schroot. It's not that hard to do. - See the wiki for instructions for how to to build Ruby for the machines of your interest.

"OK, I guess, Then what does that Gemloc: and the Deps: line do?" 

### Deps
Shoes needs many libraries (,dll, .so, .dylib) like libcairo, libpango and many more just to compile and link. In Shoes we call these _the Dependencies_. 
### Gems

