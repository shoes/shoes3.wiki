## Basics

You have to install the dependencies for your platform first but you should read this first so you'll know what to do when that's done.

### First Read

It's really simple. From the console, `$ rake` If you're lucky, Loose Shoes will be built and you are done. That's never happened before but it might work for _lucky_ you. If your compile died in gems or extensions phases, then you have to do a `rake clean` after fixing the problem and then another `rake`

Perhaps you've run `$ rake -T` and the task list looks a lot longer than `rake` and `rake clean` 'install' and 'package' make sense but what is that other linux and osx namespace stuff? Those are the complications for building (or cross compiling) Tight Shoes. "Not that pretty at all", to quote the late Warren Zevon. 

When you cross compile or build a Tight Shoes you have to set the target for your build, then you can just do the normal `rake` and `rake clean`. 

Now go read about setting up Ruby and all the Shoes dependencies. Then come back here to read the second section of this document.

### Your Second read

It's OK to hate and curse the rake files. I hate them too but we have to work with what we have. It's not bad in the borg world. If you happen to have a properly setup (**warning words**) Ubuntu 64 bit system, you can build/cross compile **Tight** Shoes for Linux (x86_64, i686, armhf) and Windows from one bash script. The same script also triggers a build on OSX. But that's my system. 

Remember that warning about building Ruby with --enable-load-relative so Shoes+Ruby can be copied across the net and the differences between Tight Shoes and Loose Shoes? That's why we are here along with any Windows brethren because they have to build Tight Shoes. 

You have to find and edit the proper rake file (env.rb) to point to where (target) Ruby is and where your (target) dependencies are. You might have to edit the targets task.rb too, depending on what you're trying to do.

 