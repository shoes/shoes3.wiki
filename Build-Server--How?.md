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
Shoes needs many libraries (,dll, .so, .dylib) like libcairo, libpango and many more just to compile and link. In Shoes we call these _the Dependencies_.  Remember how I said I had to do a bunch of `apt-get installs` when setting my schroot? That put those libraries in /usr/lib locations of the chroot (**not** in my outer Mint 18.1's /usr/lib)
Since this Dep: line is empty it means to use the system locations. When we get to Windows and OSX this won't be so simple or pleasant so we provide a way to pre-compile them and distribute them separately. We'll talk more about this.

### Gems
Gemloc: in the custom.yaml is where the gems enumerated with InclGems: are located. "Why aren't they in that /usr/local/lib/ruby you created?". They were, might still be, once you install them by hand from the schroot cmd line, `gem install --no-doc` . There is no way to know if Windows, OSX, or Linux users have all the tools and libraries needed to build **'native'**. Most your end users will not the tools - **You** have to build the gems for them. Once you've done that, why not save the prebuild gems somewhere for other developers to quickly use?  There are tools in gemutils/ to make that easier for you.

### Blank Extloc, Ext, and Gem lines in yaml
These are historical. Some gems were actually extentions but anymore. Once you've got things working you can try deleting them from your custom.yaml and see what happens.  You'll be be pretty savvy by then. Do it later. 

## Recap
We've take a peek at the build process - time for a recap. I export ~/home/ccoupe/Projects via NFS or VirtualBox's shared folder or schroot. Those _machines_ can connect to and R/W to Projects/shoes3, Projects/gems, Projects/shoesdeps. Projects/shoes3 has the git clone/repo and .gitignore and other git setup, _usually_. Each of those machines has pre-built dependencies, pre-built Ruby and pre-built gems. I hesitate to call it a design pattern but its a design concept you should accept until have enough cross platform hardware and skills to fix. Every platform has it's unique quirks. I'm going to go through in increased complexity.

## Machine Details
Don't get overwhelmed. Read once or twice or thrice. 

### Raspberry PI
Just another Debian right?  It's actually a pi3 with its own boot dive (USB) The pi2-custom.yam has this (abbreviated) 
```sh
Ruby: /home/ccoupe/shoesdeps/pi3 
Deps: 
Gemloc: /home/ccoupe/Projects/gems/rb23
Extloc: /home/ccoupe/Projects/gems/rb23
...
...
```
Lets parse and think. I built a Ruby **on** the Pi3 and it put on the Pi3's disk `/home/ccoupe/shoesdeps/` which IS NOT THE SAME AS '/home/ccoupe/Projects/shoesdeps.  PI compiles are slow and NFS writing just makes 'very slow' into "I may dies before this finishes!" What about the ~/bin/nbuild-shoes-rpi? Pay attention, it gets fun.
```sh
#!/bin/bash
ssh ccoupe@pi3 <<'ENDSSH'
echo "Build Shoes rpi3"
export NFS_ALTP=/home/ccoupe/build/
cd ~/Projects/shoes3
rm -f build_target
rake linux:setup:pi2
rake
rake package
rake clobber
ENDSSH
ls -ld /home/ccoupe/Projects/shoes3/pkg/*armhf.install
```
Whoa! We create a script from the bash script and ssh in to run that script. So we have ssh setup between 'bronco' my big Linux box and machine named pi3. Thats a pain (hint: man ssh-copy-id). 

What is is that NFS_ALTP env var doing? Instead of writing the compiled files (.o, .so, ..) via slow NFS it puts them on local (to pi3) disk. Still slow but way faster than NFS. It gets sorted out in the `package` step which detects the env var has been set. Yes, you do need the trailing slash on that export NFS_ALTP=  well see this again with OSX.

Like x86_64_linux, we compiled our own Ruby and the deps (via apt-get install) and installed gems and copied the gems  to the NFS server at /home/ccoupe/Projects/gems/rb23 

### OSX 
Not weird enough?  For me, I have a real mac mini - cheapest, underpowered that I cared to buy. Slow disk but a lot faster than NFS writing so it's going to use the NFS_ALTP trick and a few more huh, do I have to?
