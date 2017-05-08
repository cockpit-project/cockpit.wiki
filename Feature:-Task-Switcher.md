# Unified sidebar navigation (AKA: "Task Switcher")

## Summary

Trello: https://trello.com/c/USdh7XOu/458-design-task-switcher

_Note: Task killing and host switching functionality have been split out. Please see [Feature: Task Killer](https://github.com/cockpit-project/cockpit/wiki/Feature:-Task-Killer) & [Feature: Host Switcher](https://github.com/cockpit-project/cockpit/wiki/Feature:-Host-switcher)._

## Related issues

- Unify Cockpit UI across Hosts, Dashboard, Cluster, Image Registry
- https://trello.com/c/QAE5kvud/279-atomic-rework-cluster-navigation
- [#5741: Dashboard not an obvious button](https://github.com/cockpit-project/cockpit/issues/5741)
- [#5506: unified menu style?](https://github.com/cockpit-project/cockpit/issues/5506)
- Questions about adding icons to the sidebar:
  - Should icons even be added?
  - Which items get icons?
  - Third-party extendability: Should these have icons?
- Where do tools go?
  - There are certain tools used for an individual machine (terminal, for example)
  - Some tools are debug and/or developer-only; perhaps this should be split out
- Navigation order (especially for host-related items)
  - Sorted by importance & interactivity (logs go last, as they aren't often urgent and do not manipulate anything on a machine, for example)

## Current structure

Hierarchy as a tree:

- Dashboard
- Hosts
  - System
  - Services
  - Containers
  - Logs
  - Storage
  - Networking
  - Virtual Machines
  - Tools (System-specific / Administration)
- Cluster
  - …
- Image Registry (Overview)
  - Images
  - Projects
- Tools (Global / Development / Debugging)


## Suggestions

- Unified navigation
  - makes it more predictable to find different parts of Cockpit (see [#5741](https://github.com/cockpit-project/cockpit/issues/5741))
  - location:
    - all in the sidebar?
    - menus across the top?
- Only show top-level navigation and sub-navigation of current active area
- Icons only belong in the top-level navigation

## Initial sketches

_Note: These were drawn by both Andreas & Garrett while discussing things in Brno, directly after DevConf.cz 2017. They were to explore various ideas and are not intended as actual wireframes or mockups._

Sketches @ https://github.com/cockpit-project/cockpit-design/tree/master/task-switcher/sketches

### Short-circuit for 1 machine

- Don't show the dashboard by default when there's only 1 machine.
- Show the dashboard by default when there's >= 2 machines.

![Dashboard and short circuit sketch](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/task-switcher/sketches/dashboard-and-short-circuit.png)

### Host switcher in the header

![header with a host switcher sketch](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/task-switcher/sketches/host-switch-header.png)

### Host search + Dashboard

The idea is to have a filterable list of hosts, with a dashboard link in a fixed position (such as first or last) as a "meta-host". It would be one method of treating the dashboard as a special host.

![host search + dashboard sketch](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/task-switcher/sketches/quick-host-browser-with-search.png)

### Full sidebar on the right side

Here's an idea where Andreas & Garrett talked about how the sidebar could be on the very right, with the topbar only overlapping the top.

![full sidebar](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/task-switcher/sketches/sidebar-tall.png)

## Mockups

_**Note**: The visual design of these mockups is a WIP. Also, for the time being the server icon is just a placeholder. The individual icons would each have their own symbolic-style icons. Icons in subsections, such as "System", "Services", "Containers", and so on…) would still intentionally lack icons, however._

### Host is selected (specifically: containers)

There is a dropdown on the host for quickly jumping to a new machine. The dropdown would have a search (see sketch above). In this mockup iteration, the machine color is integrated into the dropdown (and machine colors would also be visible in the dropdown).

[![Unified sidebar: host](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-host.png)](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-host.png)

### Host switcher

To the right of the computer name is a dropdown button. In these mockups, it is colored to the computer's color. When clicking on it, a host switcher popover is displayed, with a filter box focused. Under the filter box is a list of available hosts and then a link to the dashboard, where one may add additional or remove existing hosts.

(These two mockups are based on the [host switcher sketch (see above)](#host-search--dashboard) Garrett & Andreas did during the DevConf.cz Cockpit hackfest.)

|Few hosts|Many hosts|
|---|---|
|[![Host switcher: few](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-host-switcher-few.png)](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-host-switcher-few.png)|[![Host switcher: few](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-host-switcher-many.png)](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-host-switcher-many.png)|
|The popover is anchored to the host switching button. Clicking on the Dashboard link at the bottom of the popover activates the dashboard.|There's a vertical limit to the popover and any additional hosts scroll off the bottom due to an `overflow-y: auto` CSS attribute.|

For more details on the host switcher, [please look at the more detailed Feature: Host Switcher page](https://github.com/cockpit-project/cockpit/wiki/Feature:-Host-switcher).

### Image registry is selected (specifically: projects)

Image registry overview is integrated into the "Image Registry" label in this iteration of the mockups.
(An alternate approach would be to not merge the navigation, but to have it be selected by default. We would probably want to test to see which is the best approach.)

[![Unified sidebar: registry](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-registry.png)](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-registry.png)

### Standalone

Simply removing the rest of the main navigation items looks like this:

[![Standalone: Image registry](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-registry-standalone.png)](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-registry-standalone.png)

Here's what it looks like when there's only host as an option:

[![Standalone: Host](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-standalone-host.png)](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-standalone-host.png)

#### Promoted navigation

As some of the things in the above screenshot are not entirely ideal, one idea is to promote the sub-items to top-level.

[![Standalone: Icons, Overview](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-registry-standalone-icons-overview.png)](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-registry-standalone-icons-overview.png)

[![Standalone: Icons, Images](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-registry-standalone-icons-images.png)](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-registry-standalone-icons-images.png)

#### Alternate standalone

When Cockpit only has the host view (and no dashboard main nav item), it could be possible to have an alternate styled sidebar (via a CSS class) so that the background highlight of the host item matches that of the sidebar background.

[![Standalone: Host, background color adjusted](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-standalone-host-bgcolor.png)](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-standalone-host-bgcolor.png)

## Existing examples of navigation

- Current Cockpit-related screenshots
- Patternfly examples
- (Perhaps other things like Android sidebar nav)

## Feedback

[Alt design](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/navigation/sidebar/unified/unified-sidebar-pages.png)