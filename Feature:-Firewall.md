## Notes
https://github.com/cockpit-project/cockpit/issues/1094

[Trello Card](https://trello.com/c/DVQIn8AC/65-epic-firewall-support)

[Firewall feature comparisons and screenshots](https://bhaktibhikne14.wordpress.com/2016/12/13/week-2-studying-similar-firewall-applications-and-their-patterns/)

[Usability testing notes ](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/usability-testing-notes)
## Stories

As a system admin,I want to  be able to block and unblock ports ,so that I can allow/block certain applications on my system. 


As an experienced system admin,I want to monitor and control incoming and outgoing traffic,so that I can optimise performance and block or delay datagram packets. 


As a system admin,I want to be able to troubleshoot the errors encountered while using the system so that I know the cause of the errors. 

As an inexperienced system admin,I want to allow only web servers and SSH so that all other applications are blocked. 

Rolando D. Price is a junior system administrator. He has trouble accessing a HTTP webserver. He realises that port 80 is blocked by the firewall.He discusses this with his senior system administrator,Mike R. Stephens. Mike and Rolando discuss that they should configure the settings while setting up the network. They can block and unblock ports to allow or block certain applications. Mike points out that he can also monitor and control incoming and outgoing traffic to the network. In case of any errors arising,Rolando and Mike should be able to troubleshoot the errors and get to the root cause of it.
## Workflows

Rolando logs in to the server using Cockpit.Rolando identifies the ports required for accessing the web server applications. He allows only these specific ports and blocks remaining ports. Mike also sets up the firewall log to monitor the incoming and outgoing traffic. 
    
   When an error arises,Rolando and Mike have the option to either dismiss or troubleshoot the error. On choosing troubleshooting,the firewall should show a possible solution and the cause of the error. 

## Wireframes

Inkscape Mockup:
A) Inkscape Mockup:
[Traffic log (1)](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/trafficlog.png)
[Traffic log(1) SVG](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/trafficlog.svg)


![Updated mockup](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/mockup3.png)
[SVG of updated mockup](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/Firewall-mockup3.svg)
![Complete  mockup](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/mockupf.png)
![Mockup with ports and traffic rules](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/Firewall-mockup2.svg)
[Add-port ( SVG )](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/add-port.svg)
[Add-port(with error states)](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/add-port(with%20error%20states).svg)
[Add port (PNG)](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/add_port.png)


![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/inkscape1.png)

1) Parallel layout of port access rules and traffic log (similar to Storage layout)
Can get clustered if the data is huge and more features are to be added at later stages.
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/parallel.png)


2) Using Button bar to navigate between features
a) Launching page be the port access rules:
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/portbutton1.png)

b)Error message for invalid port numbers
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/errormessage.png)

c) The traffic log feature can be navigated by clicking on the Traffic Log button
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/trafficbuttons.png)

3)The below mockup will be problematic if the number of ports and traffic at the server is huge.
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/layout1.png) 

4) Firewall landing page
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/port%201.png)
To add new ports,the user can insert ports inline and click on '+' or '-' to save the changes. 

5)Firewall traffic log
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/trafficf.png)

6)Control incoming and outgoing traffic
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/configuretraffic.png)

7) Troubleshooting errors

a)The user can enable or disable error alerts.
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/troubleshooting1.png)

b)If the user chooses 'troubleshoot' option ,possible solutions to solve the error can be displayed:
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/troubleshooting2.png)

c)For multiple errors:
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/troubleshooting3.png)

## Prior art
1)[Untangle](https://www.untangle.com/untangle-ng-firewall/)  

2)[IPFire](www.ipfire.org/)  

3)[Smoothwall](www.smoothwall.org/)  

4)Endian ( Version[2.1](https://docs.endian.com/archive/2.1/), [Version 2.2](https://docs.endian.com/archive/2.2/))  

5)[ClearOS](https://www.clearfoundation.com/Software/overview.html)  

6)[Zentyal](www.zentyal.org/)  

7)[Sophos UTM](https://www.sophos.com/)  

8)[OPN Sense](https://www.opnsense.org/)

##Usability testing Feedback
After gathering the user feedback from usability testing conducted,we have listed them in their order of frequency ( from high to low):
1.Need to see more filters ( especially, blocked traffic) in the traffic log.
2.Include names of common services and ports to choose from instead of having to enter the port number.
3.Confirmation dialogue before port rule is removed.
4.Add access rules for particular subnets.

Implementing the feedback:

From the above listed issues,number 3 is a very obvious issue and something that should have been included in the earlier iterations too! While we are working on the mockup to add more filters to the traffic log and a “Suggestions DropDown” for the port number and services,adding access rules for particular subnets has been kept for further iterations of the UI.

##Screenshots of the implemented UI:
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/Add-port(1).png)
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/Traffic-log(S).png)
![](https://github.com/bhaktibhikne/cockpit-firewall/blob/master/Traffic-log(2).png)

## Feedback
### Scenarios
1) The ports needs to have a protocol specified. Additionally, I may want to add range of ports like 20-21/tcp or 6988-6999/udp.

As an inexperienced admin, I may want to enable well-known services by their name.

As an experienced admin, I want to select to deny or to drop all non-permitted incomming traffic.

troubleshooting: As an inexperienced admin, I may want to see a list of ports that are being publicly listened on by running daemons which are/not enabled.

As an inexperienced admin, I want to allow specific IPs/networks to access the host via any port/proto. Additionally, I may want to see which communication paths I did already used for communication to the server's services.
### Technical
#### logging
Logs can cause high load on the server's IO and potentially open server to DoS attack if it is exposed. If logging is required, it should be short-lived, rate-limited and/or limited to specific services or source addresses.
#### system integration
The firewall applet should take care of whole system's firewall settings; other existing firewalling solution will probably fail to concurrently operate. Firewall rules are too complex to be ad-hoc changed by various processes.

[Firewalld daemon](http://www.firewalld.org/documentation/concepts.html) can provide backend solution for the frontend. It provides dbus API to change and manage firewall configuration. It allows addition of many well-known services by name, custom defined ports or port ranges. All configuration is encapsulated to zones which can be modified with user configuration or optionally bound to individual interfaces or source addresses. More on its features [here](http://www.firewalld.org/). Firewalld is by default enabled on Fedora an RHEL/CentOS 7 installations.
