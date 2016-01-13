This is harder to do than [[Creating a Class for Shoes in C]] which describes
adding an 'svghandle' method to canvas and a native class that tries to be a 
canvas.  This wiki note will describe creating a brand new native widget. You'll
want to read the note/failure above because wiring in .c and .h and macros 
will be very similar.

We are going to start from the bottom which is shoes_native_create_surface
which is just a rectangular section of pixels in Gtk/Cocoa that can be moved,
updated and respond to mouse events and key strokes in that windows. Shoes 
still has remnants of the VLC widget so we have a decent chance this 
will work.

VLC was removed with this commit
https://github.com/shoes/shoes/commit/5271cb6af2927481869de18221abcb19fac50cfb#diff-d79c549efc22f563775c25100e5b0c9f
so you might want to review how it was implemented as a native widget.

Since this is a native widget, we are going to add code to native.h
gtk.c and cocoa.m as well as canvas(.c and .h) and ruby(.c and .h)

Svg will be an rectangular widget. It will respond to many common Shoes
element commands and support a style or two where it makes sense. We'll 
try to do most of the work in svg.c rather that litter up canvas.c and ruby.c

In canvas.h we add 
```
typedef struct {
  VALUE parent;
  VALUE attr;
  SHOES_CONTROL_REF ref;
  RsvgHandle *handle;
  shoes_place place;
  SHOES_SLOT_OS *slot;
} shoes_svg;
```
We need to 

We'll also create a native/gtksvg.c whick will implement the
shoes_native_svg_XXX functions. Cocoa.m will also have shoes_native_svg methods. 
Those are declared in native.h so lets add these to native.h
```
SHOES_SURFACE_REF shoes_native_svg_new(shoes_canvas *, VALUE, shoes_place *);
void shoes_native_svg_position(SHOES_SURFACE_REF, shoes_place *,
    VALUE, shoes_canvas *, shoes_place *);
void shoes_native_svg_hide(SHOES_SURFACE_REF);
void shoes_native_svg_show(SHOES_SURFACE_REF);
void shoes_native_svg_remove(shoes_canvas *, SHOES_SURFACE_REF);
```
We'll need to update the make/*/env.rb files to compile gtksvg.c and
then we'll need to write gtksvg.c to match - we'll end up writing much more
code of course. For now I'm just getting things to compile and link together.
You won't be suprised at the code in gtkvsg.c at this point - it's just
the shoes_native_surface_functions cloned out of gtk.c and renamed.

To test where it can even create and svg object we'll need a Shoes script
to call svg and we'll gdb step thru it starting a shoes_canvas_svg. every
thing allocs oK but running gets a draw method missing from shoes and
a 'drawing failure' message from Gtk. We haven't wired the up gtk signals so that
doesn't surprise me. We need to add some more declares and code. In
canvas.h, the svg section looks like
```
VALUE shoes_svg_new(VALUE, VALUE, VALUE, VALUE);
VALUE shoes_svg_alloc(VALUE);
VALUE shoes_svg_draw(VALUE, VALUE, VALUE);
VALUE shoes_svg_show(VALUE);
VALUE shoes_svg_hide(VALUE);
VALUE shoes_svg_get_top(VALUE);
VALUE shoes_svg_get_left(VALUE);
VALUE shoes_svg_get_width(VALUE);
VALUE shoes_svg_get_height(VALUE);
VALUE shoes_svg_remove(VALUE);
```
and of course we need those new functions in svg.c (who will call
shoes_native_svg_xxx equivalents if needed)

We also need change tell the ruby.c code that we have a new class
```
  cSvg   = rb_define_class_under(cTypes, "Svg", cNative);
  rb_define_alloc_func(cSvg, shoes_svg_alloc);
  rb_define_method(cSvg, "draw", CASTHOOK(shoes_svg_draw), 2);
```
Unlike the svghandle example, we're defining a subclass of cNative in module
cTypes instead of a subclass of rb_Cobject.

Now we need to work on the shoes_svg_draw () function in svg.c. It is   
called many many times from Shoes (in ways mysterious to Shoes). 
