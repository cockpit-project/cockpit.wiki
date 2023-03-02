### Prerequisite

Since you 're considering contributing you are probably already familiar with Cockpit as a user. If not, first install Cockpit on your local machine as described in:

https://cockpit-project.org/running.html

### General

Cockpit is a meritocracy: prove you are reliable and you'll earn commit privileges.

Work currently in progress and bugs are in the [issue tracker](https://github.com/cockpit-project/cockpit/issues). There is no separate bug tracker, so use this liberally for bugs, feature requests and proposed changes. Modify the project in your own fork and issue a pull request once you want other developers to take a look at what you have done and discuss the proposed changes.

In order to avoid duplicate work, it is advisable to show others what you are working on. You can do this on [irc or the mailing list](About#contact-developers--stay-up-to-date) or by discussing issues in their respective github thread. If an issue has a developer assigned, you may wish to check with that developer to see if they are already working on the issue.

### Getting Started
 * Check out the [git repo](https://github.com/cockpit-project/cockpit), learn how to build it and run it. Change a string in the code somewhere and make sure you can see the change in the browser. See [HACKING.md](https://github.com/cockpit-project/cockpit/blob/master/HACKING.md) for details.
 * Keep in mind the [project ideals](http://cockpit-project.org/ideals.html)
 * If you are looking for someplace to start developing, issues are marked [with a good-first-issue label](https://github.com/cockpit-project/cockpit/issues?q=is%3Aopen+is%3Aissue+label%3Agood-first-issue) when they are a good introduction to Cockpit and of limited scope.
 * [Documentation](https://cockpit-project.org/guide/latest/) (be aware: possible version differences)
 * [Set up integration tests](https://github.com/cockpit-project/cockpit/blob/master/test/README.md). Automated tests are an important part of Cockpit and every new feature should be accompanied by its tests. 

### Source Code
Cockpit encompasses different languages and is developed by multiple developers. When contributing, please adhere to the [coding style guidelines](Cockpit-Coding-Guidelines).

Here is a detailed description of the [commit workflow](Workflow) (including [review criteria](https://github.com/cockpit-project/cockpit/wiki/Workflow#review-criteria)) and as an example, [how @mvollmer merges pull requests](How-@mvollmer-merges-pull-requests).

### User Interface / Design
Cockpit's user interface is based on [PatternFly](https://www.patternfly.org/). Please be aware of this, especially of the [design patterns](https://www.patternfly.org/pattern-library/) when proposing changes to the user interface.

An overview of things currently in design can be found [here](Design).

### Further reading
 * [Create plugins for the user interface](https://cockpit-project.org/blog/creating-plugins-for-the-cockpit-user-interface.html)
 * [Starter Kit - the turn-key template for your own pages](http://cockpit-project.org/blog/cockpit-starter-kit.html)
 * [Make your Cockpit page easily installable](http://cockpit-project.org/blog/making-a-cockpit-application.html)
 * [Use DBUS from javascript in Cockpit](https://cockpit-project.org/blog/using-dbus-from-javascript-in-cockpit.html)
 * [Protocol for web access to system APIs](https://cockpit-project.org/blog/protocol-for-web-access-to-system-apis.html)