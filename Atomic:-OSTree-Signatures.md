##Scope
 * Every new commit has a signature
 * The system will only download a commit if the signature is trusted (or if signature checking is disabled)
 * Display in the list of foward/rollback. Show signature info
 * Attach a new, trusted, ssh-key
 * It should be clear to the administrator why something is unsigned
 * Good signature vs. Bad signature - Signed or Unsigned

## Notes
 * [Trello page](https://trello.com/c/55YPqB6O/253-ostree-signatures-origins)
 * [OSTree documentation](https://ostree.readthedocs.io/en/latest/manual/repo/#the-summary-file)
 * [HOWTO: GPG sign and verify RPM packages and yum repositories](http://blog.packagecloud.io/eng/2014/11/24/howto-gpg-sign-verify-rpm-packages-yum-repositories/)

## Stories
**Sarah Manning** is a part-time sysadmin, part-time developer at a software shop. She's very concerned about security. They deploy their containers on Atomic hosts. When there are updates to the Atomic Host, she wants to be certain that the updates are coming from a trusted source.

**Robert Paulson** works at a company where they do their own atomic images. He wants to try one of their internal atomic builds. The updates are not signed correctly, but since the build is from an internal server, he trusts it enough that he wants to disable the GPG-check. After all, it's only in a local VM that he'll throw later anyway.

## Workflows
**Sarah** logs in to the Atomic host using Cockpit. She goes to Software Updates and presses the Update button.
The updates gets pulled down without any problems. She checks the signature, and it looks correct. She then deploys the update.

**Robert** logs in to the Atomic host using Cockpit. He goes to Software Updates via the version url on the server dashboard. He adds a new remote and set it to not check for a GPG-signature.


## Prior art
* [Yast](https://tel.red/img/rep/osu-13.2-4.png)
* [Aptitude](https://www.debian.org/doc/manuals/aptitude/images/trust-snapshot.png)
* [Firefox](https://2.bp.blogspot.com/-l-JAqv-WEfk/V6BcwVEuKfI/AAAAAAAAYNY/K7EVvlto9aM_CW7OZApz4hIIYF9zXIstQCLcB/s1600/firefox48-addon-signing.png)
* [OSTree CLI tool](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/relevant-art/ostree-signatures.png)
* [GitHub GPG keys](https://www.ramimassoud.com/wp-content/uploads/2016/06/add-gpg2.png?x25632)

## Wireframes
![mockup](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/software-updates/ostree-signatures.png)

## Feedback