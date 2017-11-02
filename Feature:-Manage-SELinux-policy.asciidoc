== Notes

== Stories

*Phillip J Fry* is a junior sysadmin. He's pretty new at the job, and kind of exaggerated his sysadmin skills at the job interview. He has a lot to learn about the job still and usually gets assigned various tasks from his manager. His task is to change sshd to listed on port 2222 instead of 22 on a system with SELinux in enforcing mode.

== Workflows

*Phillip* logs in to the server with cockpit

== Prior art

Command line utility `semanage` and `sepolicy gui`.

== Wireframes

== Feedback

== Stories

*Phillip J Fry* is a junior sysadmin. He's pretty new at the job, and kind of exaggerated his sysadmin skills at the job interview. He has a lot to learn about the job still and usually gets assigned various tasks from his manager. His task is to change  > sshd to listed on port 2222 instead of 22 on a system with SELinux in enforcing mode.


== Workflows

*Phillip* logs in to the server with cockpit, opens SELinux tab where he can add a port mapping.

== Prior art

https://docs-old.fedoraproject.org/en-US/Fedora/25/html/SELinux_Users_and_Administrators_Guide/sect-Security-Enhanced_Linux-Working_with_SELinux-Booleans.html[Booleans]

https://docs-old.fedoraproject.org/en-US/Fedora/25/html/SELinux_Users_and_Administrators_Guide/sect-Security-Enhanced_Linux-Working_with_SELinux-SELinux_Contexts_Labeling_Files.html[Labeling Files]

https://docs-old.fedoraproject.org/en-US/Fedora/25/html/SELinux_Users_and_Administrators_Guide/sect-Security-Enhanced_Linux-Confining_Users-Confining_Existing_Linux_Users_semanage_login.html[Confining Existing Linux Users: semanage login]

All usecases have similar workflow like the one for setting port mapping bellow:

=== Command line utility `semanage`

    ^_^ semanage port -l | grep ssh
    ssh_port_t                     tcp      22
    
    ^_^ semanage port -a -t ssh_port_t -p tcp 2222
    
    ^_^ semanage port -l | grep ssh
    ssh_port_t                     tcp      2222, 22

=== GUI utility `system-config-selinux`.

Image: https://plautrba.fedorapeople.org/cockpit/Feature-Manage-SELinux-policy/system-config-selinux-port.png

Image: https://plautrba.fedorapeople.org/cockpit/Feature-Manage-SELinux-policy/system-config-selinux-login.png

== Wireframes

== Feedback
