# Merge Packaging

This is the way to build and package an application that hides Shoes-ness as much as possible. It's called Merge because it copies your app and files into a copy of Shoes and arranges to your app to start instead of shoes.rb (the splash screen). Then we create an installer for that combination. 

The result is an application that **doesn't** depend of Shoes being installed somewhere. The app is installed in  system locations like `Program Files (x86)` or /usr/local/bin

For Windows, the result **will install** in Windows 10. That's HUUGE! 

There is a downside to all this goodness. You will have to do some more work and more importantly you can't package across platforms with merge packaging. If you want to make and exe, the merge packaging has to be done on a Windows system running Shoes. If you want to make a Debian .deb, you need to do that on a Linux system running Shoes

## Command Line or GUI?

You can do both. There is a GUI wizard to help you define your app and build a configuration file. That configuration file can be used by the GUI to create the installer. Or, if you like scripting your builds, you can pass the configuration file to a tiny Ruby command line program that you create. 

You can find Merge Packaging as a menu option in Cobbler. That launches the GUI. It is recommended you use the GUI to build the configuration file. 

## Windows GUI

Did I mention this result will install on Window 10? 

This scheme requires two additional programs be installed. ResourceHacker and NSIS Unicode. The Cobbler screen will help you download and install them but you do have to tell Cobbler where you installed them and you should save that so you don't have to do it over and over. 

![merge-windows](https://user-images.githubusercontent.com/222691/39908931-a8c74af4-54ad-11e8-9405-82b74bf69658.png)


NSIS creates the installer and if you don't customize it the installer is going to look a lot like Shoes and not like your application. Sadly NSIS has funny rules about Image formats. They have two old-time .bmp images (bmp-1) and you really want the sizes to match what is expected (or very, very close). You should have a couple of icons. One for the application that you store in your app folder and that you tell Shoes code to use `app.set_window_icon_path`. You also need an Icon for the installer created exe. They can be different files and probably should be. In the screen shots below the app is just one file 'isp.rb' in the dropouts folder.

![win-wizard1](https://user-images.githubusercontent.com/222691/39909019-093ab114-54ae-11e8-8e11-81ece3158fd9.PNG)

![win-wizard2](https://user-images.githubusercontent.com/222691/39909071-4525b44e-54ae-11e8-93d4-292da7ca0d01.PNG)

![win-wizard3](https://user-images.githubusercontent.com/222691/39909140-ac0ab858-54ae-11e8-807c-1c8c0b96bc14.PNG)

I chose to save the configuration is an `isp.yaml` file. 

## Windows command line

You need to create a short ruby script and we want the yaml file we created from the Wizard. Cd to where you saved the yaml file and create another cmd-merge.rb file. Then we use command line Shoes to the merge with
`cshoes.exe --ruby cmd-merge isp.yaml

Here is cmd-merge.rb.
```ruby
# run this with cshoes.exe --ruby cmd-merge.rb file.yaml
require 'yaml'
require 'package/merge-exe'
opts = YAML.load_file(ARGV[0])
appdata = ENV['LOCALAPPDATA']
appdata  = ENV['APPDATA'] if ! appdata
exes = YAML.load_file("#{appdata}\\Shoes\\package\\util.yaml")
opts['NSIS'] = exes['nsp']
opts['RESH'] = exes['rhp']
# packdir needs to be forward '/'
opts['packdir'] = "#{appdata.gsub'\\','/'}/Shoes/package/temp"
PackShoes::merge_exe(opts) {|msg| $stderr.puts msg }
```
