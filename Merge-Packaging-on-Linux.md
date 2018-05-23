# Merge Packaging for Linux

This is the way to build and package an application that hides Shoes-ness as much as possible. It's called Merge because it copies your app and files into a copy of Shoes and arranges to your app to start instead of shoes.rb (the splash screen). Then we create an installer for that combination. 

The result is an application that **doesn't** depend of Shoes being installed somewhere. The app is installed in  system locations like  /usr/local/bin

There is a downside to all this goodness. You will have to do some more work and more importantly you can't package across platforms with merge packaging. If you want to make a Debian .deb, you need to do that on a Linux system running Shoes. 

## Command Line or GUI?

You will do both. There is a GUI wizard to help you define your app and build a configuration file. That configuration file can be used by the GUI to create another script that you have to run. Linux packaging uses the the [fpm program](https://github.com/jordansissel/fpm). It's going to get a bit confusing so some ascii art might help
`

Cobbler-Gui -----> {name}.yaml ------> merge-lin.rb --------> fpm.sh   ---------> {name}-app.deb

build-lin.rb                            /             \------>{name}-app/ -----/

                 cmd-merge.rb ---------/                    /

my_app/ ---------------------------------------------------/

files

`
There's another complication - Shoes won't call the fpm.sh for you. It turns out that fpm is actually a Ruby gem so you need to install it in an available Ruby `gem install fpm` That IS NOT the Ruby inside Shoes, probably your system installed ruby (or rvm/rbenv if using them. cmd-merge.rb you'll have to write for youself but we have a template down below.

build-lin.rb and merge-lin.rb are scripts _inside_ Shoes.

You can find Merge Packaging as a menu option in Cobbler. That launches the GUI. It is recommended you use the GUI to build the configuration file (yaml) at least once. While you can modify the fpm.sh file you probably shouldn't do it lightly.

## Linux GUI

![lin-cobbler](https://user-images.githubusercontent.com/222691/40400982-c10b8b18-5e01-11e8-8ff2-a1ada56c974f.png)

![lin-page1](https://user-images.githubusercontent.com/222691/40401142-5fe3fdba-5e02-11e8-9c1f-bdb3f2fe4132.png)

![lin-page2](https://user-images.githubusercontent.com/222691/40401333-1c375f2a-5e03-11e8-8e83-9d7e6b4e4094.png)

![lin-page3](https://user-images.githubusercontent.com/222691/40401401-73bd22f2-5e03-11e8-9e74-818b53ff61d6.png)

It is a very good idea to save the yaml file and reload it at the beginning to the GUI. Saves much typing.

### Command line

Lets get the .deb built.  The gui 'deploy' copied things to ~/.shoes/package so cd there. Mine has a fpm.sh and a Ytm-app/ directory. That -app directory has your code mixed in with a slightly modified Shoes and your desired gems.

`./fpm.sh` that's it. Now you have a .deb, Ytm-app.deb in this example. 

You probably like to automate the build and not have to go through the GUI is nothing has changed there. Lets create the script to do it. Call it cmd-merge.rb if you like.
```ruby
require 'yaml'
opts = YAML.load_file(ARGV[0])
if Module.constants.include? :Shoes
  require 'package/merge-lin'
else
  DIR = "/home/ccoupe/.shoes/walkabout"
  require "#{DIR}/lib/package/merge-lin"
end
home = ENV['HOME']
GEMS_DIR = File.join(home, '.shoes','+gem')
PackShoes::merge_linux(opts) {|msg| $stdout.puts msg }  
```
Yes. it could be improved slightly. You can run this with your installed Shoes with a `~/.shoes/walkabout/shoes --ruby <path-to-cmd-merge.rb> <path-to-yaml>` [note: if you use a different Ruby but same ruby version 2.x as Shoes then, set DIR to where Shoes is]  
