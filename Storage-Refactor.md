The "Storage" part of Cockpit needs to be pretty much redone
completely, maybe touching every line of code.  This is a gently guide
for getting started.

Now:

* Frontend code is in the "shell" package, in cockpit-storage.js.

* Frontend constructs a 'legacy inline page'.

* Frontend talks to cockpitd via D-Bus, protocol "dbus-jons2".

* Cockpitd talks to UDisks2 and storaged via D-Bus.

Goal:

* Frontend is in its own package, "storage-udisks".

* Frontend lives in an iframe, like the terminal.

* Frontend talks to UDisks2 and storaged directly, protocol
  "dbus-json3" via DBusClient, DBusProxy, etc.

* Frontend maybe takes inspiration from cockpit-networking.js and
  builds a nice model.

* Frontend uses Mustache to construct the HTML, and jquery-amend to
  update the DOM.

* Storage API is removed from cockpitd.

* We have a plan for how to talk to the next version of UDisks, which
  will merge storaged into itself as a plugin.


Thus, all the 'real' work is in the JavaScript parts of Cockpit, and
the goals can be reached in many orders.  One suggestion:

* Switch protocol from dbus-json2 to dbus-json3.

* Talk to UDisks2+storaged directly.

* Make a model ala cockpit-networking.js

* Switch to Mustache.

* Move into own package and iframe.
