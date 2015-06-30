## Notes
Restructuring and enhancing the journal with things such as service chooser and searching.

 * If messages from more than one host are present, there needs to be a column for the host
 * Filtering happens on two levels:
  * server-side (via ``journalctl``): filter box should suggest possible tags/fields and reduce list as user types
  * browser-side: wildcard matching (only rudimentary support in ``journalctl`` and not in older versions)
 * What happens when new messages arrive?
  * How do you keep your place in the list to keep reading? Suggestion: hovered items appear to remain stationary, they serve as anchors if content moves. A hard focus via clicking would be significantly slower and a click to open details is more in line with expected ui behavior. 

**Robert Paulson** is a sysadmin at a small IT company. For one reason or another, he got tossed the sysadmin hat at the company. They have 3 servers, one as a file server, one as their build server and one for the company website. The file server shares both over NFS and SMB, since their developers are on Linux workstations and the executives run Windows. One afternoon the executives complain that "they can't get to the files" while none of the developers have any complaints.

**Sarah**

## Workflows
 * **Robert** opens journal in Cockpit
 * Sees a failure notification
 * Expands the view to also show messages from the other two servers
 * Follows the timeline of events back to a job on the build server
 * Filters by the culpable service on the build machine
 * Realizes that a resource intensive test caused the network failures

## Wireframes
![Mockup](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/journal/journal-v3.png)
## Prior art
 * journalctl
 * 

## Related github issues
 * [#1535 filter box for the journal](https://github.com/cockpit-project/cockpit/issues/1535)
 * [#1378 rework the journal layout](https://github.com/cockpit-project/cockpit/issues/1378)

## Feedback