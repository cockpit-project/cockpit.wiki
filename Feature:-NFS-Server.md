## Notes
 * [Trello card](https://trello.com/c/00TuMHlI/414-design-nfs-server-configuration)
 * [Specification](https://docs.google.com/document/d/1jLyKsECdHdlKltmHGgf_-iOKj-hj4Qjbh5Zgm7a-eMc/edit)
 * [Fedora Administration Guide](https://fedoraproject.org/wiki/Administration_Guide_Draft/NFS)
 * [Network World NFS Guide](https://www.server-world.info/en/note?os=Fedora_21&p=nfs)
 * [Fedora meeting 2016-12-06](https://meetbot.fedoraproject.org/fedora-meeting-1/2016-12-06/server_working_group_weekly_meeting_(2016-12-06).2016-12-06-21.01.log.html)
 * [Red Hat Labs NFS Helper](https://access.redhat.com/labs/nfshelper)
 * [NFS Video tutorial](https://youtu.be/vYj-zE8-1hU)
 * For implementation step 2 only: [NFS home folder](http://serverfault.com/questions/19323/is-it-feasible-to-have-home-folder-hosted-with-nfs), [Kerberos integration](https://www.certdepot.net/rhel7-use-kerberos-control-access-nfs-network-shares/)

## Stories

Phillip J Fry is a junior sysadmin. He's been tasked with setting up file shares on one of his employers server, so the people working at the office can share files between each other. They have three departments. Engineering, Sales and Support. Each of those needs a separate share to write to, but everyone in the company needs to be able to read all files from all shares. They will also need a company-wide share that everyone has read access to.
They are running a domain server where all accounts are stored centrally.

Every once i a while they have customers and consultants visiting the company office, and connecting to their network, so Phillip wants to make sure only the employees have access to the file shares.

Some months later, as part of a big project, a cross-disipline group consisting of employees from both engineering, sales and support is formed. They will need their own file share, so they ask Phillip to create this for them.

The project runs for a couple of months, but is eventually cancelled. The share is no longer needed, so Phillip wants to reclaim that disk space.

## Workflows

Phillip logs in to the domain server and sets up groups for the different departments and the individual users in those groups. He adds the server he wants to use for the NFS storage to Services. Same with all the affected clients.

After that, he logs in to Cockpit and creates the folders "/storage/engineering", "/storage/sales" and "/storage/support". He sets the engineering group to be able to read and write the share Engineering and the two other groups to read only. He then does the same with the other two groups.
He also creates a folder called "/storage/everyone" and sets read and write access to all three groups.

For the big project, he adds the individual members, and sets read and write for those.
When the project is done, he removes the individual share and deletes the folder.

## Wireframes
[![](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/roles/nfs-server.png)](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/roles/nfs-server.png)

## Prior art
 * [system-config-nfs](https://www.centos.org/docs/5/html/Deployment_Guide-en-US/s1-nfs-server-export.html)
 * [MacOS file sharing](https://support.apple.com/en-us/HT204445)
 * [MacOS Server Yosemite](https://www.youtube.com/watch?v=mhf1ZN5qguM)
 * [Nextcloud file sharing](https://doc.owncloud.org/server/9.0/user_manual/files/federated_cloud_sharing.html)
 * [Windows Server 2016 file sharing](https://youtu.be/Tzpoqq_W5ms)
 * [Synology Disk Station NFS Sharing](https://www.synology.com/en-us/knowledgebase/DSM/tutorial/File_Sharing/How_to_access_files_on_Synology_NAS_within_the_local_network_NFS)

## Feedback

### Stephen Gallagher
 * I think we might consider (in the first pass) prompting the user to join a FreeIPA or Active Directory domain using realmd before offering the sharing dialog.
 * Down the road, Cockpit should also offer another tool to help set up and manage a FreeIPA domain (and replicas).