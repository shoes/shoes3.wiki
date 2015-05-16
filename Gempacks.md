Gempacks is a new "confusing feature" with Shoes 3.2.23 and only for those who are willing to install their platform development tools if needed - Rubyinstaller and devkit on windows, or rvm, Xcode, command line tools for OSX. Or the linux equivalents. Not that hard to do. You can't create gempacks if you can't compile the gem **somewhere** and copy it to Shoes.

Shoes has built in gems They appear to be part of the included Ruby. Shoes also can install gems in HOME/+gems - see Cobbler-> Manage Gems. Shoes scripts or apps can also request a gem be installed with Shoes.setup {}. If that gem needs to be compiled with C or C++ then you need the development tools.  You can find gems that have precompiled binaries (usually for Windows). That leaves OSX and Linux out in the pre-compiled cold.  Yes, there are library version issues on Linux and OSX but that doesn't mean Shoes shouldn't allow app developers to try - it might work after all, you know?.

## Use case
Imagine you have a Raspberry Pi and some special hardware attached to it (perhaps the 'hell in a hand basket' temperature monitor at your kickstarter page) that needs the i2c gem and an Arudino gem to communicate the level of doom ahead.  No big deal. Just install the development tools and libraries and compile the gems. Most of the tools are on the pi already or just an apt-get install away.  Well... Try staying awake watching Nokogiri built on a pi (even on a pi2). Imagine the love you'll receive from the users of your "Pi Doom Monitor" app when they too fall asleep waiting for your doom monitor to finish installing. This might be a bad example since the Doomsday folk love adversity - it makes them stronger, but you get the drift.

You could build your own Shoes from source with the i2c gem built in (like sqlite3 is) and package your script up in a 11MB download from _your_ website. Not that hard to do unless you make mistakes or want special things. But you're kind of on you're lonesome if something goes wrong in Shoes. We might fix the problem but your copy of Shoes doesn't track the home base. Nor does your user's copy of Shoes have that fix.

Would it not be better to just package up your Doom Monitor script using the existing Shoes 3.2 infrastructure and include the gems you need with your script/app (pre-compiled gems if needed). 

Perhaps your app only needs the USB serial port gem on Windows and you don't care about OSX or Linux but you don't want to force users to spend a long afternoon with dos command line tools and devkit installs. Or maybe you want to write an app to use usb serial on Linux to re-program some remote control device that is locked into Windows and OSX apps. Don't ask. 

## Gempacks 

A gempack is a gzipped tar ball of gems to put in _users_ HOME/+gems. Cobbler (Maintain->Shoes) can do it in Shoes 3.2.23. It's just barely gems since they are stripped of anything but the most essential files. No doc, no tests, no fluff. Pre-compiled if needed. At the moment [May 2015], you can't include gempacks with your app, they have to be a separate download from "somewhere (aka your website)" that your user must install. You might suspect I'll be working on that restriction in the future.

If you can build it (or copy it correctly from a good gem for the platform - not that hard if you know what is going on)

### Gemspec

We copy this file. It has the License terms and author credits. It also tells us about which directories are really important and provides names and versions numbers.

### lib and ext

Most gems put their code, both ruby and compiled binaries in lib. Unless it's only an .so in ext/ Grrr.  Rather than send scornful emails to those authors, we just deal with it.

### gem.build_complete

This file is created in when the .so binary was built (somewhere, that we copied from). In a gempack load, we copy it to the correct place.  Without it your end user would need to build the gem from source, which we probably stripped out because we didn't want to impose that on users.

## Problems?

Too many to count. There are so many ways you, your users or I can screw this up. But, for some folks, it's a damn good idea even it's clumsy and imperfect.