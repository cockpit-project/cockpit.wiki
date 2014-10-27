This is the road map of Cockpit.  It is quite volatile, but we try to update it weekly.

The last update was on 2014-10-27.

# Next four weeks

- Embedability.  Other apps should be able to cleanly include parts of Cockpit.  The foundation is almost done, but only the Terminal can be embedded right now.  The rest will follow as Cockpit is split into more components.

- [Navigation redesign](Navigation).  

- Modular architecture.  We want to load UI code from the machines that run the agent, so that it can be tailored to the OS of the machine.

- [Patternfly update](https://github.com/cockpit-project/cockpit/issues/788).

# Next four months

- Server Roles.  A Fedora Server installation can assume various roles, such as "Postgres Database" and "FreeIPA domain controller".  Cockpit should be the UI for deploying roles and keeping them up-to-date. 

- Atomic.  To be part of Atomic, we need to find a way to stuff Cockpit into a container.  Also, we want to support [Atomic OS Updates](https://github.com/cockpit-project/cockpit/wiki/Atomic:-OSTree-Update), [Docker Storage Configuration](https://github.com/cockpit-project/cockpit/wiki/Atomic:-Docker-Storage), and [Container Resource Control](https://github.com/cockpit-project/cockpit/wiki/Atomic:-Resource-Controls). 

# Next two years

- OS Updates. Get notifications that updates are available and be able to update the system. Some design overlap with [Atomic OS Updates](https://github.com/cockpit-project/cockpit/wiki/Atomic:-OSTree-Update)

- Manage scheduled tasks in a cron like manner with systemd timers [Issue 1297](https://github.com/cockpit-project/cockpit/issues/1297).

- Firewall support. Ability to control what ports are open and what ports are closed for traffic [Issue 1094](https://github.com/cockpit-project/cockpit/issues/1094).

- Ability to mount remote storage, from a NAS(NFS) or a SAN(iSCSI).

- Storage work from Leslie and Ju

- [Storage redesign](Storage).
