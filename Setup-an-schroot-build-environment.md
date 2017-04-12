# Setting up a schoot

Warning: schroot and debootstrap are Debian Linux creatures. Ubuntu is a Debian. 

Using an schroot to create a build environment for Shoes Linux is much easier and runs faster than creating a bunch of OracleBox virtual machines and it allows for clever cross compile possibilities with qemu but we're going to stick the simple here. If you want to build Linux Shoes for distribution instead of depending on me (aka you are forking the project or replacing me), this is a the best way.

Can you do it in a VM installed on a Windows or OSX Virtual Machine? Yes! Just make sure your VM has plenty of disk assigned 50GB perhaps (more would be better). Just create a Ubuntu VM, install that and then you follow along. I'm not going to describe how to setup a VM or install ubuntu/debian on Window or OSX.  Plenty of web info for doing that. Just make sure its a 64 bit Linux VM  installed on 64 bit host.

Everything that follows is Linux.

## debootstrap

```sh
$ sudo apt-get install debootstrap
$ sudo apt-get install schroot
```

## Configure a schroot

Do your web searches (RTFM) before you blindly accept the following. I want a chroot with the latest Debian Wheezy (7.11?). At least, [read this.](https://help.ubuntu.com/community/DebootstrapChroot) 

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