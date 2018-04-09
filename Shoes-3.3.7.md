Shoes 3.3.7 adds some much deeper integration to the platforms, not always cross platform.

Features:
* Menus
* Multiple Monitor Support
* Gtk Theme support for Linux and Windows
* New Start up and Application logic
* Fix shoes bugs with Gtk 3.20+ 
* Possible Dbus event handling (Linux only)

Once this is done, then it might be easy to use Gtk3 on OSX but that is not a goal at this point. What **is** a major goal is to greatly improve how Shoes uses Gtk3 and the features in Gtk3.  

We're going to use GtkApplication which can create a Multi-Document-Interface (MDI) applications. In truth,  Shoes on OSX already is MDI. In MDI a single running app handles all documents of a certain type and a launch request passes an internal message to the app to open a new window with the new doc in it. This is a major change for how Shoes Linux/Windows works. Of course we also want Shoes on Linux/Windows to work like it always did. 

Some information is needed very early in the startup, before Shoes and Gtk3 is fully initialized. So, we read a shoes.yaml file and set some C level globals.  Note, if you are building Apps and want to hide the "Shoes-ness", you're going to like that file and these new features. What's in shoes.yaml?
* App_Name: <string>
* Theme: <string>
* Have_Memus: <t/f>
* MDI: <t/f> 
And probably some more things. 

App_Name changes from "Shoes" to your string just anywhere the name is displayed to the user.  It nullifies some confusing name changing methods you had to call in your scripts.

The theme name is planned to match a theme you have created and modified and installed in your copy of Shoes. Or it might be and theme installed in the system, different from the normal theme you use. It too soon to say how well this will work - Downloaded themes can throw out a lot of warnings and error message to the console.

MDI just tells Shoes and the GtkApplication code to do the mdi thing - One copy of Shoes and send dbus messages to trigger Gtks signals like "open". In non MDI mode (the old way) Shoes registers a dbus address for com.rbshoes.shoes-<pid>.  _[Note to Self] We should have another setting in shoes.yaml for "Domain:_ so the developer can their set their dbus name.

Use_Menus sets the default for where shoes apps (windows) launch with space for a menubar and a default set of menus. Ignored on OSX because there is no choice possible.

It's very likely there will be new Shoes class for those shoes.yaml settings so you can change them after startup although not every will actually change anything and it platform dependent. 

[[Menus]] are covered in another wiki article.

Multiple monitor support appears to be easy to do. Testing is the problem since the Shoes developer(s) don't have machines with multiple monitors. 

Dbus support might be as easy as using an existing gem so your Shoes app can launch and control other Linux apps. Shoes does register with the dbus in 3.3.7 now - that should be good enough.

Gtk3 themes are going to take time to figure out. Conceptually easy except not a Shoes widgets in Shoes 3.3.6 use theme - button is a particular problem. However it might help with those looming Gtk 3.20 problems. 

### Monitors
There will be simple support for multiple monitor systems.  Monitor numbers start with 0. There is always a default monitor (0 for 1 monitor systems). You can get the number of monitors and the default monitor (number) 
```ruby
st = Shoes.settings
st.monitor_count -> returns the number of monitors
st.monitor_default -> returns the default number number
st.monitor_geometry[<int>] - returns array [x, y, width, heigth] for given monitor <int>

app.monitor = <number> - moves the app (window) to monitor <num>
Shoes.app { :monitor => <num>} do ... end
```
Dialogs may not adhere to being moved or set to a monitor.

