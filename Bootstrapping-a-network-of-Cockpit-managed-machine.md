### Terms

"Managing server": Any machine running cockpit-ws and cockpit-agent.
                   A managing server manages itself and zero or
                   more "managed systems".

"Managed system": Any machine running cockpit-agent that is to be
                  managed by one or more external managing servers.

Note: It may be that the managing and managed server are the same server. It is almost always the case that the managed server itself is able to be a managing server. ie: cockpit does not present a different experience between the two in it's default experience.

### Requirements

A managing server must

 - have the "cockpit" package
 - have a valid certificate for HTTPS
 - have the Cockpit TCP port open
 - know the SSH host keys of all its managed systems

A managed system must

 - have the "cockpit" package
 - have the SSH port open
 - allow login of certain users with the same credentials as the managing server.

A managed system may benefit from
 - being able to retrieve packages from RHN/RHUI/Satellite/yum repo
 - being registered in a FreeIPA/RHIdM domain for SSH key management/server certificate dispatch
 - being registered in a Red Hat Satellite to offer Cockpit from Satellite (wish list)

Q: what about other centralized authentication means?

### Approach

We will have a utility to setup a managing server.  Setting up a
managed system must work from within Cockpit with the default OS
installation, which we might need to tweak.

### Implementation

Setup of a managing server:

 - A certificate is acquired by either joining a domain, by letting
   people import it explicitly, or by generating a self-signed one.

 - The "cockpit" package is installed.

 - The firewall is configured.

Setup of a managed system from within Cockpit:

 - Ask for "setup credentials".  Options might be "use my current
   credentials" which would use the user / password from the cookie
   and asking for a dedicated user / password.

 - Cockpit logs in once with the setup credentials to install the
   "cockpit" package, if necessary, with some reasonably nice UI.

 - Cockpit logs in again with the setup credentials and runs
   cockpit-session/cockpit-agent as usual.

 - Cockpit offers to join the managed system to a domain.

 - Cockpit offers to create missing users on the managed system.  All
   users on the managing server that are part of one of the Cockpit
   role groups are considered.

If any of this fails, the machine is still added to the list managed
systems.  The user can activate the setup procedure again from the
machine menu.

### Work items

 - D-Bus websocket with arbitrary credentials

   We should be able to open multiple websockets with different
   credentials.  Thus the credentials should somehow be included in
   the weboscket connection request.

 - Managed system groups

   A authenticated user can manage a number of "managed system
   groups", both system-wide groups and user-specific groups.

   These groups are exposed and managed as D-Bus objects, which gives
   us notification, access control, etc in the usual way.

   The groups are on the D-Bus connection corresponding to the
   managing server.  Thus, we will always have a connection to the
   managing server, even if that server is not itself currently
   being managed.

   The login dance is reverted to its old pattern: To login to
   Cockpit, we try to open a websocket to the managing server.  If
   it succeeds, we get the configuration via D-Bus from that
   websocket.

   If the managing server happens to be in the current group of
   managed systems, we just use the existing websocket.

 - SSH hostkeys

   We need to be able to check and store SSH hostkeys, much like the
   ssh command line utility.

 - Package installation via raw SSH

   Without using any websocket stuff, we should be able to SSH to a
   machine, run "yum ..." there, and somehow nicely present the
   progress and outcome.

   We might spice up the existing rescue terminal to stream the output
   of a command.

 - User synchronization

   We should be able to export information about a user as a single
   value (dict) and be able to create a new, identical user from it on
   a different machine.  The information should include the avatar.

 - Setup wizard

   We need to pull all this together in a single "Setup" operation.

 - Setup script for managing servers.

 - OpenSLP discovery

   Find machines via OpenSLP.

 - OpenSLP advertisement

   A default Fedora installation advertises itself via OpenSLP.
