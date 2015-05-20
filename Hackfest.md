## Cockpit Hackfest

http://cockpit-project.org

You need:
 * Fedora 22 or rawhide
 * For Fedora 21 install this COPR: https://copr.fedoraproject.org/coprs/sgallagh/cockpit-preview/
   * ```yum install dnf dnf-plugins-core```
   * ```dnf copr enable sgallagh/cockpit-preview```
 * ```yum install cockpit``` or ```yum update cockpit```
 * ```systemctl enable cockpit.socket```

 * One time after installation, to run immediately: `systemctl start cockpit`

 * Login as "root" or as a user in "wheel"
   
Handy links to get started hacking:
 * http://stef.thewalter.net/creating-plugins-for-the-cockpit-user-interface.html
 * http://stef.thewalter.net/using-dbus-from-javascript-in-cockpit.html
 * http://stef.thewalter.net/ideals-of-cockpit.html
 * http://stef.thewalter.net/protocol-for-web-access-to-system-apis.html
 * Documentation: http://files.cockpit-project.org/guide/latest/
 * Open starter issues: https://github.com/cockpit-project/cockpit/labels/starter