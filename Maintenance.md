### Releases

We're working on setting up continuous delivery for Cockpit. The work in progress is in this repository:

https://github.com/cockpit-project/cockpituous

Contact Stef or Peter for help if you need to use it or something broke with it.

### Updating a Javascript Dependency
 * Not for the faint of heart ... javascript dependencies are notorious for not having stable API. Dragons etc...
 * Update the version number in ```tools/bower.json``` 
 * Run 'make update-lib'
 * Use git commands to examine what changed, make sure it matches expectations, and turn it into a pull request.

[Merging Pull Requests](How-@mvollmer-merges-pull-requests)