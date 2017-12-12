Think of events as a stream of user clicks, mouse moves, keypress  and such.
Shoes just passes them on to your click block or the keypress block, if you have them.
Dont't have those 'event handlers' defined in your script? You won't be notified.
But, those events are seen by Shoes and it knows your script did not ask for
click events (for example) to be sent to it. How does Shoes know that? You did't
set a click handler (or keypress handler).

So, you have a  stream of events (clicks, mouse moves, keypress). If your script
asks to be notified of those events then you click or keypress block is called,
buttons get pressed, character enter edit_lines and you have Shoes working normally.

What if you wanted to spy on all events, or prevent or modify events before
the normal processing. Why would you want to do that? Perhaps you want to
create a GUI builder app - you don't all clicks going to the being-built layout. Or you 
could write a program to capture all the events as you use a Shoes app and then later
play them back - for testing or presentations? 

Let me be very clear: Only Shoes Experts will survive poking inside the event stream!

Shoes 3.3.5 introduced the ShoesEvent class and the 'event' block

```ruby
Shoes.app do
   button "one" do
     puts "button one"
   end
   click do |button,x,y,mods|
     puts "click at #{x},#{y} for button #{button}
   end
   
   # Get's gnarly here
   event do |evt|
     evt.accept = true
   end
end
```
That gnarly event block will be called before the button block gets run and before
that click block is called. As the writer of the event block, you control whether to pass
the event on (accept it) for normal processing or don't pass it on (evt.accept = false).

If you don't have an event block everything behaves as it always did. Once you add the event block
you will play in a different sandbox and some of the rules are strict - you will always do an evt.accept = t/f
Failure to do so will just confuse you.  I use `evt` as the block arg so it does't confuse
anybody reading this. `event` is the Shoes level method. `evt` is the block arguement and is an object 
of Class ShoesEvent.

If you have that event block in your script, Shoes will start creating ShoeEvents objects for it
to deal with and you have to deal with them all - accept = t/f. You might imagine thats there's a lot of
object creation and garbage collect is going to run sooner and more often. Correct. This is not something
for the normal script writer to use. 

### Setting an event block 

You can set an `event` block into a different window. It's not inuitive but 
you can do it and you should consider using it in your design. 

### ShoesEvent class

It's a C struct with Ruby getters and setters methods for each of the fields in the struct.
You probably won't be creating these object in your code. Shoes does it and gives them to your event 
block

#### accept 
You've aleady seen that there is the `accept` field and I've warned you to alway set it
before level the event block

#### type

This where the fun begins. This is a Ruby symbol, not a string. Although it prints
like it was a string, it's not a string.



