# Setting up a schoot

Warning: schroot and debootstrap are Debian Linux creatures. Ubuntu is a Debian. 

Using an schroot to create a build environment for Shoes Linux is much easier and runs faster than creating a bunch of OracleBox virtual machines and it allows for clever cross compile possibilities with qemu but we're going to stick the simple here. If you want to build Linux Shoes for distribution instead of depending on me (aka you are forking the project or replacing me), this is a the best way.

Can you do it in a VM installed on a Windows or OSX Virtual Machine? Yes! Just make sure your VM has plenty of disk assigned 50GB perhaps (more would be better). Just create a Ubuntu VM, install that and then you follow along. I'm not going to describe how to setup a VM or install ubuntu/debian on Window or OSX.  Plenty of web info for doing that. Just make sure its a 64 bit Linux VM  installed on 64 bit host.

Everything that follows is done in Linux and you stop when you see errors and you fix them.

## get debootstrap

```sh
$ sudo apt-get install debootstrap
$ sudo apt-get install schroot
```

## Configure a schroot

Do your web searches (RTFM) before you blindly accept the following. I want a chroot with the latest Debian Wheezy (7.11?). At least, [read this.](https://help.ubuntu.com/community/DebootstrapChroot) That page refers to very old Linux distribution names, so we will have to replace them.

I prefer to use the /etc/schroot/chroot.d method for creating my schroot. My names and locations will have to be changed to what you want. You'll need to `sudo -s` to create anything in /etc or type sudo in front of every command. My chroot will be known as `wzyX86` to the schroot command and the files will live in `/srv/chroot/deb7-11.x86_64`

```sh
ccoupe@bronco:/etc/schroot/chroot.d$ more wzyX86.conf 
[wzyX86]
description=Debian 7.11 Wheezy for x86_64
directory=/srv/chroot/deb7-11.x86_64
#personality=linux32
root-users=ccoupe
type=directory
users=ccoupe
```

Now we need to create the directory 
```
sudo mkdir -p /srv/chroot/deb7-11.x86_64
```
## Install Wheezy

```sh
ccoupe@bronco:~$ sudo debootstrap --variant=buildd --arch=amd64 wheezy /srv/chroot/deb7-11.x86_64/ http://ftp.debian.org/debian/
W: Cannot check Release signature; keyring file not available /usr/share/keyrings/debian-archive-keyring.gpg
I: Retrieving Release 
....
....
I: Configuring build-essential...
I: Base system installed successfully.
ccoupe@bronco:~$ 
```
get back to a normal terminal (not sudo)

## Update Packages
Lets login to the new chroot. `$ schroot -c wzyX86` and then `su`. We need to edit the /etc/apt/source.list file. It only has one line inside and we need more repos. Make it look like this: (for wheezy - Debian 7.x obviously)
```text
deb http://ftp.us.debian.org/debian/ wheezy main
deb-src http://ftp.us.debian.org/debian/ wheezy main

deb http://security.debian.org/ wheezy/updates main
deb-src http://security.debian.org/ wheezy/updates main

# wheezy-updates, previously known as 'volatile'
deb http://ftp.us.debian.org/debian/ wheezy-updates main
deb-src http://ftp.us.debian.org/debian/ wheezy-updates main
deb http://http.debian.net/debian wheezy-backports main
```
Now do `apt-get updates` and then `apt-get dist-upgrade`

## Install the missing packages Shoes needs
Login and become root.
```sh
ccoupe@bronco:~$ schroot -c wzyX86
(wzyX86)ccoupe@bronco:~$ su 
Password: 
(wzyX86)root@bronco:/home/ccoupe# apt-get install build-essential
(wzyX86)root@bronco:/home/ccoupe# apt-get install libgtk-3-dev
```
