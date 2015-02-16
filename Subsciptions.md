Notes
Be able to subscribe a Enterprise machine
* There is currently the CLI subscription-manager and the graphical subscription-manager-gui apps.

**Stories**
User stories, workflow that will drive design.
User stories:
* Sarah is a developer, but got tossed the "sysadmin hat" at the 20 people IT company she works at. They are currently in the process to migrate their 3 servers from Windows 2012 to RHEL. Any connections to the internet needs to go via a proxy.
* Pete works as the sysadmin at a 100 people company. They have been running RHEL for several years, but since downtime for them can get very expensive very fast, they need better support for their systems and hence need to level up their subscriptions from Self-support to Standard.
* Robert is a sysadmin at a energy company. He's in the process of replacing several machines in their park. He's been running RHEL6 on the old servers, but wants to start running RHEL7 on the new ones to take advantage of systemd and Docker. He will need to unsubscribe the old machines and subscribe the new ones.
*Kathy works as a sysadmin consultant for several different customers. At one of her customers she needs to set up a new machine with no connection to the internet. The machine can however talk to the local SAM server.

Workflows:

**Sarah:**
Sarah has bought 3 self-service subscriptions for RHEL. She downloads RHEL Server from the customer portal and installs the machines.
After she's done with the installation of each machine, she reboots that system and fires up her webbrowser on her laptop and launches Cockpit via the https://IPADDRESS:9090
The system detects that it's a new installation and guides her through Initial Setup. As part of this it asks how she wants to connect to the internet (proxy in her case) and offers her to subscribe the machines.
She inputs her Customer Portal ID and password. The system detects one of the subscriptions she bought earlier and she selects that. The system notifies her that the system is now successfully subscribed.
She now lands on the server dashboard and is all set to administer the server.
She then goes on to install the next machines and repeats the steps there.

**Pete:**
After upgrading their subscriptions from Self-Service to Standard
Peter logs into Cockpit on each of the machines and changes the subscription level from Self-service to Standard.

**Robert:**
First he goes through the old machines one by one and unsubscribes them.
When he's done with that, he goes to the Red Hat Customer Portal, goes to [the right section] and makes sure he didn't miss any of them.
After installing RHEL on each new machine, Robert logs into Cockpit, the initial setup is triggered and he selects the a subscription for each.
When installing the 10th machine, he hits a wall, since the UI tells him he doesn't have enought subscriptions. He calls Red Hat Support and gives them his customer number. Support looks up things on their side and after a bit of back and forth they realize that he missed to unsubscribe one of the old machines, hence he's one subscription short. He thanks them for the help and goes to the customer portal and unsubscribes that last machine. He then tries again on the new machine and is able to successfully subscribe it.
**Kathy:**
Installs RHEL from a USB stick and boots the machine up. At startup it asks for a subscription. Kathy points it at the internal SAM server and attaches a self-service subscription.
Feedback
Actions