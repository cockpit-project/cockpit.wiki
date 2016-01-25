## Notes
 * There are some cases where additional software needs to be installed in order for a feature to work. The base OS installation might not have shipped a piece of software for example.
This happens in a couple of cases in Cockpit, such as for docker (won't be installed by default in Fedora 24), sosreports, tuned etc. We currently allow for starting of services, but not installing them.
 * There needs to be a distinction between a new package and packages that brings updates, via dependencies. The first case is fairly safe, but the second could have an implication on the running system. There needs to be proper warnings with explanations on what could go wrong when the second happens.
 * Error cases for failures of installation.
 * Number of dependencies before installation
 * Avoid offering from unsigned repos if possible, and just hide those.

## Stories
**Robert** is a developer at a small IT company. He's 52 years old. He's a senior engineer, but got tossed the sysadmin hat at the company. He mostly does engineering, but is also tasked with maintaining the companys build- and fileservers.
He just installed Fedora Server 24 on a new machine and now he wants to go ahead and run some containers. However, docker is not installed in Fedora 24 by default, so he needs to install it somehow.

**Philip** is a junior sysadmin. 23 years old and fairly new on the job.
During his interview with the company he might have over-exaggerated his skills a bit. He's a bit nervous that someone might figure out he's not THAT good of a sysadmin, but so far things have been going well.
Philip wants to add a machine to the company's domain. The systemd doesn't have the realmd packages installed. Installing these over the CLI would be possible, but Philip isn't too familiar with the CLI, so he prefers the graphical tools.

## Workflows
**Robert** logs in to the server. He sees that the docker section is not there (as it was when he did an installation of the previous version). He goes and selects the docker plugin for Cockpit. The system informs him that not only will the packages be installed, but it will bring an update to existing packages on the system and informs him that a reboot is required for things to take full effect.
He goes ahead and installs, gets the process of the operation and when it's done, he reboots the system.

**Philip** logs in to the server and clicks the "Join Domain" button. He gets informed that this will bring in additional software. He goes ahead and is able to successfully join the domain.

## Prior art
[GNOME Codec installation](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/relevant-art/totem-screenshot.png)
[Firefox flash](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/relevant-art/firefox-flash.png)

## Wireframes (work-in-progress)
![mockup](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/software-updates/additional-software.png)

## Feedback