It's a little hard to understand the need for this.  Shoes has a log window that you can write to with debug/info/error commands or Ruby exceptions display there. It's all nice and pretty. Except it's not really a console. 

Fixing issue #110 introduced a --console command line arg for packaged Windows apps that creates a new DOS terminal all hooked to stdin/stdout which is pretty damn cool -- see bin/main.skel and AllocConsole();

Issue #124 hopes to implement the command line version of byebug but byebug suspends Ruby threads and expects a real console aka terminal is available for stdin and stdout. In Shoes, there may not be anything hooked up to stdin/stdout, depending on how it was started. Start Shoes from the `Programming->Shoes federales` menu -- nothing is connected for stdin/stdout/stderr. Windows too unless you do the --console thing for a packaged script. Shoes on OSX is the same. On OSX, even if you start Shoes from a command line there is nothing connected to stdin/stdout/stderr inside Shoes - you're lucky if you get command line args on OSX (you probably don't)

Only the Byebug server in Shoes is a separate processes and it's limited. Just like gdb remote is limited. Think about gdb. When you run it, it loads the program to be debebugged **inside gdb**. You set breakpoints and run. Byebug command line with a normal ruby script is identical. Shoes is not a normal ruby script. It's 'C' program with Ruby inside. Invoking byebug inside Shoes shuts down the Ruby threads (just like gdb stops threads). 

But I want a console. A pop up screen you can type into (that would go to stdin) and a scrolling terminal  display (stdout/stderr) just like that new  windows only --console arg and not written in Ruby because byebug will shut it down.  We need a console window inside Shoes just like Windows AllocConsole() hooked up to stdin/stdout/stderr for anything Shoes, Ruby,  gems or loose bits of C printf() inside desire. But inside Shoes.

The windows code exists and works. It's not general purpose yet. Linux and OSX - We need a terminal emulator written in Gtk-C and another on written in Cocoa/Obj-C. Once the console window is up and hooked into stdio, Shoes and Ruby don't even know it exists. 

[tesi](https://github.com/alanszlosek/tesi/blob/master/examples/gtk-terminal.c) is a very old project but it still compiles on Linux with a change or two and still almost works and it's damn small - we're not reinvented gnome-terminal. It doesn't scroll properly, the window is too large, the font is wrong, it tries too hard to emulate vt102 scroll regions and so on. Even worse it forks(/bin/bash) which is exactly want Shoes does **not** want to do - create a new process. On the plus side, it uses a pty to manage the terminal side which should make the Linux and OSX code we need in Shoes a lot easier and it's bare bones. No menus or tabbed interfaces or font selectors or .ini files and we don't have to care about incorrect escape handling just to get a dumb terminal on the screen for Shoes and hooked into stdin/stdout for things like byebug

1. We need a 'C' level global variable or two in Shoes (app.c or? ) so we know if a console has been opened already (by --console on the command line (OSX and Linux should allow this for packaged apps too #110)

2. We need a Shoes command to open the console (checks the global) app.show_console() or something because Shoes will invoke byebug - so it has to setup stdin/out first. Also true if we wanted irb to use this facility.

3. We need platform specific console implementations for the code in #1 and #2. shoes_native_open_console()? 

Of course someone will want cut/copy/paste and some one will want white letters or green on black background or styled with a css. Won't happen anytime soon if they don't do the work.



The specs 

1. Everything has to be in Shoes - no extra processes 