# Menus, menuitems and a menubar

This was never part of the original philosophy of Shoes or the design goals. However, it appears possible to get some minimal menus implemented.  As anyone who has used osx and linux or windows know, OSX is different. I has one menubar for all the windows in your application.  If you think about it harder it becomes even more difficult to figure out how Shoes could emulate one model on the other system because there's more got-cha tricks in those competing models that you appreciate. 

Menus are totally optional - you have to ask for them.

## First simplification
If you need menus for your application **and you want to be cross platform** then you won't spawn new Shoes.apps or Windows and put menus on those sub windows/app. In other words you'll use the one menubar model.  It's not that much of design constraint. 

## Second simplification
Shoes doesn't allow submenus (yet). We don't have icons in the menus (yet) or mnemonics (yet). We do have accelerators and separators.  

## Third Simplification
Not everything has to be done or be perfect.

## Definition
Shoes defines things this way. These definitions(widgets) will differ from what you know in OSX and Gtk3 even though some names are shared. 

### menubar
The menubar is a horizontal strip of graphic real estate. In OSX it's on the top of the screen. In Linux and Windows it is a strip across the Window(s) The menubar has menus. In Shoes there will be a default menu already setup up. You should think three times before changing it and one of those rethinks will be done with OSX. 

### menu

A menu is a vertical stripe of dropdown space. A menu contains menuitems. A menu has a title like "Help". The title is shown in the menubar. A menu also has a position in the menubar (0 that "Shoes" menu)

A menu contains menuitems.

### menuitem

A menuitem has a title, shown in the menu, an optional accelerator key like ^h and a Shoes block that will be called when the menuitem is selected. 

## Simple example
Let add a Help menu to the menubar with an About menuitem and and a Cobbler menuitem
'''ruby
Shoes.app menus: true, width: 300, height: 200 do  
  mb = menubar
  helpmenu = menu "Help"
  @aboutitem =  menuitem "About", key: "control_h" do
    alert "This is a menu test", title: "About"
  end
  helpmenu << @aboutitem
  cobbleritem = menuitem "Cobbler" do Shoes.cobbler end
  helpmenu << cobbleritem
  mb << helpmenu
end
```
We get the current menubar, there will be one. We don't know if were are running osx or linux or windows so this script doesn't know what's in the Shoes menu so we'll **append** the help menu to the menubar.  But first we have to build the helpmenu object and then build all the menuitem objects and attach them to the menu. Then we can update the menubar.

That's it. In real life, that do..end block could to be tricky to write for your application. It's a lot like a Shoes button. 