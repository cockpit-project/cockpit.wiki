# Notes
 * [Windows Server Error reporting](https://technet.microsoft.com/en-us/library/cc754364(v=ws.11).aspx#BKMK_enableWER_RMT)

# Stories

Paul Robertson is employee in a small firm selling products. Being known as
'the IT guy' he became a part-time sysadmin. In the firm employees work with
a lot of files. Lately they are often complaining about the ftpd service crashing when
copying files. After recent lost of a rather important files when they got damaged
when copying and the crash happened, Paul's no.1 priority is to solve this issue.

Charles King, a system administrator, wants to add a test server John needs for his job to their Active Directory Domain. Charles logs in to Cockpit on the build server, clicks the 'Join Domain' button, fills in required information and hits return. After a while, "Message recipient disconnected from message bus without
replying" error message appears. Charles tries to sort out the problem so he
looks into the system logs and discovers a message about realmd crash.

Sarah Manning is a sysadmin in company developing software. They have a few
servers. She likes to have everything in a perfect order so she created a apache's CGI
script, that executes a lot of commands for maintaining servers. This script is
called every night. Sometimes she notices in the morning, that error code 500
was returned. There is nothing relevant in apache error log.

# Workflows

Paul takes a look into logs and select filter "problems"(crashes?). He finds an
entry for ftpd and hits button to report this problem. After reporting a [FAF](https://github.com/abrt/faf/#about-faf) and Bugzilla links are returned. In the Bugzilla link he finds information about what 
causes the crash and also a note that a patch was submitted and in the new version
this issue should be fixed. Therefore he informs his colleagues what is the causes
and what not to do to prevent this happening. He keeps the report so he can check
the progress of the patch.

Charles visits the filter with crashes and selects the last crash. He reviews the
data presented and decides to report the problem. He also gets a FAF and Bugzilla
links. In the FAF he notices that the bug was only in one version of realmd. He
also checks the Bugzilla where he finds that the bug was already fixed and new
version is available. Charles then updates John's box and successfully adds the
box to a domain. Since the issue was fixed he deletes the report.

Sarah connects to Cockpit and looks on server on which the CGI script was run.
She notices that some crash happened. Therefore she looks into "Problems"
and finds crash that happened in the time when the script was supposed to be
running. She notices the crashing component was 'git' and the executable was
'git gc'. She knows that this command is in the script. Sarah reports the bug.
When she looks into provided links, she notices that this bug was already
reported but not yet solved. She has two options, downgrade the git or comment
out the 'git gc' command until this issue is fixed.

# Relevant Art
 * GNOME-Abrt [screenshot1](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/relevant-art/abrt-gnome1.png), [screenshot2](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/relevant-art/abrt-gnome2.png), [screenshot3](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/relevant-art/abrt-gnome3.png), [screenshot4](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/relevant-art/abrt-gnome4.png), [screenshot5](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/relevant-art/abrt-gnome5.png)
 * Windows [screenshot1](https://4sysops.com/wp-content/uploads/2010/06/Action_Center_Check_for_Solutions.png), [screenshot2](https://i.stack.imgur.com/lo6fC.png)
 * MacOS [screenshot1](http://cdn.osxdaily.com/wp-content/uploads/2015/04/finder-crash-mac-os-x.jpg), [screenshot2](http://cdn.osxdaily.com/wp-content/uploads/2009/12/disable-crash-reporter.png)
 * [Firefox crash reporter](https://support.mozilla.org/legacyfs/online/sumo-media/gallery/images/2013-07-05-02-40-13-88a20a.png)
 * [Ubuntu Apport](https://wiki.ubuntu.com/Apport#What_does_it_look_like_for_users.3F)

# Wireframes

**Alt 1: As part of Logs**

[[[https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/crashes/crashes-journal.png | height=800px]]](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/crashes/crashes-journal.png)

**Alt 2: As a separate page**
[[[https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/crashes/crashes-single-page.png | height=800px]]](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/crashes/crashes-single-page.png)

# Feedback