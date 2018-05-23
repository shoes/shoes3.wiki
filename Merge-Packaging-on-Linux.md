# Merge Packaging for Linux

This is the way to build and package an application that hides Shoes-ness as much as possible. It's called Merge because it copies your app and files into a copy of Shoes and arranges to your app to start instead of shoes.rb (the splash screen). Then we create an installer for that combination. 

The result is an application that **doesn't** depend of Shoes being installed somewhere. The app is installed in  system locations like  /usr/local/bin

There is a downside to all this goodness. You will have to do some more work and more importantly you can't package across platforms with merge packaging. If you want to make a Debian .deb, you need to do that on a Linux system running Shoes. 

## Command Line or GUI?

You will do both. There is a GUI wizard to help you define your app and build a configuration file. That configuration file can be used by the GUI to create another script that you have to run. Linux packaging uses the the [fpm program](https://github.com/jordansissel/fpm). It's going to get a bit confusing so some ascii art to help
`
Cobbler-Gui -----> {name}.yaml ------> merge-lin.rb --------> fp.sh   ---------> {name}-app.deb
                                        /             \------>{name}-app/ -----/
                 cmd-merge.rb ---------/
`
You can find Merge Packaging as a menu option in Cobbler. That launches the GUI. It is recommended you use the GUI to build the configuration file (yaml) at least once. 
