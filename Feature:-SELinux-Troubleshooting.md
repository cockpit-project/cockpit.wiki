## Notes
 * Only focus on the troubleshooting for now.
 * Boolean rules, selinux users, etc. is out of scope for now.
 * https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/SELinux_Users_and_Administrators_Guide/
 * http://serverfault.com/search?page=1&tab=relevance&q=selinux

## Stories
**Robert Paulson** is a developer at a small IT company with 20 employees. For one reason or another, he got tossed the sysadmin hat at the company.
One of their machines is a web server that serves the company website. It's therefore exposed to the Internet, and hence possible to hack. To avoid this they have a firewall set up and have SELinux set in enforcing mode by default. Robert got asked to make it possible for the employees to have an easy way for developers at the company to serve small test sites and files from their public home directories on the server, but for some reason he can't get that to work.

**Sarah Manning** is a part-time sysadmin at a IT startup, spending the other half of her work as a backend developer on the company's upcoming product.
The developers at the company run their OS of choice. Some, like Sarah, runs Linux, some run OSX and some run Windows. There is a need for a way to easily share files between them. Some have suggested Dropbox, but Sarah doesn't feel comfortable relying on a centralized internet service when it should all be doable over the local network with their own server.
Hence she decides to set up a file server using Samba as the file sharing protocol and giving each of the developers an account on it so they can serve the files from their home folders there. It works fine when she's testing with SELinux disabled, but stops working as soon as she sets it to enforcing.

## Workflows
## Wireframes
## Prior art

![SeLinux1](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/relevant-art/selinux1.png)
![SeLinux3](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/relevant-art/selinux3.png)
![SeLinux4](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/relevant-art/selinux4.png)
![SeLinux5](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/relevant-art/selinux5.png)
![SeLinux2](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/relevant-art/selinux2.png)

## Feedback