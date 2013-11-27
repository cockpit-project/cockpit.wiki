### Introduction

Cockpit consists of roughly two parts: the interface and the agent.
The interface is a web application running in a browser.  The agent is
a daemon accessed by the interface, via SSH or locally.

In a Cockpit managed network of machines, any machine can normally
provide the interface and any machine can normally access the agent on
any other machine.

Access to the interface can be restricted by closing its TCP port or
stopping the cockpit-ws service, but this has to be done explicitly.
Access to the agent is managed via users and their permissions.

A Cockpit network is heterogenous and ad-hoc, but things get easier
the more homogenous it actually is.  For example, Cockpit doesn't
insist that the same users exist on all systems with the same
password, but if it does, the user only has to login once to manage
all the machines.

There is no central database with configuration information about the
network as a whole.  For example, users are able to sort machines into
arbitrary groups and a machine remembers itself to which group it
belongs.

Cockpit can automatically discover these distributed configuration
bits, but if a machine disappears from the network, so does its
configuration.

### Requirements

To provide the interface, a machine must

 - have the "cockpit" package
 - have a valid certificate for HTTPS
 - have the Cockpit TCP port open

To provide access to the agent, a machine must

 - have the "cockpit" package
 - have the SSH port open

A machine may benefit from

 - being able to retrieve packages from RHN/RHUI/Satellite/yum repo
 - being registered in a FreeIPA/RHIdM domain for SSH key management/server certificate dispatch
 - being registered in a Red Hat Satellite to offer Cockpit from Satellite (wish list)
 - advertise its existence and configuration via OpenSLP

Q: what about other centralized authentication means?

### Approach

We will have a command-line utility to install and configure Cockpit
on the first machine in a network.  Installing and configuring Cockpit
on a second machine must work from within Cockpit with the default OS
installation on the second machine, by running the script via SSH.

After installing and configuring Cockpit itself, the machines should
go through an "Initial Setup" to improve the management experience.
This isn't addressed here, however.

Machines are discovered via OpenSLP.  The dashboard is constructed
from this discovered information.  For now, we only have a single
"default" group and Cockpit just tries to connect to the agent on all
listed machines.

The user can explicitly add a machine to the default group by giving
its IP address or DNS name or picking it from a list of discovered
machines.  This will install and configure Cockpit on that machine
over SSH.

The user can specify the credentials to use for connecting to the
agent.  We don't require synchronized users here, but we might do that
later once Initial Setup takes care of setting up SSO.

### Implementation

Installing and configuring Cockpit with the script:

 - A certificate is acquired by either joining a domain, by letting
   people import it explicitly, or by generating a self-signed one.

 - The "cockpit" package is installed.

 - The firewall is configured.

 - OpenSLP is configured to put the machine into the given groups.

Setup of a machine from within Cockpit:

 - Ask for "setup credentials".  Options might be "use my current
   credentials" which would use the user / password from the cookie
   and asking for a dedicated user / password.

 - Cockpit logs in once with the setup credentials to run the install
   and configure script, without joining the machine to a domain and
   without setting it up as a interface server.  (The Initial Setup
   will turn it into a interface server, if desired.)

 - If successfull, the machine automatically appears on the dashboard
   and Cockpit tries to connect to the agent, using the setup
   credentials.

### Work items

 - OpenSLP discovery

   Find machines and their properties via OpenSLP, exposing the result
   on D-Bus.

   We will always have a connection to the machine serving the
   interface, even if it is not itself currently being managed.

   The login dance is reverted to its old pattern: To login to
   Cockpit, we try to open a websocket to "localhost".  If it
   succeeds, we get the configuration via D-Bus from that websocket.

   We store historical OpenSLP data (permanently on disk), so that we
   are able to detect that a machine has disappeared.

 - D-Bus websocket with arbitrary credentials

   We should be able to open multiple websockets with different
   credentials.  Thus the credentials should somehow be included in
   the weboscket connection request, probably as a cookie.

 - SSH hostkeys

   We need to be able to check and store SSH hostkeys, much like the
   ssh command line utility.

 - Script execution via raw SSH

   Without using any websocket stuff, we should be able to SSH to a
   machine, run our script there, and somehow nicely present the
   progress and outcome.

   We might spice up the existing rescue terminal to stream the output
   of a command.

 - Script for installation and configuration of Cockpit.
