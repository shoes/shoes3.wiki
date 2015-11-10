In Shoes 3.3.0 we wanted to create a class to represent Librsvg's RsvgHandle.
 This class doesn't do any drawing it just creates that handles new(file), 
  new(string) and provides some getters and setters to manipulate the RsvgHandle
in the object. We may have to deal with ruby gc or maybe not.

First we need a Class name. 'svg' would not be good here because we might 
want that much later when get we around to drawing. 'svghandle' will do for 
now. Then we need a class name for the C code - that will be cSvgHandle which 
needs to entry in shoes/ruby.h
`extern VALUE cSvgHandle;`
And we'll match it in shoes/ruby.c near the top of the file with
`VALUE cSvgHandle;`

Now we need to modify shoes/ruby.c to create the Ruby object in the Shoes 
hierarchy of classes. It's not going under Shoes.app (too much confusion in 
there already). We'll use cTypes even though this class is not drawable. 
We'll use Timer as a prototype. So Way down in shoes/ruby.c around line: 5032 we add
```
  cSvgHandle    = rb_define_class_under(cTypes, "Svghandle", rb_cObject);
  rb_define_alloc_func(cSvgHandle, shoes_svghandle_alloc);
  rb_define_method(cSvgHandle, "close", shoes_svghandle_close);
```
That's our svghandle.new() method and a close method for the class. We have 
to write those C functions somewhere and sadly ruby.c is a good place - 
otherwise we'd have to create a .h file and include that in the proper places. 
Where in the ruby.c file is important, it has to be ahead of line 5032 so 
the C compiler has already seen them. So around line 4426, we add 
