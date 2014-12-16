###Notes:###

* PCP archives are not turned on by default
* Needs to work for both mouse and touch
* Applies to both dashboard and graphs on server page?
* how to indicate current vs historical
* Needs zooming and panning
* Is PCP archives an on and off thing, or does it need controls for network, cpu and disk individually?
* Network graph is the sum of individual interfaces, but it's hard to know which interfaces to include in that sum without digging out the vlan/bond/bridge configuration of the machine.  For example, if you have a bond, all traffic over that bond will be counted twice if we just sum up all interfaces.

  Maybe we should let the user configure explicitly which interfaces to include in the sum.  Alternatively, we just sum up everything except "lo" and rely on the more detailed graphs on the dedicated networking page to tell a better story.

  Or, we go the full length and dig out enough information from NetworkManager et al.  The problem with that is that it needs to be done in a plotform independent way, or we allow the individual machines to contribute code to the dashboard.

###Workflows###

###Feedback###