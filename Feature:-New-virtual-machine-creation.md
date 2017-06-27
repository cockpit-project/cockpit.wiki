**Phillip J Fry** is a junior sysadmin. He's pretty new at the job, and kind of exaggerated his sysadmin skills at the job interview. He has a lot to learn about the job still and usually gets assigned various tasks from his manager. Today he has been asked by his boss to set up a new virtual machine on their server for running a Jenkins instance on.
The OS needs to be Fedora Server 25.

**Leila Wish** is a software developer. She's been at his current employer for about 10 years. They are running a couple of servers for development purposes, and somehow it because Leila's job to take care of those.
She wants to set up a Wordpress in one VM, but set up the database in another VM, so that they are isolated from each other.

**Ray Arnold** administer a bunch of machines for his company, mostly Linux boxes. They are running oVirt Manager on the cluster. He needs to install Windows Server 2016 in a specific VM in order to run a specific service they need (what is this service?!).


### Workflows
**Phillip** logs in to Cockpit and goes to the Virtual Machine section. He Choose to create a new machine.
In another tab he opens getfedora.org/server. He copies the url from that website, and paste it in to the VM creation UI of Cockpit.

He sets the parameters for Memory, CPU and Storage. He decides to create a fresh storage and sets it to take a maximum of 10 GB.
Once it's set up, he installs it via the console, installs Jenkins on it and make sure things work properly.

**Robert** sets them up by reusing a base RHEL disk image they have.
In order for them to talk to each other, he needs to set up bridge networking.
He sets everything up, install the wordpress and the mysql database on their respective VMs, and then moves on with configuring the Wordpress instance.