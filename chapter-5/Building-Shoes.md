Building Shoes 3.2
==============

I'm going to apologize right up top. This is not as easy as you expect nor as easy as we would like.  Ruby 1.9.3 introduced some internal changes that profoundly changed things for building Shoes. That led to a very important concept in Shoes 3.2: _Tight_ Shoes and _Loose_ Shoes.

Tight Shoes is one you can bundle up and send to someone else. It lives in its own sandbox and includes a copy of Ruby (the Ruby it was built with). Your Ruby is probably not built to do that successfully. It's called _Tight_ because its a very controlled setup.

Loose Shoes doesn't have those restrictions it just uses whatever it can find for a Ruby and it links against that Ruby's libs. It doesn't have to carry around a copy of Ruby or bundle up dependencies and gems. That makes it small and quick to compile and you can install it (on your system) if you like it. It allows Shoes access to all the gems you've installed. What you **can't do** is distribute that Shoes. 

In Windows, the tight/loose distinction is a little more subtle because you have to have all the DLL's in any Shoes but the distinction still exists (gems primarily), even on Windows. 

I recommend you start by getting a Loose Shoes built and then if you want to get deeper into Tight Shoes, you'll have enough knowledge to solve the problems or ask good questions.  See the [[Developers Tools]] page. The following pages may not be current or under revision so use some developer discretion, aka common sense. Read every thing before typing. 

* [[Rake files]] applies to all platforms. 
* [[App.yaml secrets]] app.yaml info
* [[Building Shoes on Windows]]
* [[Building Shoes 3.2 on OSX 10.6 Snow Leopard]]
* [[Building Shoes on Linux]]

Enjoy!
