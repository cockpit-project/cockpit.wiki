# Feature: Firmware updates

### Notes
 * uses fwupd.org database
 * A timer to check for updates on maybe a daily basis?
 * Should the updates be online or offline?
 * Rollback support (future?)?
 * Manual file upload? (weakens the carrot part of the fwupd database)

### User stories

 * **Robert** is a sysadmin at a small company. They have a Dell Poweredge server that they use for simple file sharing and code hosting across the company. There is an firmware update available for the server BIOS.

### Workflows
 * **Robert** logs in to the system he gets notified there is a new firmware update.
 * He dives in to the details and it says it's a change that brings performance improvements.
 * It looks OK, so he hits update.
 * The new firmware gets applied.

### Implementation Notes and Technical Limitations

### Wireframes

### Prior art
 * [iDrac7](http://crtech.tips/updating-firmware-via-idrac7-webgui/)
 * [GNOME Software](https://raw.githubusercontent.com/gnome-design-team/gnome-mockups-software/master/wireframes/atomic-updates-wires.png)
 * [Intel SSD drive toolbox](http://www.storagereview.com/images/SR%20335%20FW%20Update.png)

### Feedback

 * Andreas Nilsson <anilsson@redhat.com>
 * Kalev Lember <klember@redhat.com>