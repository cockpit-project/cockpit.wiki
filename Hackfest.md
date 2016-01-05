## Cockpit Hackfest

http://cockpit-project.org

Connect: 
 * Freenode IRC #cockpit
 * [Mailing list](https://lists.fedorahosted.org/pipermail/cockpit-devel/)

You need:
 * A system with Cockpit installed, like Fedora 23
 * ```yum install cockpit``` or ```yum update cockpit```
 * ```systemctl enable cockpit.socket```
 * One time after installation, to run immediately: `systemctl start cockpit`
 * Login as "root" or as a user in the "wheel" group

Or you need Vagrant:

```
$ git clone http://github.com/cockpit-project/cockpit
$ cd cockpit
$ sudo vagrant up
```
   
Handy links to get started hacking:
 * A simple Cockpit plugin: http://stef.thewalter.net/creating-plugins-for-the-cockpit-user-interface.html
 * Make a DBus based plugin: http://stef.thewalter.net/using-dbus-from-javascript-in-cockpit.html
 * Goals of Cockpit: http://stef.thewalter.net/ideals-of-cockpit.html
 * Learn about the Protocol: http://stef.thewalter.net/protocol-for-web-access-to-system-apis.html
 * Embed Cockpit: https://github.com/cockpit-project/cockpit/blob/master/examples/embed-cockpit/application.html https://www.youtube.com/watch?v=xbxvEFXaIGw&feature=youtu.be
 * Documentation: http://files.cockpit-project.org/guide/latest/
 * Open starter issues: https://github.com/cockpit-project/cockpit/labels/starter
 * Bigger feature ideas: https://github.com/cockpit-project/cockpit/Ideas