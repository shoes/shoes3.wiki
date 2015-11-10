In Shoes 3.3.0 we wanted to create a class to represent Librsvg's RsvgHandle.
 This class doesn't do any drawing it just creates that handles new(file), 
  new(string) and provides some getters and setters to manipulate the RsvgHandle
in the object. We may have to deal with ruby gc or maybe not.

First we need a Class name. 'svg' would not be good here because we might 
want that much later when get we around to drawing. 'svghandle' will do for 
now. Then we need a class name for the C code - that will be cSvgHandle which 
needs to entry in shoes/ruby.h
`extern VALUE cSvgHandle;`
And we'll match it with a variable declared in shoes/ruby.c near the top of the file with
`VALUE cSvgHandle;`

Now we need to modify shoes/ruby.c to create the Ruby object in the Shoes 
hierarchy of classes. It's not going under Shoes.app (too much confusion in 
there already). We'll use cTypes even though this class is not drawable. 
We'll use Timer/TimerBas as a prototype for our SvgHandle. So Way down in shoes/ruby.c around line: 5002 we add
```
  cSvgHandle    = rb_define_class_under(cTypes, "SvgHandle", rb_cObject);
  rb_define_alloc_func(cSvgHandle, shoes_svghandle_alloc);
  rb_define_method(cSvgHandle, "close", CASTHOOK(shoes_svghandle_close),0);
```
That's our svghandle.close() method but where is the new()?  This confuses
*everyone*, _every time_. In ruby.c:4553 or so is a CANVAS_DEFS macro expansion 
and as the comment says the macro is in ruby.h - we need our svghandle in 
there.  Here is ours (line 253) - right after timer (our prototype)
```
f("+svghandle", svghandle, -1); \
```
We also need the function/method prototypes in canvas.h because just about 
everything in shoes has a canvas and we are no exception. So in canvas.h:578 we add 
```
void shoes_svghandle_new(VALUE, VALUE);
void shoes_svghandle_alloc(VALUE);
void shoes_svghandle_close(VALUE);
```
Now we'll write some skeleton code for our functions. Just enough to
compile and have something we can put a breakpoint on in gdb (lldb for OSX)

```
// new in 3.3.0

VALUE shoes_svghandle_new(VALUE klass, VALUE arg)
{
  return Qnil;
}
VALUE
shoes_svghandle_alloc(VALUE klass)
{
  return Qnil;
}

VALUE
shoes_svghandle_close(VALUE self)
{
  return Qnil;
}
```

We'll need a test script. (bugs/bug054.rb)
```
Shoes.app do
  svgh = svghandle.new("string");
end
```

Time to compile and build shoes and fix any typos. Once that's working lets fire up gdb. 

`gdb dist/shoes` on Linux Loose Shoes which is really what you want to run
if you're doing this.

gdb> br shoes_svghandle_new
gdb> br shoes_svghandle_alloc
gdb> r bugs/bug054.rb
