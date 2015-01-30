Outline for a hands on Technical Demo Talk

 * Target Devconf 2015

With each section comes some talking explanation, and then hands on demonstration. We should also save videos of how things work if the demo falls over.

## 1. What is Cockpit

"Cockpit is an interactive browser based Linux admin interface. What does it look like? It looks like this:"

Slide:
 * Intro text?

Preparation:
 * Ensure that a trusted certificate is used
 * TODO: I have this on my laptop, document and generalize

Demo:
 * Log into Cockpit
 * Show the Networking tab
 * Show the server summary tab

## 2. Goals of Cockpit

Preparation:
 * Create eth5 and eth6 bridges:
    # brctl addbr eth5
    # brctl addbr eth6

Slide:
 * Goal 1: Make Linux servers usable by non-expert admins.
 * Goal 2: Make complex Linux features discoverable.

Demo:
 * Show how a non expert can change the host name, and perform mundane task.
 * Show how even an expert (like those in the room) can a Network bond (rather esoteric complex feature).

## 3. Cockpit out of the box

Preparation:
 * Install a Fedora Server 21 VM. Setup static IP address.
   * Create a snapshot while running installer has finished at 'Reboot' button.
 * Stop the cockpit network
    # virsh net-destroy cockpit

Slide:
 * Cockpit runs with zero prior config
 * Cockpit hash zero footprint starts on demand
 * Comes by default, and no excuses not to have it by default

Demo:
 * Show Fedora 21 Server with Cockpit just running after install
   * Run the snapshot you created above
   * Connect to Cockpit at the static IP address
   * Shutdown through Cockpit, showing we are in fact talking to that virtual machine.
 * Show that cockpit isn't running on your machine with
    $ ps -xa | grep cockpit
    ... no cockpit processes
 * Access cockpit on the local machine
    $ ps -xa | grep cockpit
    ... cockpit-ws started up
 * Talk about how it exits when not in use

## 4. Doesn't own server

TODO: Needs a better tag line ^^

Cockpit doesn't store data or make policy decisions on its own. It just exposes the configuration services and state of the actual server.

Slide:
 * Slide showing that Cockpit is just the presentation layer

Demo: 
 * Show that the user account used to log in is a server account
 * Show how the user is authenticated in a real linux session, as if they were SSH'd in

## 5. Cockpit reacts to the server

Demo:
 * Show starting a Docker container, and how that updates the display
 * Access the container terminal and actually do stuff through Cockpit
 * Exit the container by typing exit at the terminal
 * Cockpit knows that it exited.

## 6. How does Cockpit work

Slide:
 * Transport slide

Demo:
 * Show remote server process listing, and how we've SSH'd in there.
 * Show Cockpit bridge transport protocol
 * Show the dependencies of cockpit-bridge are tiny

## 8. Pluggable and Modifiable

Demo:
 * Link stuff into home directory
 * Show editing a page, and changes immediately
 * Create a new component executing a process.
 * Create a new component running a systemd DBus command
 * Create a new component running a docker REST command?

## 9. Embedding Cockpit?

Note: Easy to demo, but perhaps an optional part of talk?