These are the rules we try to follow when working on Cockpit.

(This text just documents existing practices and should be adapted to whatever people can agree on.)

* No merge commits on master.

* The tip of master must always pass `check-verify`.

* Each commit on master should always pass `make check` and `make check-memory`.

* Each commit on master should have a "Reviewed-by:" line.

* The subject of a commit should start with a short "<topic>: " prefix.

* If a commit fixes an issue, it should have a "Fixes #NNN" line.

  At the bottom, before the "Reviewed-by" line.

* The main cockpit-project/cockpit repository should not have any work-in-progress branches.

* A pull request with a "WIP -" prefix in the name is not yet ready for serious review.

* A pull request that has been reviewed and needs action from the submitter has the "needswork" label.

* Review comments are made on the 'diff' of a pull request, not on its commits.

* A pull request is updated with copious rewrites and rebases until it has a small number of 'perfect' commits.

* A temporary commit with a change for a specific review comment is added to a pull request with a "FIXUP" prefix in its subject.

* The top commit of a pull request should have a "Closes #NNN" line.

* A pull request that depends on other pull requests declares that in its description.

  At the bottom, before the "Reviewed-by" line.
