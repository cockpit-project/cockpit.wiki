Cockpit should allow people to configure the iSCSI initiator on the host.

### Notes

 * iSCSI is a way of mounting remote block devices.
 * Scope: This feature is only client side.
 * "iSCSI initiator" is the client side. "iSCSI target" is the server side.

### Stories

User stories, workflow that will drive design.

**User stories:**

**Robert** is a sysadmin in a datacenter. Robert runs a central SAN which exports it's LUNs via iSCSI. That SAN has an authentication mechanism which is based on the iSCSI initiator names. Robert wants to configure the iSCSI initiator name and a chap password to be able, to connect to one of the SAN's LUNs to attach that LUN to the local host.

**George** runs a startup he quickly needs to expand the storage of his heavily overloaded VM. George get's some block storage from his favorite online cloud storage provider, and now needs to set the CHAP informations of the iSCSI initiator to match the required credentials of the online provider, to be able to attach the new block storage to the VM.

**Patricia** 


### Workflows

Add multiple workflows here, for the various tasks that need to be accomplished.

Robert:
 * ...

George:
 * ...

### Wireframes
 * ...

### Technical Notes
 * ...

### Feedback
Please give feedback on the above!

