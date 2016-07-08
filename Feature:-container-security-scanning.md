### Notes
 * [Trello card](https://trello.com/c/sE5cjZ6C)

### Previous art
 * [openscap HTML report redesign](http://martin.preisler.me/2014/07/openscap-html-report-redesign-part-2/)
 * [Microsoft Baseline Security Analyzer](https://www.youtube.com/watch?v=uF0DShyTmNs)
 * [OpenVAS](http://www.openvas.org/screenshots.html)
 * [Nexpose](http://www.rapid7.com/products/nexpose/)
 * [Qualys FreeScan](https://www.qualys.com/forms/freescan/)
 * [Vaultpress](https://vaultpress.com/features/) [image1](https://vaultpress.files.wordpress.com/2013/01/screen-shot-2013-01-10-at-4-45-10-pm.png) [image2](https://vaultpress.com/images/features/dashboard.png)
 * [Firefox plugins](http://cdn.ghacks.net/wp-content/uploads/2015/07/firefox-block-flash.jpg) [image2](http://pclosmag.com/html/Issues/201503/images/page01/Clipboard01.jpg)

### Stories

Sarah Manning is a part-time backend developer, part-time sysadmin at her company.
The company she in charge of two atomic systems. One staging server for internal testing and one public, production server that hosts their web service.
She wants to know as soon as possible when a vulnerability shows up in any of her containers. The public one is more critical than the internal one.

Robert Paulsson
Robert is a developer at a small IT company. He's a senior engineer, but got tossed the sysadmin hat at the company.
The company have 3 internal servers that runs various services that the R&D unit needs for their day to day basis.
He checks in on the servers maybe once a week to make sure everything is running all right.

### Workflows

**Sarah** logs in to the staging server. At the dashboard she's notified that there are 5 vulnerabilities that has been found across 3 of the running containers. She navigates to the container paga. She does another manual scan to make sure nothing new has come up since the last scan. It has, and there are now 7 vulnerabilities across 4 containers. All of the affected containers are based on the same base image.
She updates the image and the affected containers. Everything is now up to date and safe and everything runs as expected. She pushes all the changes to the production server.

**Robert** logs in to one of the servers. At the multi-machine dashboard he gets notified that there are several vulnerabilities, affecting several containers across 2 of the machines. He selects the machines and hit a button to update them both. Everything is now updated.

### Wireframes

![Wireframes](https://raw.githubusercontent.com/cockpit-project/cockpit-design/master/containers/image-scanning.png)

### Implementation

 * There are more than one scanning backend to choose from.
   * Perhaps one should be a default, user not forced to choose every time.
   * Currently, a call to the Python DBus can get a list of all scanners configured for the system and can also list a default scanner.

 * Scanning information seems to be cached.
   * Need to go through atomic API/command to get cached data.
 * One can choose between different targets/scan-types/profiles to target.
   * For example one can search for anything that has a CVE. Or one can be stricter.

* Currently, a call to the scan will return a JSON dictionary with all the information related to the scan such as vulnerabilities.

### Feedback
Please give feedback on the above!

 * It feels like especially Robert, but also Sarah really needs some timer that periodically scans the systems for vulnerabilities. - Andreas 
 * The UI needs filtering - Stef
 * The UI needs to be able to dive into scan details for an image - Stef
 * What happens when I click the 'Scan Again' button? Is there a Dialog shown? What does it look like. - Stef
 * Where do I schedule periodic scans? - Stef