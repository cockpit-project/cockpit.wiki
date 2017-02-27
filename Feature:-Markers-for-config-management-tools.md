If config management tools had a common area to leave a bread crumb, we could show users a message that "You system is currently being managed by Ansible, Puppet, Chef, openshfit installer, etc. changes may be reverted." or whatever.

Acceptance criteria:
-Where should the marker go?
-What content is needed (maybe things like timestamp & signature)
-Get input from ansible, puppet, etc to see what the likelihood of adoption will be.

# Stories

George is a junior sysadmin in a small company and uses Cockpit to manage a few servers.  One day, he has to jump into cold water and fix a DNS problem with one of the servers that he has never managed before.  He opens Cockpit on those servers, as he is used to doing, and proceeds to make the necessary changes to the network configuration.  He verifies that this change did indeed fix the problem.

After lunch, the server has developed the same DNS problem as before.  George is puzzled until one of his senior colleagues explains that the server is managed by Ansible and most changes done via Cockpit or on the command line will be reverted by Ansible within 30 minutes.

# Prior Art

- /etc/motd

# Tracking

https://trello.com/c/lPweIUlQ/325-spike-markers-for-config-management-tools

