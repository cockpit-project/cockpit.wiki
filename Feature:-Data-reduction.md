## Notes
 * Allow an administrator to save space by using data reduction on a volume.
 * Focus on create, modify, list, remove first

## User stories

Sarah Manning does system administration at a mid-sized software development company. They have a shared NFS file server where everyone can get OS ISOs, share files, etc. It has a OS disk, and a storage disk.
Space is running short on the server, and instead of buying yet another disk for it, she would like to try using data reduction, that she recently read about, on the storage disk to use space more efficiently.

Phillip J Fry is a software developer and wants to set up a new server at his office for running Virtual Machines.

## Workflows

Sarah logs in to Cockpit, there she selects the existing storage volume and turns on data reduction. She sets a couple of needed parameters. The space reduction process kicks in and a couple of hours later they have a lot more free space on the storage server again.

Phillip sets up the server, installs the needed packages and logs in to Cockpit to set up the disk where he wants to host the VMs. He creates a Volume and in the process gets offered to optimize the data, he decides to go with that.
He then uploads his all the needed images and he can see that he’s saving quite a lot of space.

## Prior Art
 * Windows Server 2016 [Video](https://www.youtube.com/watch?v=__379cmmVOo) [Article](https://blogs.technet.microsoft.com/filecab/2012/05/20/introduction-to-data-deduplication-in-windows-server-2012/)

## Wireframes

## Feedback