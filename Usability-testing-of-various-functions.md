**Method**

 * Test items: Cockpit - storage volumes, network bonding, services, storage RAID, identity domains
 * Method: Moderated remote usability test via BlueJeans ~ 1 hour
 * 21 Participants: all external (11 Windows Server Admins, 10 Linux Server Admins)
 * Researcher: Sara Chizari
 * Notes: Andreas Nilsson

**Research Goal**
* Understand potential usability issues with different sections of Cockpit UI

# Task overview
 * Identify and install security updates
 * Create, format, mount and grow a logical volume
 * Create a network bond
 * Create and mount a RAID device of 20 GiB
 * Activate httpd service and set it to launch on boot
 * Join a domain 

# Recommendations
 * Use more plain english within the interface. There were many instances of Linux terminology that did not have a clear Windows analog. Explanatory text would have been helpful in these situations.
 * Get nouns and verbs closer together.
 * Users easily miss what they just create. The interface needs subtle change cues to help users notice changes they make. [Issue 10059](https://github.com/cockpit-project/cockpit/issues/10059)
 * The error messages are not informative. Use errors to guide users on how they can solve the issue. 
 * Table items seem like plain data and not clickable. If contents/items are interactive, make them look clickable/ expandable/ interactive. 


# Summary of the observed usability issues

**Software Updates:**
 * [Hard to identify the security level on Software Updates page](https://github.com/cockpit-project/cockpit/issues/9934)
 * [design issues trying to update a system where the subscription has lapsed](https://github.com/cockpit-project/cockpit/issues/9926)
 * [software updates: no way to install individual updates](https://github.com/cockpit-project/cockpit/issues/10066)

**Storage:**
 * [design issues trying to grow a logical volume](https://github.com/cockpit-project/cockpit/issues/10008)
 * [RAID creation throws an error when I put a name with space in the name](https://github.com/cockpit-project/cockpit/issues/9976)
 * [storage: formatting a logical volume perfoms poorly design-wise](https://github.com/cockpit-project/cockpit/issues/10014)
 * [storage: hard to notice a new volume group that was just created](https://github.com/cockpit-project/cockpit/issues/10059)
 * [storage: hard to identify newly created logical volumes](https://github.com/cockpit-project/cockpit/issues/10064)
 * [storage: design issues when mounting a volume in the default location](https://github.com/cockpit-project/cockpit/issues/10065)

**Network**
 * [Network bonds: Network jargony names in mode](https://github.com/cockpit-project/cockpit/issues/842)

**Services:**
 * [services: using only Enable as a string is problematic for non-linux admins](https://github.com/cockpit-project/cockpit/issues/10009)
 * [services: services page is hard to navigate](https://github.com/cockpit-project/cockpit/issues/10010)

**Domains:**
 * [domains: asking to leave when clicking an active domain is not expected behavior](https://github.com/cockpit-project/cockpit/issues/10063)





