This wiki explains how the application detects changes to which module or submodule the user is on, and loads the appropriate code.

## Detecting url hash changes ##

The code which drives our routing is fairly unsophisticated; it's a relic from the time it was written, about 2011.  Basically, when the application starts up, and the user logs in, we subscribe to the window onhashchange event. You can see this in `framework/globalUtils/uiInitializer.es6`. 

Whenever the hash changes, we first fire an event on our global message bus, and give any active application sections an opportunity to tack on their own changes, which will merge with the current hash change, without creating another entry in history. Once the hash change is finalized, we notify the router.

## Routing ##

What follows is a very rough, high-level description of how our router works.  It was originally written when in the days when prototype-js was driving our entire application; as our architecture has matured, the router has been adjusted and tweaked, while always maintaining backward compatibility.  The result is that it's far more complex than it needs to be.

### Loading a new module ###

Modules are identified off the url hash like so

`http://members.centralreach.dev/2/this-is-the-module/this-is-the-submodule-or-blank-for-default-submodule`

When the module portion of that url changes, the router detects it, then loads the JS and html, which are always of the form `2/${module}/${module}.js` and `2/${module}/${module}.htm`. Loading is done via SystemJS for now, with webpack on the horizon. 

The html is injected into the dom at the right place, and the class / constructor function returned for the module is initialized; an instance is created, and then `initialize` is called. This gives the module an opportunity to ... initialize itself.

### The module's lifecycle ###

Once a module is initialized, it's basically responsible for any submodules that need to be loaded.  Whenever the hash changes *within* a module, the router will call `smartSwitch` on the module.  This method is purely useless; it's a piece of legacy cruft that serves no actual purpose today. Basically the method receives the current module name, as it is in the hash, and returns true if that name matches the current module's name.  I think the original purpose was to allow a module to somehow respond to multiple names, but in practice it's just useless boilerplate nobody has bothered to get rid of since it doesn't really cause problems.

