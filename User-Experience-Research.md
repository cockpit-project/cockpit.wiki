## Past tests

* Software updates - summer 2017
* [NFS Client](https://github.com/cockpit-project/cockpit/wiki/Usability-testing-of-NFSclient) - January 2018 
* [Firewall](https://github.com/cockpit-project/cockpit/wiki/Usability-testing-of-Firewall) - March 2018 
* [Software updates, storage volumes, RAID, bonding, services, domain](https://github.com/cockpit-project/cockpit/wiki/Usability-testing-of-various-functions) - summer 2018 
* [Storage and Firewall](https://github.com/cockpit-project/cockpit/wiki/Usability-testing-of-Firewall-and-Storage) - summer 2019 


## These are some tests that would be good to run in the future

**Services** - With the fixes landing in [10837](https://github.com/cockpit-project/cockpit/pull/11241) and [11241](https://github.com/cockpit-project/cockpit/pull/11241) we need to test if these addresses the issues found in the [Various Tasks study](https://github.com/cockpit-project/cockpit/wiki/Usability-test-General)

**Domains** - Another sore point in the [Various Tasks study](https://github.com/cockpit-project/cockpit/wiki/Usability-test-General) was the flow around domain info and leaving domains. This was addressed in [11096](https://github.com/cockpit-project/cockpit/pull/11096) and released in [Cockpit 187](https://cockpit-project.org/blog/cockpit-187.html), but we would need to run a new test and verify that the new flow performs better.

**Software Update Rollbacks** - Done some updates to the software page in general since the [Various Tasks study](https://github.com/cockpit-project/cockpit/wiki/Usability-test-General) and [new functionality in development for Rollbacks](https://github.com/cockpit-project/cockpit/pull/11201)

**Create VM from image** - New feature landed in master recently with [11206](https://github.com/cockpit-project/cockpit/pull/11206) to provision new VMs using a disk image. Might need the Cloud-init integration to be interesting enough to test?

**SELinux**
* Test success rate in resolving a specific issue.

**Network**
* Test success in setting up a Bridge.
* [Test success in changing from DHCP to manual IP address](https://github.com/cockpit-project/cockpit/pull/5918#issuecomment-418969789).