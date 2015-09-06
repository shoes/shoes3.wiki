This page is some design note about a new widget that might appear in 3.2.25 (or later). I've called it multi_line_box (or maybe text_edit or ...) It would look similar to a Shoes edit_box but it is more complicated and features rich. **This would not** replace edit_box.

When writing the show_console code for Shoes 3.2.24 I used Gtk Widgets and OSX facilies that Shoes does have a mapping too and that's OK. The console is just barely connected to Shoes. I was also struck by the common things I saw in the [GtkTextView](https://developer.gnome.org/gtk3/stable/TextWidget.html) widget and NSTextField + some Cocoa delegaters/protocols.  Could they merged into a common Shoes  widget with it's own unique methods, simplified a bit (the native API is huge).

It's not for beginner to use in place of edit_box. Not at all. While some of the normal Shoes methods would be implemented

## What would it do?   

That Gtk link about gives you a good idea. There is any array of lines in a scrolled window. You can delete lines and characters, insert and append lines and characters. That is very painful to do with edit_box.

## What problems does it fix? What would it be used for?

There are several open issues that might be solved with this widget.

The isp.rb script that I use for various examples that monitors pings would be much simpler. I'm aware of other folks that like to use Shoes to monitor processes or computations and have it appear in a edit_box widget. 

It could be used to write a much nicer IRB console for example. Think larger. One could write a simple text editor. One could eval the contents of the editor buffer (or a selection off it). That would make Shoes an IDE.

But first we need that widget and an API.

##  Proposed API - work in progress.
We'll try to implement the Shoe common methods for widgets of course where they make sense. We'll implement the current edit_box methods. focus() yes. text() and text= work on the entire buffer. The string is suitable for writing to a file so it's got embedded new line characters in it. Just like it does now for edit_box.

### change(key)

 This will be different. Its called with an arg that is the keystroke before actually modifying the contents. Returning `true` will insert it where ever the insertion point is set. Return false or nil means don't insert the character.

The insertion point is the place in the buffer (think line#+character# although the details are not determined yet) We will need some methods to get and set what ever that is.

### append (string)
  Appends string at the end of the buffer. By default, this scrolls the view up. The internal insertion point is modified to be at the end of the modified buffer. If the string has newlines inside then new lines will be created.

### insert(string, at: insertion_point)

  If :at is not given, it's an append and the _internal_ insertion point will move to the end of the buffer after insertion. If the string has newlines then new lines will be created. If the :at arg is given then the

## insertion point
## markup tags
## keystrokes 
## Scrolling