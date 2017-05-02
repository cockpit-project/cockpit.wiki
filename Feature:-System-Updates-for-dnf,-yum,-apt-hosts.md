Summary
-------
Cockpit provides a "Software Updates" page for Atomic/OSTree. Extend it for "classic" yum/dnf/apt based operating systems: Show available changes, provide button for applying outstanding updates, and allow the user to enable automatic updates.

Stories
-------
* Roy administrates his company's mail server. He normally applies updates once a week, but today he reads on IT news about an urgent Postfix security issue. In Cockpit's "Software Updates" he sees that there is a Postfix update available referring to that CVE, so he sends out an announcement about a short planned downtime, clicks the "Apply updates now" button, reboots the server, and verifies that the mail server comes back online.

* Moss administers her manager Jen's laptop, which she shuts down every evening and starts in the morning. On Cockpit's "Software Updates" page he enables automatic installation of updates, so that he does not need to do routine maintenance any more. Every few months a LibreOffice update confuses Jen, but he is still available to explain the changes to her.

Scope
-----
Operating systems supported by Cockpit have some standard mechanism to manually or automatically apply updates and describe the changes in available updates. They usuall allow some configurability, such as whether to only download or to actually apply updates automatically, whether to apply them during runtime or shutdown, and the interval at which this happens. Cockpit should just provide a simple interface to this existing mechanism and not try and invent any logic of its own. It should only support the most common use cases and its UI and complexity should be comparable to the existing "Software Updates" page for OSTree.

Phase 1 provides showing the availability of updates, describing them to the extent possible, and provide a button to apply them, together with a live logtail of the update output. This can be quite complex and packages often show custom error messages, so Cockpit should not try and interpret them, but just show the output verbatim.

Phase 2 provides a simple check box to enable daily automatic updates, *(to be discussed, check if all backends support this)* possibly with a choice between applying them during runtime (default) or at shutdown.

Cockpit's currently supported operating systems use one out of four package managers for which this needs to be implemented: dnf (Fedora), yum (Centos/RHEL 7), apt (Debian/Ubuntu), and ostree (Atomic).


OS interfaces: View changes and manual application
--------------------------------------------------

#### dnf:

#### yum:

#### apt:

#### ostree:

Already implemented

OS interfaces: Automatic application
------------------------------------

#### dnf:

#### yum:

#### apt:

#### ostree:

UI Design
---------
