# Notes:
 * Initial targets are Domain Controller and Database Server.
 * link to web UI of Domain controller and Database Server (pending decision on which to use)
 * high level view of status. Is it up or down?
 * Some info on the dashboard and server page.
 * List of services making up the role.
 * A dialog for setting up a new role.
 * http://sgallagh.wordpress.com/2014/12/11/rolekit-or-how-i-learned-to-stop-thinking-in-terms-of-packages/
 * deployment stages
  * installs packages
  * sets up the right firewall rules
  * deploys service
  * creates a systemd target for all the services
  * starts the target

# Previous art
 * How to set up roles in Windows Server 2012 https://www.youtube.com/watch?v=ZTFFu9PUVc4

# Stories:
## Domain Controller

John is a administrator at a small company. As administration of all the machines have gotten more complex, he needs a central place to manage users, groups and host machines for the network of computers. He's not an expert in that field, so it needs to be simple to set up and come with sensible defaults.

##Workflow:
 * John logs into Cockpit on the server he wants to make the domain controller.
 * He sets up the Domain Controller role.
 * Once he's done, he follows the link to the domain controller web UI and continues the setup.

# Feedback: