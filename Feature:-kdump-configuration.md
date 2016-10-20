## Scope
**Initial scope:**
 * enable/disable/restart/status of kdump
 * basic configuration options: path, NFS/SSH, adding the compression option would be a nice to have.
 * ability test the config (the echo c > /proc/sysrq-trigger stuff)

**For later:**
 * Ability to reboot the box specifically from this view but only after a change the `crashkernel` is made. maybe a red box or something indicating "this won't change until a reboot occurs" or something - Ben/Charles
 * Output of 'systemctl status kdump' or 'service kdump status' regardless of the state of the configurations - Ben
 * rsaw's (Ryan Sawhill) xsos tool has a great view for kdump configurations from a sosreport (xsos -k <sosreport root directory>), maybe this could be useful inspiration? - Ben/Charles
 * The ability to update `kexec-tools` from this view and restart kdump services - Ben/Charles
 * enablement/disablement of sysctl triggers (maybe some sort of check box list for panic triggers?) - Ben/Charles
 * /etc/kdump.conf configuration changes - Ben/Charles
 * is Crash outside the scope for now? - Andreas
 * is support for "Red Hat Support Tool" to upload issues to Customer Portal part of the scope? - Andreas
 * abrt-vmcore support? - Andreas

## Notes

 * [How to troubleshoot kernel crashes, hangs, or reboots with kdump on Red Hat Enterprise Linux ](https://access.redhat.com/solutions/6038)
 * [Introduction to kdump](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Kernel_Crash_Dump_Guide/chap-introduction-to-kdump.html)
 * [RHEL7 installation guide, kdump configuration](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Installation_Guide/sect-kdump-x86.html)
 * [Uploading kdump dump to Red Hat Support Services](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Kernel_Crash_Dump_Guide/appe-frequently-asked-questions.html)
 * [Crash configuration on CentOS 6](https://youtu.be/-32O78Z-xFE)
 * [kdump questions on Server Fault](http://serverfault.com/search?q=kdump)
 * [how to provide files to Red Hat Support](https://access.redhat.com/solutions/2112)
 * [kdump helper](https://access.redhat.com/labs/kdumphelper/)

## User Stories

 * Robert is a developer who works at a small software company and got tossed the "sysadmin-hat". They have a couple of internal build servers. One of the servers keeps crashing at what seems to be very random times. This is very frustrating for everyone, so Robert wants to figure out what's wrong with it.

## Workflows

**Robert** logs in to the system with Cockpit. He goes to the Crash section. It seems kdump crash dumping is currently turned off, so he turns it off. He sets the dump location to one of their other servers. Then he runs a quick test to ensure that it creates a dump correctly. A week later, the server crashes again. He logs in to the other server and downloads the crash dump from the system to his laptop. He examines the report closer and finds that it's a driver that is the cause of the crash. He disables the driver for now and reports the issue to his OS provider.
They ask him to attach the crash report to an issue. He does this and a couple of days later, they release a fix.
He applies that update to the server and the issue with the crashers are now gone.

## Wireframes
![mockup](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/kdump/kdump-configuration.png)
[Full size](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/kdump/kdump-configuration.png)

## Prior art

 * [ovirt host manager tui](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSFD_hpnyCnAPE0HRfhy2Ji35QliSuMAnF-myzUgf2DrJ7PGdYP)
 * system-config-kdump [screenshot 1](http://4.bp.blogspot.com/-YEfkBWxo6TE/VNel_Qfy9JI/AAAAAAAAD6g/CJufuy-H_Ww/s1600/08-02-2015%2B19-42-12.png) [screenshot 2](http://3.bp.blogspot.com/-DjE2bDait1s/VNemJjjuBaI/AAAAAAAAD6o/fiUm_xyc8c8/s1600/08-02-2015%2B19-42-51.png) [screenshot 3](http://2.bp.blogspot.com/-Ot4akcM_7fE/VNemQLASnII/AAAAAAAAD6w/qmKim03FFGQ/s1600/08-02-2015%2B19-43-46.png) [screenshot 4](http://2.bp.blogspot.com/-MbcliPsS-Xs/VNemYyPwe5I/AAAAAAAAD64/RFz_Hc24pqw/s1600/08-02-2015%2B19-44-12.png)
 * YaST2 [screenshot 1](http://www.dedoimedo.com/images/computers_years/2010_1/kdump-opensuse-allocation.png) [screenshot 2](http://www.dedoimedo.com/images/computers_years/2010_1/crash-kdump-opensuse-target.png)
 * [RHEL 5 Installation](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/5/html/Deployment_Guide/images/kdump-firstboot.png)
 * [Anaconda](http://tuxfixer.com/wp-content/uploads/2016/07/kdump-enablement-configuration.png)
 * [xsos kdump](https://access.redhat.com/sites/default/files/images/xsos-k.png)

## Feedback