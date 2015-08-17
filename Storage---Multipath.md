### What is it?

"Multipath" is the situation where a storage device is reachable via more than one kernel block device.  Writing to a block number using one of the block devices will be visible when reading the same block number from any of the other block devices.

This happens when a storage device is connected via multiple cables to a machine, to increase reliability and performance.

### Why should Cockpit care?

Multipath devices must be used carefully since the normal exclusion mechanisms only work for single block devices.

For example, if one of the block devices of a multipath device is mounted as a filesystem somewhere, there is nothing in bare system that will stop (or even warn) someone from overwriting the storage device via another block device of the same multipath device. 

As another example, if you create a filesystem via one block device, the udev properties of the other block devices are not updated.  (XXX - check this.)
 
### What will be done
