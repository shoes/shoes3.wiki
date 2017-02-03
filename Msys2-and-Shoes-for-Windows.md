As of 2017-02-02, this is likely to be preferred way to build Shoes, ruby and anything they need from source on Windows. It's not for everyone. That said, this is a WIP - Work In Progress.  Top level guidelines [are here](https://wiki.geany.org/howtos/win32/msys2)

For Linux and osx+brew folks and similar command line jockeys , msys2 is the best thing you could imagine for Windows. It's got bash like shell and terminal. It's got a package manager named **pacman ** and and downloadable packages for many, many things that Shoes needs. Sweet! However it is Windows so you have to expect some _Huh?_

[Start here](https://msys2.github.io/)  If I read the docs correctly, you have two different shells you can launch from the Windows menus. In Linux terminology, one is sudo like and you have to use it to install things (via pacman) and there is 'normal' shell is for user like things. Like building Shoes. It appears that these two different shells do not share a common terminal set up. You might want to set the terminal setup so the `su` one uses a different color setup. 

Lets gcc and friends installed
`pacman -S mingw-w64-i686-binutils mingw-w64-i686-gcc mingw-w64-i686-gdb`