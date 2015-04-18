Shoes 3.2.23 has a new scheme for pre-compiled gems for inclusion with Shoes. The gem source code (perhaps a github clone?) does not have to live in the Shoes source tree (req/ et all) is still there for now - expect that to change. However, binary gems do have to be built for or with the Ruby that is included in Shoes. Shoes also needs to know certain things that gem developers don't worry about or have used some strategies that make Shoes rakefiles seem simple. Some gems are bloated with things that Shoes can never use. Wait, there's more - I hate having to compile gems every time Shoes is built (* 5 platforms). Same complaint for the ext's - they never change and their relationship to Shoes building is pretty slim.

Currently [April 17, 2015], it's still simplistic and only implemented for Windows and Raspberry pi builds, **so far**.  Basically you get some new rake tasks to build the gems any time you like and their binary bits get put in a built/{arch} directory. When you do a simple `rake` (or `rake build`) it copies from the built/{arch} instead of recompiling every damn time. 

Along with that, you can (**should**) specify the exts and gems to be included in Shoes and where they live. There are defaults - using the req/ directory and including ftsearch, chipmunk, hpricot and sqlite3. If you want to distribute a different Shoes then you should create a {arch}-custom.yaml. Here's the one for the xwin7 target. 
```ruby
Deps: /home/ccoupe/Projects/shoesdeps/mingw
Ruby: /home/ccoupe/Projects/shoesdeps/mingw/usr/local
Gemloc: /home/ccoupe/Projects/gems/shoes
Extloc: /home/ccoupe/Projects/gems/shoes
Exts:
  - ftsearch
  - chipmunk
Gems:
  - hpricot
  - sqlite3
MS-Theme: true 
Debug: false
```
I suggest you keep both the extensions and gems in the same place.  The new code takes pains to treat them correctly. See make/*/gems.rb and the changes in make/*/task.rb

* `rake shoesgems` builds the extensions and gems to include with Shoes. Just the things in the Exts and Gems array. Note that after compiling and copying to the built directory, it cleans up. No clean step should be required when switching Shoes targets. 
* `rake gemsclean` removes all the binary based stuff in all the ext's & gems in the directory. Brute force.
* `rake gems` - This barely behaved brute just compiles everything in the gem directory except the extensions. This task will change as we attempt to build nokogiri and picky and all their dependencies. 
