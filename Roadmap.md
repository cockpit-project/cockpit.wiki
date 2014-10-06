This is the road map of Cockpit.  It is quite volatile, but we try to update it weekly.

The last update was on 2014-09-30.

# Next four weeks

- Wrapping up the release for Fedora 21.  Check the [Fedora 21 Milestone](https://github.com/cockpit-project/cockpit/milestones/Fedora%2021%20Beta) and the [f21-proposed label](https://github.com/cockpit-project/cockpit/issues?q=is%3Aopen+is%3Aissue+label%3Af21-proposed) for day to day activity.  This is mainly about making Cockpit work nicely for admins in the "wheel" group and fixing bugs discovered during the Fedora Test Day.  It should be wrapped up before 2014-10-14.

- Modular architecture.  We want to load UI code from the machines that run the agent, so that it can be tailored to the OS of the machine.

- Atomic.  To be part of Atomic, we need to find a way to stuff Cockpit into a container.  Also, we want to support [Atomic OS Updates](https://github.com/cockpit-project/cockpit/wiki/Atomic:-OSTree-Update), [Docker Storage Configuration](https://github.com/cockpit-project/cockpit/wiki/Atomic:-Docker-Storage), and [Container Resource Control](https://github.com/cockpit-project/cockpit/wiki/Atomic:-Resource-Controls). 

- [Navigation redesign](Navigation).

- Embedability and embedding.  Other apps should be able to cleanly include parts of Cockpit, and Cockpit might want to include parts of other apps.

# Next four months

- Server Roles.  A Fedora Server installation can assume various roles, such as "Postgres Database" and "FreeIPA domain controller".  Cockpit should be the UI for deploying roles and keeping them up-to-date. 

- [Patternfly update](https://github.com/cockpit-project/cockpit/issues/788).

# Next two years

- OS Updates.

- [Storage redesign](Storage).

- [Cron](https://github.com/cockpit-project/cockpit/issues/1297).

- [Firewall](https://github.com/cockpit-project/cockpit/issues/1094).

