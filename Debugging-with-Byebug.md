Shoes 3.2.23 has the capability for debugging Ruby (shoes scripts) Step in, step out, set breakpoints.  That kind of debugging. It's clunky and it not be what you think you want but you didn't have anything before so let's it call a partial win for the good guys. We use [byebug](https://github.com/deivid-rodriguez/byebug/blob/master/GUIDE.md) 

Currently, only the remote ability works which means you need Ruby installed and you need to have the byebug and rb-readline gems installed in that Ruby. Yes, it can/should be a different Ruby than Shoes is using. For Windows, that mean you need to install RubyInstaller and the proper devkit. For OSX 10.9+ you can probably use the Ruby that Apple ships. For linux, just install rvm use that to install a ruby that's near current. 2.1.x

Using that ruby and the command line. `gem install rb-readline --no-doc` and `gem install byebug --no-doc`

Perhaps you want to debug sample/simple-sphere.rb. You need to put a 'byebug' call in it. Which happens to be samples/expert-debug. 

Start Shoes. type Alt-; (or fan-; for OSX) and you'll get a window telling you what to do
![](http://shoes.mvmanila.com/public/images/remote-debug.png)

