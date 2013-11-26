### Objectives
* Provision and configure disks
* Storage pools: Add capacity, resize filesystems, add new devices
* Detect and replace failed drives, repair filesystems
* Monitoring - storage health, capacity & free space, performance

### Tentative Design

**Dashboard**
The dashboard focuses on storage in use (mounts), regardless of if this is local storage, storage over NFS, uses software/hardware RAID or storage pools (lvm, zfs, btrfs) and their current space usage. When a disk is plugged in for the first time, or if an existing disk is formatted, it shows up as an unprovisioned disk. Clicking that disk will allow you to put a filesystem on the disk, add it to a storage pool, set up a RAID mirror/stripe.

![dashboard mockup](https://raw.github.com/cockpit-project/cockpit-design/master/storage/storage.png "Dashboard mockup")

**Individual mount**
![mount mockup](https://raw.github.com/cockpit-project/cockpit-design/master/storage/storage-mount.png "mount mockup")

**Individual disk**
![disk mockup](https://raw.github.com/cockpit-project/cockpit-design/master/storage/storage-disk.png "disk mockup")

### Relevant Art

### Comments
* Currently missing a good way to show load perfomance on a individual disk.

### See Also

* [GNOME Disks design page](https://live.gnome.org/Design/Apps/Disks) and [screenshots](http://davidz25.blogspot.co.uk/2012/03/simpler-faster-better.html)
* [Add NFS Datastore for VMware vSphere](http://www.youtube.com/watch?v=G3lMVOEOhxc)
* [RAID Redesign for Anachonda](https://fedoraproject.org/wiki/Anaconda/UX_Redesign/RAID_Redesign)
* [Guide to system-config-lvm](http://www.howtogeek.com/127246/linux-sysadmin-how-to-manage-lvms-with-a-gui/)
* [Storage Management with an LVM GUI](http://www.linux-mag.com/id/7796/)
* [Storage Pools and Snapshots with Logical Volume Management](http://www.linux-mag.com/id/7454/)
* [Enterprise Volume Management System](http://evms.sourceforge.net/gui_screen/)
* [KDE Volume and Partition Manager](http://sourceforge.net/projects/kvpm/)
* [Manage Storage Spaces and Storage Pools in Windows Server 2012](http://www.youtube.com/watch?v=oF1VoIftDMs)
* [A Beginner's Guide To LVM](http://www.howtoforge.com/linux_lvm)
* [I Can't Believe This is Butter! A tour of btrfs. - Avi Miller](http://www.youtube.com/watch?v=hxWuaozpe2I)
* [Why You Need ZFS](http://www.youtube.com/watch?v=6F9bscdqRpo)
* [Vcenter Storage](http://pubs.vmware.com/vsphere-51/index.jsp#com.vmware.vsphere.storage.doc/GUID-8AE88758-20C1-4873-99C7-181EF9ACFA70.html)
