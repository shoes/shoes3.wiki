Building Shoes on Linux
=======================

## Ruby versions

A quick note: Shoes has to be built with Ruby 1.9.1.  Shoes no longer supports video so building with VIDEO will fail.

Linux users should install dependencies through the distro’s package manager.

## Building on Fedora

The following has been tested on Fedora 7, but should work on Fedora 6, CentOS v5 and RHEL5 as well:

    git clone git://github.com/shoes/shoes.git ${SHOES_DIR}
    cd ${SHOES_DIR} 
    sudo yum install -y giflib-devel cairo-devel libpixman-devel pango-devel libjpeg-devel gtk2-devel libcurl-devel ruby-devel portaudio-devel
    rake

## Building on Debian

    git clone git://github.com/shoes/shoes.git ${SHOES_DIR} 
    cd ${SHOES_DIR} 
    sudo apt-get install libcairo2-dev libpixman-1-dev libpango1.0-dev libungif4-dev libjpeg62-dev libgtk2.0-dev libsqlite3-dev libcurl4-openssl-dev portaudio19-dev ruby1.8-dev rake 
    rake

## Building on Ubuntu

    sudo apt-get install git-core libcairo2-dev libpixman-1-dev libpango1.0-dev libungif4-dev libjpeg62-dev libgtk2.0-dev vlc libvlc-dev portaudio19-dev libsqlite3-dev libcurl4-openssl-dev makeself curl

## note: ruby1.9-dev rake rubygems shouldn't be necessary now.  Perhaps use RVM with Ruby 1.9.2-p136??

    git clone git://github.com/shoes/shoes.git 
    cd shoes 
    rake

Older Ubuntus may get  apt-get errors with portaudio19-dev, which was previously known as libportaudio19-dev.

## Building on Arch Linux

There is a package available in [AUR](http://aur.archlinux.org/packages.php?ID=16598).
