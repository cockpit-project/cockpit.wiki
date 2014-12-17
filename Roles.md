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


# Stories:
## Domain Controller
j

 * Persona: Network and Identity Administrator
 * Needs to have a central place to manage user accounts and permissions for a network of computers
 * Wants to have simple setup of this identity management solution
 * Wants to have an easy way once it's set up to manage these users, groups and host machines.
 * Initial setup should be accessible to a relatively junior administrator (read: an administrator that would prefer to have sensible defaults pre-selected).

# Feedback: