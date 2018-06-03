## Layouts

It's difficult to get certain layouts implemented with just stacks and flows.

The Gtk Grid layout could be added. We'd need an Cocoa implementaion a non
trivial bit of code if we can't find one in the open source world, As for the
api consider stack. 
```ruby
stack {options} do
  button "title", width: 100
  edit_line  width: 200
end

grid {rows: 2, columns: 2) do
  button "title", row: 0, column: 0, width: 1, height: 1
  edit_line row: 1, column: 0, width: 2, height:1 
end
```
Would that produce similar results? Should it? 
