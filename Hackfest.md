## Cockpit Hackfest

See you in room A133 at Devconf Brno, Friday 14:10

http://cockpit-project.org

You need:
 * Fedora 21 or rawhide
 * For Fedora 21 install this COPR: https://copr.fedoraproject.org/coprs/sgallagh/cockpit-preview/
   * ```yum install dnf dnf-plugins-core```
   * ```dnf copr enable sgallagh/cockpit-preview```
 * ```yum install cockpit``` or ```yum update cockpit```
   * Maybe: ```yum remove cockpit*```

 * One time after installation: `systemctl start pmcd`  (workaround for bug)

 * Login as "root" or as a user in "wheel"
   
Handy links to get started:
 * http://stef.thewalter.net/creating-plugins-for-the-cockpit-user-interface.html
 * http://stef.thewalter.net/using-dbus-from-javascript-in-cockpit.html
 * http://stef.thewalter.net/ideals-of-cockpit.html
 * http://stef.thewalter.net/protocol-for-web-access-to-system-apis.html
 * Documentation: http://files.cockpit-project.org/guide/latest/
 * Open starter issues: https://github.com/cockpit-project/cockpit/labels/starter