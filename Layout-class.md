This is an idea for Shoes 3.3.8 or beyond.

One way to approach the whole layout issue would be to have something like the user defined Shoes Widget only for slots. `class MyLayout < Shoes::Slot` You would get all the slot methods add,clear,replace,hide to intercept if needed as well as contents array.  The class author would need to supply a method for shoes_place_decide() to call for (re)sizing.

From the user perspective, and borrowing from Android constraint layout 
```ruby
require `shoes/contraints`
Shoes.app do
  stack do
    para "Demo"
    @cl = constraint_layout width: 300, height: 200 do
       b1 = button "one", width: 40
       b2 = button "two", width: 80, height: 30
       self.topleftpos b1,20,10
       self.radius b1,b2,120
    end
    para "after"
  end
end
```
shoes/constraints:
```ruby
class constraint_layout << Shoes::Slot
  attr_accessor :width, :height, :contraints
  def initialize(hashargs)
    @constraints = {}
  end
  
  def topleftpos (widget,top,left)
    # initial position
    @constraints[widget] = [:fixed, top, left]
    widget.move_to(top,left)
  end

  def radius(wid1, wid2, degrees)
    # initial position
    @contraints[wid1] = [:radial ,wid2, degree]
    ntop,nleft = compute_radial(wid1, degrees)
    wid2.move_to(ntop,nleft)
  end
  
  # called from inside Shoes:
  def resize(new_x, new_y, new_w, new_h)
    recompute_all_xy(new_x, new_y, new_w, new_h)
    @constraints.each do |wid, ary|
      case ary[0]
      when :fixed
        x = @widgets[wid].x
        y = @widgets[wid].y
        wid.move_to(x,y)
      when :radial 
    end
  end
end
```
Of course that example is woefully wrong and incomplete - fixing it is not the question. The question is this API sufficient for writing Layouts? 

## References
### AutoLayout 
1. [Gtk emeus](https://github.com/ebassi/emeus)
2. [Apple VFS](https://developer.apple.com/library/archive/documentation/UserExperience/Conceptual/AutolayoutPG/VisualFormatLanguage.html)
### iOS AutoLayout Videos
1. [Part 1](https://www.youtube.com/watch?v=TfKv1MYxnA4)
2. [Part 2](https://www.youtube.com/watch?v=Bl_YZLKPg1c)