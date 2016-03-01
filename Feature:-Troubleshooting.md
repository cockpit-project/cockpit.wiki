## Scope
Overview and workflow of high-level issues in Cockpit.
Type of issues:
 * [SELinux Errors](https://github.com/cockpit-project/cockpit/wiki/Feature:-SELinux-Troubleshooting)
 * [Container Image Scanning](https://trello.com/c/sE5cjZ6C/217-container-image-scanning)
 * Storage errors
  * Degenerated RAID
  * S.M.A.R.T Errors about failing disks.
  * Low disk space
  * Disks with multiple device files but no multipath device

## Stories

**Sarah Manning** is a part-time sysadmin at an IT startup, spending the other half of her work as a backend developer on the company's upcoming product. Making sure the companies servers secure is very important to her. They run two atomic servers in their infrastructure. One is a development server, and the other one a production server.

**Phillip J Fry** is a junior sysadmin at a medium-sized company. They have 3 file servers called Juniper, Redwood and Pine, with five disks on each machine set up as RAID6. Phillip logs in to check that everything is all right. It seems it is not. There is a storage error on Juniper.


**Robert Paulson** is a developer at a small IT company with 20 employees. For one reason or another, he got tossed the sysadmin hat at the company. They have one build server that he gets to take care off.

## Workflows

**Sarah** logs in to the dashboard. She identifies that both servers has containers that are detected as unsafe by the container security scan. She decides to focus on the production server first and deals with that.
After she's done with the production server, she moves on to deal with the development server.

**Phillip** goes to the multi-server dashboard and sees a message that says that the server Juniper has a storage error. He clicks the notification and learns that one disk has failed and that the RAID is currently degenerated.
He identifies the disk. Takes a new one from the shelf where they keep the extra disks. Takes out the old disk and pops in the new one. Everything is now well.

**Robert**
Robert logs in to the server for the first time in a while. He gets SELinux errors and a container error.
He looks at the container error. It's an old image they don't use any more, so he deletes it. He then moves on to the SELinux error. It seems it was due to a misconfiguration in one of their apps, so he fixes that.

## Wireframes

![Troubleshooting flow](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/troubleshooting/error-flow.png)

![Troubleshooting](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/troubleshooting/troubleshooting.png)


## Prior art
 * [Windows server 2012](http://social.technet.microsoft.com/wiki/contents/articles/13443.windows-server-2012-server-manager-troubleshooting-guide-part-i-overview.aspx)
 * [Oracle Enterprise manager](http://www.bluemedora.com/blog/oracle-em-plug-in-for-vmware-fp1-deep-dive-part-1-the-20000-foot-view-of-vsphere/)
 * [vSphere web client](https://www.youtube.com/watch?v=jmNHjcL5668)
 * [vSphere thick client](http://www.virtualizationadmin.com/articles-tutorials/vmware-esx-and-vsphere-articles/general/5-things-need-know-about-vmware-vsphere-alarms.html)

## Feedback