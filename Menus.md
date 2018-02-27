# Menus, menuitems and a menubar

This was never part of the original philosophy of Shoes or the design goals. However, it appears possible to get some minimal menus implemented.  As anyone who has used osx and linux or windows know, OSX is different. I has one menubar for all the windows in your application.  If you think about it harder it becomes even more difficult to figure out how Shoes could emulate one model on the other system because there's more got-cha tricks in those competing models that you appreciate. 

Menus are totally optional - you have to ask for them.

## First simplification
If you need menus for your application **and you want to be cross platform** then you won't spawn new Shoes.apps or Windows and put menus on those sub windows/app. In other words you'll use the one menubar model.  It's not that much of design constraint. 

### Second simplification
Shoes doesn't allow submenus (yet). We don't have icons in the menus (yet) or mnemonics.