### General
Work currently in progress and bugs are in the [issue tracker](https://github.com/cockpit-project/cockpit/issues). There is no separate bug tracker, so use this liberally for bugs, feature requests and proposed changes.

### Getting Started
 * Guide: [Set up a system and start hacking](https://github.com/cockpit-project/cockpit/blob/master/HACKING.md)
 * Guide: [Set up integration tests](https://github.com/cockpit-project/cockpit/blob/master/test/README). Automated tests are an important part of Cockpit and every new feature should be accompanied by its tests.
 * Keep in mind the [project ideals](About#project-ideals)
 * [Documentation](http://files.cockpit-project.org/guide/latest/) (be aware: possible version differences)

### Source Code
Cockpit encompasses different languages and is developed by multiple developers. When contributing, please adhere to the [coding style guidelines](Cockpit-Coding-Guidelines).

Here is a detailed description of the [commit workflow](Workflow) and as an example, [how @mvollmer merges pull requests](How-@mvollmer-merges-pull-requests).

### User Interface / Design
Cockpit's user interface is based on [PatternFly](https://www.patternfly.org/). Please be aware of this, especially of the [design patterns](https://www.patternfly.org/wikis/patterns/) when proposing changes to the user interface.

An overview of things currently in design can be found [here](Design).


### Further reading
 * [Create plugins for the user interface](http://stef.thewalter.net/creating-plugins-for-the-cockpit-user-interface.html)
 * [Use DBUS from javascript in Cockpit](http://stef.thewalter.net/using-dbus-from-javascript-in-cockpit.html)
 * [Protocol for web access to system APIs](http://stef.thewalter.net/protocol-for-web-access-to-system-apis.html)