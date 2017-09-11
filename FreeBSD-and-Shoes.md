We can support Shoes on FreeBSD 11.1 (very new). **But There a trade offs.** and **Bewares**. 

Shoes 3.3.4 users can package and app to run on FreeBSD and it will work if the end user has some dependencies already installed. There is no rational reason to expect your end users will have done that. They can do a `pkg info gtk3` and there is gtk3 port available then they can do `pkg install gtk3`  Not Shoes thing to do just to try out an app but it's the only way.  It's also the case that freebsd users are sophisticated enough to figure out what is missing.

Shoes does not have port package for bsd for the same reason it does not have a .deb or .rpm installer for Linux. 

**Now**, if you want build Shoes from source on your FreeBSD box (or VM) - which you probably want to do then there is another rule or two or three. First rule - you'll want two rubies - Your system ruby and the one you package up with Shoes. So install a system ruby. `sudo pkg install ruby`



