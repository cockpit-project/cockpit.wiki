Cockpit should allow people to update their OSTree based Atomic system.

### Notes

 * OSTree has a simple to represent update/rollback model.
 * Requires a reboot after an update/rollback.
 * Can we figure out if an update represents a security update?
   * Or if security updates are available and thus the system needs to be updated/rebooted.
 * Not clear if we want to include the concept of switching OSTree branches/channels in Cockpit.
 * This feature will probably be simple for the time being.
 * This feature doesn't include updating containers, which is pretty undefined at this point.
 * https://coreos.com/assets/images/screenshots/GroupList-HiDPI.png

### Stories

Write the user stories, workflow that will drive design.