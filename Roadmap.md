This is the road map of Cockpit.  It is quite volatile, but we try to update it weekly.

The last update was on 2014-11-18.

# Next four weeks

- [Multi-server dashboard makeover](https://github.com/cockpit-project/cockpit/pull/1467)

- Modular architecture.  We want to load UI code from the machines that run the agent, so that it can be tailored to the OS of the machine.

- Filesystem access in cockpit-bridge, including file and directory monitoring.

- [Patternfly update](https://github.com/cockpit-project/cockpit/issues/788).

- Cross-OS API for long term monitoring of resources and important events.

- [Website updates](https://github.com/cockpit-project/cockpit-project.github.io/issues)

# Next four months

- Atomic.  We want to support [Atomic OS Updates](https://github.com/cockpit-project/cockpit/wiki/Atomic:-OSTree-Update), [Docker Storage Configuration](https://github.com/cockpit-project/cockpit/wiki/Atomic:-Docker-Storage), and [Container Resource Control](https://github.com/cockpit-project/cockpit/wiki/Atomic:-Resource-Controls).

# Later

- OS Updates. Get notifications that updates are available and be able to update the system. Some design overlap with [Atomic OS Updates](https://github.com/cockpit-project/cockpit/wiki/Atomic:-OSTree-Update)

- Manage scheduled tasks in a cron like manner with systemd timers [Issue 1297](https://github.com/cockpit-project/cockpit/issues/1297).

- Firewall support. Ability to control what ports are open and what ports are closed for traffic [Issue 1094](https://github.com/cockpit-project/cockpit/issues/1094).

- Ability to mount remote storage, from a NAS(NFS) or a SAN(iSCSI).

- Storage work from Leslie and Ju

- [Storage redesign](Storage).

- Server Roles.  A Fedora Server installation can assume various roles, such as "Postgres Database" and "FreeIPA domain controller".  Cockpit should be the UI for deploying roles and keeping them up-to-date. 
