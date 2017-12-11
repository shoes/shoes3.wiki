Think of events as a stream of user clicks, mouse moves, keypress  and such.  
Shoes just passes them on to your click block or the keypress block, if you have them.
Dont't have those 'event handlers' defined in your script? You won't be notified.
But, those events are seen by Shoes and it knows your script did not ask for
click events (for example) to be sent to it. How does Shoes know that? You did't
set click handler (or keypress handler) so Shoes what it thinks is best.

There are a lot of 'events' sent, many you never have to deal with of they
simply call to click method (if you have one)

So, you have a  stream of events (clicks, mouse moves, keypress). If your script
asks to be notified of those event then you click or keypress block is called.

Event --> callback if you asked for it. 

