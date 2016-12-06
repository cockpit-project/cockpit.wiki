## Notes
 * [Trello card](https://trello.com/c/00TuMHlI/414-design-nfs-server-configuration)
 * [Specification](https://docs.google.com/document/d/1jLyKsECdHdlKltmHGgf_-iOKj-hj4Qjbh5Zgm7a-eMc/edit)
 * [Fedora Administration Guide](https://fedoraproject.org/wiki/Administration_Guide_Draft/NFS)
 * [Network World NFS Guide](https://www.server-world.info/en/note?os=Fedora_21&p=nfs)

## Requirements
 * As an inexperienced admin, I want to be able to share files over the network with my local set of computers so that multiple computers can simultaneously access the files. ✓
 * As an inexperienced admin, I want to be able to secure the files that are shared from unauthorized access so that Russia doesn’t get ahold of them. ✓
 * As an inexperienced admin, I want to be able to create new shares so that I can expand the capacity of the fileserver ✓
 * As an inexperienced admin, I want to be able to remove shares that are no longer required, so that disk space can be reclaimed. ✓

## Stories

Phillip J Fry is a junior sysadmin. He's been tasked with setting up file shares on one of his employers server, so the people working at the office can share files between each other. They have three departments. Engineering, Sales and Support. Each of those needs a separate share to write to, but everyone in the company needs to be able to read all files from all shares. They will also need a company-wide share that everyone has read access to.

Every once i a while they have customers and consultants visiting the company office, and connecting to their network, so Phillip wants to make sure only the employees have access to the file shares.

Some months later, as part of a big project, a cross-disipline group consisting of employees from both engineering, sales and support is formed. They will need their own file share, so they ask Phillip to create this for them.

The project runs for a couple of months, but is eventually cancelled. The share is no longer needed, so Phillip wants to reclaim that disk space.

## Workflows
## Wireframes
## Prior art
 * [system-config-nfs](http://25or6to4.net/unix/system-config-nfs.png)
 * [MacOS file sharing](https://support.apple.com/en-us/HT204445)
 * [MacOS Server Yosemite](https://www.youtube.com/watch?v=mhf1ZN5qguM)
 * [Nextcloud file sharing](https://doc.owncloud.org/server/9.0/user_manual/files/federated_cloud_sharing.html)
 * [Windows Server 2016 file sharing](https://youtu.be/Tzpoqq_W5ms)
 * [Synology Disk Station NFS Sharing](https://www.synology.com/en-us/knowledgebase/DSM/tutorial/File_Sharing/How_to_access_files_on_Synology_NAS_within_the_local_network_NFS)

## Feedback