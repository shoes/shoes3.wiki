Open up the Shoes manual and read the Hello!->Rules. Confused? Excited? Curious? I'm going to try to explain in a little more detail some very curious things about Shoes. **Everybody stumbles** over those rules but I'm guessing programmers from other languages stumble over this more than newbies. 

It's common in Ruby DSL's (Domain Specific Languages) to do some trickery with self. I doubt Shoes was the first. Much of Shoes is dependent on these tricks. It's what makes Shoes great and it also what limits how far you can push the limits. You're all are Ruby programmers so you probably don't believe that. It defines how hard it is to push the limits of Shoes and how much work you'll do. 

### Shoes.app

First, It's a GUI Window (mode-less in native toolkit terms). Dialogs Windows like alert() and ask__open_file() are not really Shoes.app's - they are more like odd controls or widgets. You really can't poke around inside Dialogs but you poke other Apps if you're a hearty soul.

My preferred way to create a new Shoes.app from a Shoes script is to use the window method and I always use do end keywords because { } can behave differently. If layout is important, then I don't trust the part of the manual that says new windows get a flow layout. I don't believe that is always true. Little test scripts can use defaults. Real programs explicitly declare what they want. 

```ruby
Shoes.app title: "Base Window" do
  @my_windows = []
  button "new window" do
    win = window title: "New Windows" do
      @win_stack = stack do
        para "This is the new window"
      end
    end
    @my_windows << win
  end
  button "show windows" do
    @my_windows.each {|win| @stk.append {para win.inspect} }
  end
  @stk = stack do
    para app.inspect
  end
end
```
This example shows many things: In the show_windows button block we're appending to @stk but it hasn't been defined yet when we read the code from top to bottom. Not true. It's all been read by Shoes before anything appears on screen but not all of it is executed until the buttons are pressed. 

What do you need to do if you wanted to show in all para in @stk in all the open 'New Windows' As any Ruby programmer knows, there are multiple ways to do anything and some of them don't work. It's only a thought exercise.

You'll also notice that Shoes windows are described as Shoes::Types::App . Accept it. It is what it is. That is the class of a Shoes Window (or app)

### app or 'mini-me'
The more observant might also wonder about that `para app.inspect` in the @stk block. Who or what is app? It's not an instance variable you created but that's what it looks like.  Then you notice it's the current Shoes::Types::App (aka Shoes.app or Window) Is that `self` for this Window (App) ? No. It's more like `mini-me` - it's only part of the Window(App), a funky subclass sort of.  Look in the manual Shoes->Special and you'll see entries for some methods that are indeed very special

app is always there in a Window(App). You probably don't want to create a variable named app in your script and you surely don't want to define a method name app. _Note to meta-folks, you can override some C methods with Ruby. Dragons. _  If it was up to me, I'd name it 'funkydragon' instead of 'app' but that ship set sail long ago and we have 'app'. 

### Shoes.APPS 
This is a Ruby constant in module Shoes:: It returns an array containing all the active mini-me's. At the time it's called.  Remember, mini-me's are only related to Windows(Shoes.Apps)

