## Basics

You have to install the dependencies for your platform first but you should read this first so you'll know what to do when that's done.

### First Read

It's really simple. From the console, `$ rake` If you're lucky, Loose Shoes will be built and you are done. That's never happened before but it might work for _lucky_ you. If your compile died in gems or extensions phases, then you have to do a `rake clean` after fixing the problem and then another `rake`

Perhaps you've run `$ rake -T` and the task list looks a lot longer than `rake` and `rake clean` 'install' and 'package' make sense but what is that other linux and osx namespace stuff? Those are the complications for building (or cross compiling) Tight Shoes. "Not that pretty at all", to quote the late Warren Zevon. 

When you cross compile or build a Tight Shoes you have to set the target for your build, then you can just do the normal `rake` and `rake clean`. 

Now go read about setting up Ruby and all the Shoes dependencies. Then come back here to read the second section of this document.

### Your Second read

Lets talk **targets**. 

Loose Shoes is a target.  There are rake files in make/darwin/, make/linux/, make/mingw/ for building Loose Shoes.  There are targets for building (cross compiling) Tight Shoes.  There are a fair number of targets in that make/ directory. Some may be useless and never called upon. 

It's OK to hate and curse the rake files. I hate them too but we have to work with what we have. It's not that bad in the borg world. If you happen to have a properly setup (**warning words**) Ubuntu 64 bit system, you can build/cross compile **Tight** Shoes for Linux (x86_64, i686, armhf) and Windows from one bash script. The same script could also trigger a build on OSX. But that's my setup.  

Remember that warning about building Ruby with --enable-load-relative so Shoes+Ruby can be copied across the net and the differences between Tight Shoes and Loose Shoes? That's why we are here along with any Windows brethren because they have to build futz Loose Shoes like it was Tight Shoes. 

You have to find and edit the proper rake file (env.rb) to point to where your (target) Ruby is and where your (target) dependencies are. You might have to edit the target's task.rb too, depending on what you're trying to do. Most of the tasks in tasks.rb look alike. They aren't. The tasks.rb do have a pattern pr contract. env.rb tries to set constants that task.rb will use but there is another gotcha.

# Gotchas!!

Rake depend on a running Ruby. Obvious, right? And the Shoes rake files need Ruby and everything is defined in the running Ruby's rbconfig, of course. What they really want is the _Targets_ rbconfig.rb not the one running rake.  This is a pervasive problem in all the env.rb and task.rb and extconf.rb. Hacks depending on hacks. Quoting the comedian, Larry the Cable Guy, "Lord, I apologize"

 