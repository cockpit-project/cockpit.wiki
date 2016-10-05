## Scope

## Notes
 * [Using Docker on Red Hat Enterprise Linux 7](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/7.0_Release_Notes/sect-Red_Hat_Enterprise_Linux-7.0_Release_Notes-Linux_Containers_with_Docker_Format-Using_Docker.html)
 * [How can I subscribe to the new Extras channel/repo?](https://access.redhat.com/solutions/912213)
 * [OpenStack Platform 7 installation](https://access.redhat.com/documentation/en/red-hat-enterprise-linux-openstack-platform/7/paged/installation-reference/chapter-1-introduction)
 * [Installing JBoss EAP 7 on RHEL using RPMs](http://developers.redhat.com/blog/2016/07/11/installing-jboss-eap-7-on-rhel-using-rpms/)
 * How do we handle gpgcheck keys?
 * What about custom repos, such as [EPEL](https://access.redhat.com/solutions/3358)? Out of scope for now?
 * [Software installation Feature page](https://github.com/cockpit-project/cockpit/wiki/Feature:-OS-Package-Installation-and-Updates)

## User Stories

**Sarah Manning** is a developer, but got tossed the "sysadmin hat" at the 20 people IT company she works at. She's fairly new to RHEL, coming from a Windows Server background. She wants to install Docker on one of the servers at their office, as she wants to migrate some of the services on the server from traditional packages to containers.

**Phillip J Fry** is a fairly junior sysadmin who's been tasked with installing RHEL Openstack Platform on a RHEL system.

**John** is a sysadmin who enjoys trying out new technologies. He tried out Docker on his server, but came to the conclusion that it's not ready for his production cases yet.

## Workflows
**Sarah** logs in to the server with Cockpit. She figures out (TODO: how?) that Docker is only in the Extras repositories. She enables that repository and proceeds to install the Docker packages (TODO: how? via the CLI for now?). She then start the service, makes sure it works correctly by testing with a simple test container, and it works! She can now get on with the task of get the services running as containers.

**Phillip** is doing this installation for the first time ever, so he follows along with the documentation with great care.
Following the documentation he subscribes the system to the "Red Hat Enterprise Linux OpenStack Platform", then he enables 3 repositories and disable all other repositories (TODO: How?  Through yum-config-manager? Some other tool?).
He then does a system update, reboots the system and moves on with the installation and configuration of the need packages (TODO: is he doing the installation of the packages via the CLI for now?).

**John** uninstalls the docker packages. Later, when looking at the list of repositories, he notices that he actually doesn't use anything from Extras.
He wants as few surprises as possible, so he wants to avoid the case that something gets accidentally pulled in from that repository. He therefore disables the Extras repository for now.

## Wireframes

## Prior art
 * [Subscription Manager GUI](https://rhdevelopers.files.wordpress.com/2016/06/screen-shot-2016-06-21-at-4-05-07-pm.png)

## Feedback