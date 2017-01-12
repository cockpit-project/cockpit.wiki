## Goal

Allow standard sessions sign-ins to perform privileged actions.

## Notes
 * [Trello card](https://trello.com/c/cPh0gRjz/410-design-prompting-for-passwords-for-unlocking-privileged-operations)

## Stories

[Phillip J. Fry](https://github.com/cockpit-project/cockpit/wiki/Personas#phillip-j-fry) is a junior sysadmin at his company who signs into his servers remotely with a Web browser. Usually, he only checks the status on servers, but once in a while, he needs to do perform tasks that require additional privileges.

Phillip signs into Cockpit, without checking the box to "Reuse my password for privileged tasks", as he's planning on checking the system status quickly. While signed in, he notices a problem with resource usage and, rather than spending hours debugging the problem, decides to reboot the server for a quick fix.

Signing out and signing back in with privileges, especially across several servers, is arduous, so Phillip is happy Cockpit lets him quickly gain rights to reboot the server.

## Workflows

1. Sign in as a standard user
2. Perform an action to escalate privilege
3. Pass credential check (usually in the form of a password prompt)
4. Accomplish system task that requires administrator privileges
5. _(Optional)_ Accomplish additional system tasks
6. _(Optional)_ De-escalate privilege

## Wireframes

**TBD**

## Prior art

### GNOME Settings

![GNOME Settings](https://www.linux.com/sites/lcom/files/joomla/images/stories/41373/fedora-user.jpg)

## Feedback
