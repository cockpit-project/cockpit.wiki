Preventing an accidental click from destroying data or causing an outage on a server is important.

However Confirmation dialogs and prompts are *evil*. Bad bad bad. I've given [talks on this at conferences](http://www.superlectures.com/guadec2013/more-secure-with-less-security), and you can see lots of [articles about this on the net](http://blog.codinghorror.com/unnecessary-dialogs-stopping-the-proceedings-with-idiocy/).

There are three levels of problem here:

 * Preventing an outage with a safety switch
 * Clearly describing data loss before it happens.

This does not cover trivially undoable operations where no outage or data loss would occur. Those should simply never have a prompt or special handling. The action should just happen, and/or have an [way to undo](http://alistapart.com/article/neveruseawarning).

## Preventing Outages: Safety Switches

Example Implementation: 
<iframe href="https://cdn.rawgit.com/stefwalter/cockpit/b167db210609f235e3f2032122f0c2212fec6c38/modules/shell/STYLE.html#safety-button">
</iframe>

Example use cases:
 * Turning off a network card
 * Destroying a network bond
 * Unmounting a disk

No actual data loss occurs, but having a network outage as the result of a fat fingered click is not okay. We need a safety cover for the button here:

![safety switch](http://acuteelectrical.com.au/wp-content/uploads/2012/08/safety-switch.jpg)

There are examples of this on the iPhone, see the weather app.

## Explaining Destructive Operations

Example use cases
 * Format a disk
 * Delete a partition
 * Destroy RAID

After clicking the button to delete a disk partition, or destroy a RAID, we should describe in detail what's going to be destroyed. Ideally this will happen inline and replace the item in question.