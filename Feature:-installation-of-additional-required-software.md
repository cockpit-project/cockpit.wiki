## Notes
 * There are some cases where additional software needs to be installed in order for a feature to work. The base OS installation might not have shipped a piece of software for example.
This happens in a couple of cases in Cockpit, such as for docker (won't be installed by default in Fedora 24), sosreports, tuned etc. We currently allow for starting of services, but not installing them.
 * There needs to be a distinction between a new package and packages that brings updates, via dependencies. The first case is fairly safe, but the second could have an implication on the running system. There needs to be proper warnings with explanations on what could go wrong when the second happens.
 * Error cases for failures of installation.
 * Number of dependencies before installation
 * Avoid offering from unsigned repos if possible, and just hide those.

## Stories
## Workflows
## Wireframes
## Prior art
## Feedback