# Mobile

Cockpit, pocket-sized

## Related Issues

- [Mobile navigation](https://github.com/cockpit-project/cockpit/wiki/Feature:-Task-Switcher#mobile)

## Goal

Allow our audience to easily access and control servers from phones

## Non-goals

We're not building native phone apps

## User Stories

Schulz Sporting Goods is a medium-sized manufacturing company that specializes on making various sporting goods for kids, with an emphasis on kites and footballs. It has several employees, but we'll focus on a few in the IT department below.

### In the office (Monday)

Charles Brown is a sysadmin for  He has to administer a bunch of servers _and_ do tech support for the office environment. Once in a while, he gets a an email notification on his company phone that a database isn't responding and he needs to restart it.

Previously, he'd grumble "good grief!", stop what he was doing, and wander back to his desk.

His server is now running a new server UI that lets him manage his computers remotely. Now he's able to help out the CEO of the company, Lucy van Pelt, without leaving her with printer issues. In between his Lucy's phone calls, he's able to quickly navigate to his server, find the issue, and restart the database.

### On the road (Wednesday)

Charles Brown is away from the office on an overnight trip to visit a conference on making tree-proof kites.

Patricia Reichardt, who works for Shulz Sporting Goods in the Marketing department is having an issue accessing her account. She forgot her password and doesn't want to go through normal IT procedures, so she calls her buddy Charles directly. "Chuck! I forgot my password..." she begins.

Charles is currently at lunch and only has access to a lowly 2G network in the area. It's frustratingly slow, but enough to get the job done. He really doesn't want to bother, as he knows other people in IT can fix Patricia's issue — but nevertheless, she persisted.

Charles fires up VPN on his phone and access the server. He's able to connect to Cockpit and change her password to "`changeme123`" and require Patricia to immediately change it on sign in. He grudgenly calls Patricia back and tells her the new password and finally can get back to the conference — only 28 minutes late to the keynote when Patricia's done talking.

### At home (Saturday)

Patricia was working overtime on the weekend and tripped on a cable in the sever room while eating a breakfast sandwich. Her secretary, Marcie Johnson, discovers the mess, cleans up the server room, and plugs the server back in.

Since Charles has the day off, Marcie is very apologetic on the phone for Patricia, but asks him kindly to check to make sure there are no issues with the server.

Charles was woken up by the phone call and is still in bed. Groggily, he agrees to check to make sure everything is fine. Thankfully, he has his cell phone next to him. At least this time, he doesn't have to wrestle with a bad network too.

### Summary

Administrators often have to access servers in many places — often from a desktop or laptop — but they need to be ready to field any request, and often at any time. Right now, this means having access to to laptops, but having a smartphone should allow our audience to do any task wheever they are, whether it's in an office, at home, or even over a cell phone network.

## What's needed for a great mobile experience?

Cockpit needs some work before it would be suitable for using from phones.

1. Mobile navigation
   - needs to be easy to use
   - should get out of the way when not in use (as to leave enough room for everything else)
2. Mobile optimized versions of Cockpit's various UIs
   - Bootstrap & Patternfly widgets normally have mobile UIs, so that's a built-in win
   - Bootstrap & Patternfly widgets may still need some custom work
   - custom widgets might not be shown so well on mobile 
   - layouts need to collapse better in various areas
   - tables might need special collapsing
   - in some cases, we'll need to scroll widgets to the right (as some simply might not fit) — what affordances will there be? how will interactions work with (for example) a very long and wide table?
3. Bandwidth-friendliness
   - gracefully handle slow (HSPA, 2G, 3G) and generally flaky networks
   - spinners need to be shown if something will take a while
   - auto-reconnect when possible

Please note that the very first step for mobile optimization is to fix the navigation to work well on mobile devices — and this is mainly to allow for room for the content to be see.

This is also an overview. There are many break-out features (see the list above) to achieve the goal, and even when everything is fantastic, mobile will be on ongoing consideration.