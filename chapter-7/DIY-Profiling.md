## Roll your own Profiler ##

Another fun Shoes project or demonstration. In this example, we going to uses
this project [DiyProf](https://github.com/emilsoman/diy_prof) so you'll 
want to git clone it or download the zip.  It doesn't appear to be gem anymore
so lets use the source in the gitub project.
We are going to tweak it a bit for Shoes - The joy of Open Source!
It's a pure Ruby project so any machine with Shoes could do this. 

Then we need a copy of [this gist](https://gist.github.com/passenger94/61230af6e154973ea960d5f5cd29ac8c) 
from @passenger94 who did all the work.

We need something to profile. Perhaps something in the samples section of the
manual. Note: you can get a copy of the samples from Shoes Cobbler (Maintain Shoes --> Copy Samples)
Which sample to instrument? Expert-Video-Player.rb, that takes a while to
start up sometimes and chock full of Ruby fun. good-cardflip.rb? That's deliberately
slowed down so it doesn't draw too fast, but it might be fun to see that 
in the profile.  So lets make a directory/folder to play in, clone the repo
in there and copy the good-cardflip.rb. This is what I did - you'll do something
slightly different of course. We also need the deck of cards.

```
mkdir -p ~/Projects/flip
cd ~/Projects/flip
cp ../shoes3/samples/good-cardflip.rb flip.rb
cp ../shoes3/samples/paris.svg .
git clone https://github.com/emilsoman/diy_prof.git
```

Now we need to copy/paste that gist from a browser to and editor, remove
some boiler plate at the top and a bottom and save it. in that folder. I'm calling it prof.rb

Since prof.rb is a Shoe app that runs the app to profile. We just need to start Shoes running
prof.rb and then pick the Shoes script. Prof.rb or Tracer doesn't cd to the directory
so that's why we had to to copy paris.svg. 

![screenshot from 2016-04-02 20 21 19](https://cloud.githubusercontent.com/assets/222691/14230387/a9aac3be-f911-11e5-8c9d-2a6263804aae.png)

After you look at the code, one could easily imagine doing some more statistics or different
presentations or saving the data to a file and then running different stats or presentations
from the stored data. 
