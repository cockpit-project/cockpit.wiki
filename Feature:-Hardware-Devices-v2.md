## Goal
 * As a sysadmin, I need to see the devices on my system, so I can verify that they are present.

## User stories
 * Robert manages a file server. There is something weird going on with one of the network card, because it doesn't show up on the Network page.

## Workflows
 * Robert logs in to Cockpit and goes to the Network page. The interface doesn't show up there. He then goes to the Hardware page, and see that the device doesn't show up there either. He shuts down the server, unplugs that card and plugs in another one. He then boots the machine up again. He goes to the Hardware page and sees that the new card is recognized correctly. Turns out the old network card had fried.

## Previous Art
 * [lspci](https://diego.assencio.com/?index=649b7a71b35fc7ad41e03b6d0e825f07)
 * [Microsoft Server honolulu](http://www.pvsm.ru/images/2017/10/05/upravlyaem-Windows-Server-Core-s-pomoshyu-veb-interfeisa-Project-Honolulu-ot-Microsoft-21.jpg)

## Wireframes
![mockup](https://raw.githubusercontent.com/cockpit-project/cockpit-design/2dcca8634b4b0ec5f9ff7254b29cc6578fda0fcd/devices/devices.png)

## Feedback