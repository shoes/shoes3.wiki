One can build gtk3 (and gtk2 tags along) without XQuartz. For Shoes 3.3 this would be important if it works OK. As of Shoes 3.2.23 OSX/Shoes is not built this way. 

I started with [these instructions](http://balintreczey.hu/blog/beautiful-wireshark-on-os-x-using-homebrew-and-gtk3quartz/) Of course we already have a lot of those dependencies built already so I'll suggest a smaller.

`brew install --build-from-source gtk+3 gtk+ librsvg gnome-icon-theme --without-x --without-x11 --with-gtk+3`

Hopefully the existing freetype, fontconfig, pango & pangocairo and friends is usable. There were some updates to libraries that I know Shoes 3.2 links against but the above doesn't appear to harm building Shoes 3.2.23 OSX. 

`/usr/local/bin/gtk3-demo` appears to work - mostly. Quitting with the apple keystroke doesn't work on the demo - the gtk2 demo is `/usr/local/bin/gtk-demo`