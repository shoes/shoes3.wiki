Note that these instructions build to a temporary directory (may not remain when re-booting) so you may want to zip up the files when complete and move to another location.

## Ruby versions

A quick note: Shoes has to be built with Ruby 1.9!

## Clone Shoes


* [Install Git](http://help.github.com/mac-git-installation/) if not already installed
* Clone Shoes: `git clone git://github.com/shoes/shoes.git`
* `cd shoes`

### Build Dependencies

I got sick of building dependancies all the time, so I built a script to do it. To use:

* Grab all of the .tar.gz's from the first few lines of [this script](https://github.com/shoes/shoes/blob/develop/builddeps.sh). Put them all in `/usr/local/src`.
* unzip them all. Easiest way is <pre>cd /usr/local/src && for file in `ls *.tar.gz *.tgz`; do tar -xzf $file; done && cd -</pre>
* Then run the following in the shoes source directory: 
`./builddeps.sh`
* You now have all the dependancies built in /tmp/dep.

This script is not perfect, for example, if one of the compilations bails, it will just keep trying to make stuff. You may want to just try running the commands by hand the first time, to get a feel for how it all should work.

This process kinda sucks, and we're working on improvements. If you have any ideas, we'd love to hear them.

### Build Shoes

* Make sure you're `cd`d into the Shoes project folder.
* `source use-tmp-deps`
* `rake`
* Enjoy your new pair of Shoes!
