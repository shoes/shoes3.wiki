Note that these instructions build to a temporary directory (may not remain when re-booting) so you may want to zip up the files when complete and move to another location.

## Ruby versions

A quick note: Shoes has to be built with Ruby 1.9!

## Clone Shoes


* [Install Git](http://help.github.com/mac-git-installation/) if not already installed
* Clone Shoes: `git clone git://github.com/shoes/shoes.git`
* `cd shoes`

### Build Dependencies

I got sick of building dependancies all the time, so I built a script to do it. To use:

* Grab all of the .tar.gz's from the first few lines of [this script](https://github.com/shoes/shoes/blob/develop/builddeps.sh).
  * [http://pkg-config.freedesktop.org/releases/pkg-config-0.20.tar.gz](http://pkg-config.freedesktop.org/releases/pkg-config-0.20.tar.gz)
  * [http://sourceforge.net/projects/libpng/files/libpng14/older-releases/1.4.1/libpng-1.4.1.tar.gz/download](http://sourceforge.net/projects/libpng/files/libpng14/older-releases/1.4.1/libpng-1.4.1.tar.gz/download)
  * [http://sourceforge.net/projects/giflib/files/giflib%204.x/giflib-4.1.6/giflib-4.1.6.tar.gz/download](http://sourceforge.net/projects/giflib/files/giflib%204.x/giflib-4.1.6/giflib-4.1.6.tar.gz/download)
  * [http://ftp.gnu.org/gnu/gettext/gettext-0.17.tar.gz](http://ftp.gnu.org/gnu/gettext/gettext-0.17.tar.gz)
  * [http://ftp.gnu.org/gnu/libiconv/libiconv-1.13.tar.gz](http://ftp.gnu.org/gnu/libiconv/libiconv-1.13.tar.gz)
  * [http://cgit.freedesktop.org/pixman/snapshot/pixman-0.18.0.tar.gz](http://cgit.freedesktop.org/pixman/snapshot/pixman-0.18.0.tar.gz)
  * [http://ftp.gnome.org/pub/GNOME/sources/pango/1.28/pango-1.28.0.tar.gz](http://ftp.gnome.org/pub/GNOME/sources/pango/1.28/pango-1.28.0.tar.gz)
  * [http://portaudio.com/archives/pa_stable_v19_20071207.tar.gz](http://portaudio.com/archives/pa_stable_v19_20071207.tar.gz)
  * [http://cairographics.org/releases/cairo-1.8.10.tar.gz](http://cairographics.org/releases/cairo-1.8.10.tar.gz)
  * [http://ijg.org/files/jpegsrc.v8a.tar.gz](http://ijg.org/files/jpegsrc.v8a.tar.gz)
  * [http://ftp.gnome.org/pub/gnome/sources/glib/2.24/glib-2.24.0.tar.gz](http://ftp.gnome.org/pub/gnome/sources/glib/2.24/glib-2.24.0.tar.gz)
  * [ftp://ftp.ruby-lang.org//pub/ruby/1.9/ruby-1.9.1-p378.tar.gz](ftp://ftp.ruby-lang.org//pub/ruby/1.9/ruby-1.9.1-p378.tar.gz)
  * [http://production.cf.rubygems.org/rubygems/rubygems-1.3.6.tgz](http://production.cf.rubygems.org/rubygems/rubygems-1.3.6.tgz)


*  Put them all in `/usr/local/src`.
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
