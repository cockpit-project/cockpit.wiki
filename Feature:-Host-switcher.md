## Notes

_This was split out from [Unified sidebar navigation (AKA: "Task Switcher")](https://github.com/cockpit-project/cockpit/wiki/Feature:-Task-Switcher)._

## Goal

Make it easy to switch between hosts in Cockpit, from few to several hundred of (thousands of?) hosts.

## Non-goals

The host switcher does not:

- Edit hosts
- View detailed status of hosts

...the dashboard is the intended place to view details and edit hosts. (Adding, removing, and renaming hosts from the dashboard will change the lists of hosts across Cockpit, including the switcher, naturally.)

## Persona

**Gaston** manages a small website which consists of 5 machines: two production webservers, a database server, a load balancer, and a staging test environment. While there are not many machines on his network, he'd like to switch between them with ease.

**Xenia** in charge of over 400 servers in a company. Sometimes she needs to reboot machines, install specific packages, or other administrative tasks. Often, a support ticket arrives in her inbox that indicates an issue with a specific host. She wants to be able to quickly jump to a host by its name and control it via Cockpit.

## Design

Clicking on the dropdown button next to the host will show the host switcher popover. When it appears, the search box is focused, making it easy to filter the list. Using arrow keys navigates hosts. (That is: pressing the down arrow will select the top host, and up will select either the host or search entry above the actively selected host.)

Normally, hosts will be able to be selected, but in the case of a host that cannot be contacted, the list would indicate a connection error (as it would not be possible to edit settings on the host).

### Just a few

![Host switcher UI](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/host-switcher/unified-sidebar-host-switcher-few-isolated.png)

### Scaling to many

![Host switcher UI when there are many hosts](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/host-switcher/unified-sidebar-host-switcher-many-isolated.png)