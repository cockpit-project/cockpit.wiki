Managing Docker storage is an important feature for Atomic.

### Notes:

 * We want sane best practice and tools
   * https://trello.com/c/sBJogVoU/27-new-partitioning-defaults-for-atomic
   * http://www.projectatomic.io/docs/docker-storage-recommendation/
    * "it is not recommended to use Atomic Host before attaching an external volume"
 * Do you need to restart all over if you setup storage wrong?
 * Atomic needs better partitioning defaults
 * Perhaps by default use a VG which we can add volumes too?
   * Can we remove volumes from a VG?
 * How do we manage Docker data volumes?
 * http://docs.docker.com/userguide/dockervolumes/

**Tasks:**
* Grow var/lib/docker quota :boom:
* Create storage pool :boom:
* Detach storage permanently :boom:
* Allocate storage from pool :boom:
* Detach storage for re-use :boom:
* [Container quotas](https://github.com/cockpit-project/cockpit/wiki/Atomic:-Resource-Controls)
* Monitor storage utilization :boom:

### Stories:

Need to build the user stories and workflows that will drive design.

**User stories:**

Robert works at a small IT shop. For one reason or another, he got tossed the sysadmin hat at the company.
They have a server running Atomic, acting as a samba file server (perhaps running this https://registry.hub.docker.com/u/svendowideit/samba/). If the container is running short on space, he needs to know sooner than later and allocate more storage, possibly from a second disk.

Sarah works at a company where they have a machine running Atomic and 5 main services served by containers. The server has 4 disks set up in a pool. The five main services are: Database server, AD server, Print server, Web server, Owncloud. There have been complains that the database data transfer is not fast enough. Sarah identified the bottleneck is not in the network, but in the spinning hard drive. She therefore wants to add a SSD disk to the machine and use that as the storage for the database container instead.

David is a freelance web developer. He's using docker a lot under Atomic to develop different websites for his customers. [The default size of 8.5Gb](http://www.projectatomic.io/docs/docker-storage-recommendation/) is getting way too small for him. His hard drive has the space, but he needs to allocate it to Atomic.

**Workflows::**

