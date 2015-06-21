It's a little hard to understand the need for this without an explation.  Shoes has a log window that you can write to with debug/info/error commands and Ruby exceptions display there. It's all nice and pretty. Except it's not really a console. 

Issue #17 rightfully complains that it's hard to find C `printf` or ruby `puts` on OSX. 

Fixing issue #110 introduced a --console command line arg for packaged Windows apps that creates a new DOS terminal all hooked to stdin/stdout which is pretty damn cool -- see bin/main.skel and AllocConsole();

Issue #124 hopes to implement the command line version of byebug but byebug suspends Ruby threads and of course the main Ruby thread is also the GTK thread on windows. 

In Shoes, there may not be anything hooked up to stdin/stdout, depending on how it was started. Start Shoes from the `Programming->Shoes federales` menu -- nothing is connected for stdin/stdout/stderr. Windows too unless you do the --console thing for a packaged script. Shoes on OSX is the same. On OSX, even if you start Shoes from a command line there may be nothing connected to stdin/stdout/stderr. 

But we want a console for the loose puts and printfs that I and others leave in our code. A pop up screen you can type into (that would go to stdin) and a scrolling terminal  display (stdout/stderr) just like the new  Windows one does.

The Windows code exists and works OK. Linux and OSX - We need a terminal emulator written in Gtk-C and another one written in Cocoa/Obj-C. Once the console window is up and hooked into stdio, Shoes and Ruby won't even know it exists. 

[tesi](https://github.com/alanszlosek/tesi/blob/master/examples/gtk-terminal.c) is a very old project but it still compiles on Linux with a change or two and still almost works and it's damn small - we're not reinventing gnome-terminal. It doesn't scroll properly, the window is too large, the font is wrong, it tries too hard to emulate vt102 scroll regions and so on. Even worse it forks(/bin/bash) which is exactly want Shoes does **not** want to do - create a new process. On the plus side, it uses a pty to manage the terminal side which should make the Linux and OSX code we need in Shoes a lot easier and it's bare bones. No menus or tabbed interfaces or font selectors or .ini files and we don't have to care about incorrect escape handling just to get a dumb terminal on the screen for Shoes and hooked into stdin/stdout for things like irb or some other console oriented program. 

**[2016-06-20]**
Shoes 3.2.24 will probably have this feature. For now, it's only available if you build from source on the console branch. The Linux code works OK enough. It could be prettier. That code won't work for Windows but Windows code is (mostly) OK. You can get the console by adding `--console` arg to the command line on either Linux or Windows or by asking for it in a script. Here's a small script, foo.rb, to show how it works.
```ruby
Shoes.app do
  Shoes::show_console
  para "#{Time.now}\n"    
  para "#{Time.local(2015, 06, 19)}\n"
  $stderr.puts "do you see this?"
end
```
The `Shoes::show_console` method not only brings up a new Window but also redirects stdin/stdout/stderr to it.
Keypress in that window can be read by by the Shoes script by reading STDIN. 
![linux console](https://cloud.githubusercontent.com/assets/222691/8270124/b9afe3a0-178c-11e5-80db-616b998510f9.png)

Or you can start things with `dist/shoes --console somethingelse.rb` or `cshoes.exe --console somethingelse.rb` that doesn't have the . It's too soon to say if this will replace Shoes Log and the Alt-/.  As I said, it's not pretty but notice that it handles tab's in the print stream (and backspaces) although both io-console and readline don't seem to handle line editing with the backspace key. Yet.
