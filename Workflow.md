These are the rules we try to follow when working on Cockpit.

* No merge commits on master.

  See https://sandofsky.com/blog/git-workflow.html for the motivation.  In brief, merge commits are confusing when rolling back history to find the commit that introduced a particular bug/feature.

* Each commit on master should be easy to read.

  Commits are for people to read, so try to tell the story of a new feature clearly.  For example, refactor the code in a preparatory commit to make the actual change in the next commit easier to understand.  Try to separate changes to separate pieces of the code base.

  Historical accuracy of how you figured out the final form of a change is ususally not very interesting, but it doesn't need to be totally hidden of course.  If rewriting historical commits is tricky and has a high risk of introducing bugs, don't do it.

* Each commit on master should always pass `make check` and `make check-memory`.


* The tip of master must always pass `check-verify`.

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

  At the bottom, before the "Reviewed-by" line.

* A pull request that depends on other pull requests declares that in its description.
