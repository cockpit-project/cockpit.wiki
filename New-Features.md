This is a rough outline of how we work on new features.

In general there is the technical and the design side of a feature. The two can be done partially in parallel. At the end of the day, however, Cockpit is design driven. Features that are meant to be included upstream should be designed together with our designers.

Configuration logic and system management is almost never implemented in Cockpit. There is almost always a configuration service, API or tool that performs the actual configuration and "owns" the state of this particular part of the system.

## Technical 

Prototype a DBus plugin and prototype how you're going to access the underlying configuration service. Make sure you can get notifications when the system changes. DBus is the ideal mechanism for interacting with the configuration service, and provides a rich model for RPC and state.

See the following for references on how to create such a prototype:

 * http://stef.thewalter.net/creating-plugins-for-the-cockpit-user-interface.html
 * http://stef.thewalter.net/using-dbus-from-javascript-in-cockpit.html
 * http://files.cockpit-project.org/guide/latest/
 * https://github.com/cockpit-project/cockpit/tree/master/examples

## Design

Make sure your feature fits within Cockpit's principles and goals: http://stef.thewalter.net/ideals-of-cockpit.html

Start a design page on this wiki, with stories, use cases. This is for the work to be integrated *into* Cockpit core experience. 

 1. Make a new wiki page at https://github.com/cockpit/project/cockpit/wiki similar to above.

 2. Build and document personas for people we are targeting with the feature.

 3. Describe the stores of the problems that they need to solve with these features.

 4. Document the distinct use cases we're targeting, make notes of underlying technology used to accomplish each use case, if possible.

 5. Build workflows for how the Feature should be used for each use case. Iterate with the designers on these.

 6. Work with the designers on designs for the abov eworkflows.

Examples:

 * https://github.com/cockpit-project/cockpit/wiki/Atomic:-Kubernetes-dashboard
 * https://github.com/cockpit-project/cockpit/wiki/Atomic:-OSTree-Update

