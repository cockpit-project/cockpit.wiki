# Releases

We are using the [Cockpituous](https://github.com/cockpit-project/cockpituous) continuous delivery tools for Cockpit. Contact Stef or Martin for help if you need to use it or something broke with it.

We release every other Wednesday, at the end of each agile Sprint. Detailled release procedure:

1. Issues and PRs that are urgent for the next release should have a [priority label](https://github.com/cockpit-project/cockpit/labels/priority). Review the list, and ask team members if they still have anything for the current release.

1. Find out the previous release: `PREV=$(git describe --abbrev=0 --tags); echo $PREV`

1. Review the changes since the previous release with `git shortlog $PREV..` and pick out the noteworthy bits. Stick to new features and ignore changes to bots/, tests, non-critical bug fixes.

1. From that, draft a new release note blog post on the [cockpit-project.org repo](https://github.com/cockpit-project/cockpit-project.github.io/) in a pull request (from your own cloned repo). Describe user-visible changes from an user's (not developer's) point of view. Include screencasts, screenshots, and thank external contributors.

   As an example, look at the release notes of [Cockpit 169](https://cockpit-project.org/blog/cockpit-169.html) (with a video) which was done in [PR #177](https://github.com/cockpit-project/cockpit-project.github.io/pull/177), or [Cockpit 171](https://cockpit-project.org/blog/cockpit-171.html) (with external contributions) which was done in [PR #185](https://github.com/cockpit-project/cockpit-project.github.io/pull/185).

   Let some native English speaker review the blog post for correct spelling, grammar, and legibility. Usually Garrett and Allison. Ask them to start reviewing the headings first (as that blocks the next step), and the contents later.

1. The headings of the release notes become the "release news" summary which appears on the GitHub release page and downstream package changelogs. They are taken from the signed release tag.

1. Make sure you have your GPG added and verified in your [GitHub profile](https://github.com/settings/keys) so that the release actually appears as signed.

1. Create the release tag: `git tag -s $((PREV + 1))`. As the tag description, use the format as documented in [cockpituous release](https://github.com/cockpit-project/cockpituous/tree/master/release#cockpituous-project-release-automation):

    ```
    123

    - Add this cool new feature
    - Support Python 3
    - Fix wrong color on the bikeshed
    ```

   Push it to cockpit's master: `git push --tags origin` (you might use a different origin name).

# Merging Pull Requests

See separate [Pull Request Review Workflow](../Workflow) page.