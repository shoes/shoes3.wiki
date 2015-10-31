Shoes 3.2.24 introduced a way to make working from the OSX command like much easier, similar in concept to what Shoes 3.2 did for windows. OSX now has a cshoes - it's just a bash script that knows how to start Shoes in a command line friendly way. All the -switches work (although --ruby has some oddness). It's a ugly little script but its pretty useful.

For OSX reasons, the absolute path to Shoes.app has to be hard coded into the script but we can hide that. Mostly. There are two ways to get the cshoes script depending on whether you build from source or you just download a Shoes/OSX binary and install that. 

If you build Shoes from source, the cshoes script is created in the top dir (where you issued the rake) every time you build Shoes and the script points to where ever your newly built Shoes lives. That **is not** `/Applications` or `~/Applications` You create/modify the mavericks-custom.yaml if needed. You issue a 'rake' and then you can do something like `./cshoes -g list -l` or `./cshoes samples/simple-info.rb` The rake file just does a rewrite of the cshoes.tmpl script in platforms/mac/ 

If you go the binary route, Shoes 3.2 doesn't really have an installer for OSX. You'll have to generate the script yourself - that's easy because there is Cobbler (Maintain Shoes) button.

![cobbler-cshoes](https://cloud.githubusercontent.com/assets/222691/9128634/22d14cae-3c89-11e5-808d-7255acc19164.png)

That example uses the Shoes I downloaded and expanded in my Downloads folder. Normal people would probably drag Shoes to `/Applications` and not run Shoes from ~/Downloads. Assume you dragged Shoes to /Applications. Then a clever person would drag the created cshoes script to /usr/local/bin but you already figured that out.

**What could go wrong?**
Since you can create as many cshoes as you like and place them all over you directories and they are hard-coded to where you installed Shoes, if you decide to move Shoes later, then all those old cshoes scripts will not work. Of course, if you put cshoes in /usr/local/bin and it pointed to /Applications/Shoes.app then you'd only have one copy that worked in all your projects. As a command line commando you knew that.


