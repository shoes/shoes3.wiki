Building Shoes on Windows
=========================

## Primary Texts

* [Building Shoes for Windows: Building Shoes with MinGW](http://github.com/ashbb/shoes_hack_note/blob/master/md/hack019.md) by ashbb.
* [A guide for building Shoes with MinGW](http://www.holymonkey.com/building-shoes-in-windows) by holymonkey.

## Prerequisites

* Download and install Ruby 1.9.1 from [RubyInstaller.org](http://http://rubyinstaller.org/downloads/)
* Download and install Git from [MSysGit](http://code.google.com/p/msysgit/downloads/list)  (Be sure to select "Run Git from Windows Command Prompt" option otherwise Rake will fail to work.)

## Creating Build Environment / Building Dependencies for Shoes

* Use the "Start Command Prompt with Ruby" for the version of Ruby you've installed
* Ensure the directory you are working in does not have spaces in the path name.
* `git clone git://github.com/ashbb/rubyinstaller.git`
* Make a `downloads` directory within `rubyinstaller` and download[1] all [these files](http://www.rin-shun.com/shoes/MinGW/downloads/) into the `downloads` folder. 
* From the `rubyinstaller` directory, `rake`. (See Known Issues[2]).
* Place files from the [Cairo deps](http://www.rin-shun.com/shoes/MinGW/deps/) into `rubyinstaller\sandbox\deps_cairo_1.8.10`

## Building Shoes

* From the `sandbox` directory, `git clone git://github.com/ashbb/shoes.git`
* From the `rubyinstaller` directory, `rake interpreter:shoes:compile`
* That's it! The `rubyinstaller\sandbox\shoes\dist\shoes.exe` is there. :-D

## Footnotes

fn1. Use this script in IRB to make downloading easier:

    require 'mechanize'
    url = "http://www.rin-shun.com/shoes/MinGW/downloads/"
    a = WWW::Mechanize.new
    page = a.get(url)
    page.links.each do |link|
        a.get(link.href).save
    end

Rake may fail to extract some of the downloads. If this happens it is because the file format is incorrect. For example: you may have downloaded the file "example.tar.gz" which is actually just a "Tar" file. You can use [7zip](http://www.7-zip.org/) to check whether this is the case and also to fix the problem. Rename the problem file to "*.tar" and use 7zip to compress them to Gzip files. 

fn2. If you get "no such file to load -- ftools" then this is because you need to update the rubyzip gem. This will be because you've previously installed Ruby using an older version of RubyInstaller.

