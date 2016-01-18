This feature may appear in Shoes 3.3.x, depending on demand. What' s shown and described does work but it needs a lot of testing and some real applications that could test it and propose improvements.

This feature is also called _Secondary Packaging_ and is intended for Shoes script writers to manage how their Shoes script in installed in the end user's system.  Without this feature, a packaged script is installed it will check if Shoes is already installed. If not, it will either download Shoes and install that (dnlif - Download If Needed) or install a copy of Shoes that was in the included with the script (Include Shoes, aka repack). Then Shoes is used to
run the script/shy. That works but it is lacking in some flexibility. 

For instance. If you have a shy that contains your scripts and data files and writes to those data file are lost when the script exits or crashes because the shy is not permanent storage. So you have to write code that determines that it is being installed and move things around before it can get running. That's something of pain to figure out in Shoes. What if you could write a install script that only runs once, when the shy is installed and it could move files around, create icons associations, set up menus and other things just like a real app installer would do. Stuff you don't want to deal with.  So this feature does that. It provides a default secondary install script with some platform specific ways to those things. Of course you could modify the default secondary install script or write your own. 

It's almost simple.  Except for the details. 

