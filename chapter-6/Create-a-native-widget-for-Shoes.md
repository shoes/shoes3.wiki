This is harder to do than [[Creating a Class for Shoes in C]] which describes
 adding an 'svghandle' method to canvas and a native class that tries to be a 
 canvas.  This wiki note will describe creating a brand new widget. You'll
  want to read the note/failure above because wiring in .c and .h and macros very similar.

We are going to start from the bottom which is shoes_native_create_surface
 which is just a rectangular section of pixels in Gtk/Cocoa that can be moved,
  updated and respond to mouse events and key strokes in that windows. Shoes 
  still has remnants of the VLC widget so we have a decent chance this 
  will work.
