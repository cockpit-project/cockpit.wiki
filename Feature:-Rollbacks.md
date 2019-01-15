As an administrator, I want to roll back to a previous state of the system if a software update didn't go as planned.

### Notes
* uses [Boot Manager](https://github.com/bmr-cymru/boom)

### Stories
Robert is a sysadmin at a medium sized IT company. They have a couple of file servers that he administers manually.
After an upgrade of one of the systems, the file sharing is not working any more on one of the servers. He tracks it down to a system-breaking bug in the samba package. His colleagues needs to share their files, so he needs to get the system up and running again as soon as possible.

### Workflows
As he's activated snapshotting the system on every update, Roberts rolls back the system to an earlier state and boots into that snapshot. The file sharing works as expected again. Hopefully the bug will be fixed in another update, but for now he's happy things are up and running again.

A while later he notices the system is running short on space on the root partition. He tracks it down to a three month old snapshot of the system. He has no need for this snapshot, so he deletes the snapshot and frees up the space.

### Feedback