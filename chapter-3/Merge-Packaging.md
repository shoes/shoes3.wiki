# Merge Packaging

This is the way to build and package an application that hides Shoes-ness as much as possible. It's called Merge because it copies your app and files into a copy of Shoes and arranges to your app to start instead of shoes.rb (the splash screen). Then we create an installer for that combination. 

The result is an application that **doesn**'t depend of Shoes being installed somewhere. The app is installed in  system locations like `Program Files (x86)` or /usr/local/bin

For Windows, the result **will install** in Windows 10. That's HUUGE! 

There is a downside to all this goodness. You will have to do some more work and more importantly you can't package across platforms with merge packaging. If you want to make and exe, the merge packaging has to be done on a Windows system running Shoes. If you want to make a Debian .deb, you need to do that on a Linux system running Shoes

## Command Line or GUI?

You can do both. There is a GUI to help you define your app and build a configuration file. That configuration file can be used by the GUI to create the installer. Or, if you like scripting your builds, you can pass the configuration file to a tiny Ruby command line program that you create. 

