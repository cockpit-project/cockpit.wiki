# Release Process

We are using the [Cockpituous](https://github.com/cockpit-project/cockpituous) continuous delivery tools for Cockpit. Contact Stef or Martin for help if you need to use it or something broke with it.

We release every other Wednesday, at the end of each agile Sprint. Detailled release procedure:

1. Issues and PRs that are urgent for the next release should have a [release-blocker label](https://github.com/cockpit-project/cockpit/labels/release-blocker). Review the list, and ask team members if they still have anything for the current release.

1. Find out the previous release: `PREV=$(git describe --abbrev=0 --tags); echo $PREV`

1. Look at [the list of closed issues with the release-note label](https://github.com/cockpit-project/cockpit/issues?q=label%3Arelease-note+is%3Aclosed) for likely inclusions into the release notes.  Review the changes since the previous release with `git shortlog $PREV..` and pick out other noteworthy bits. Stick to new features and ignore changes to tests and bug fixes. Do the same for our other projects, in particular [cockpit-podman](https://github.com/cockpit-project/cockpit-podman/) and [cockpit-machines](https://github.com/cockpit-project/cockpit-machines/).

1. From that, draft a new release note blog post on the [cockpit-project.org repo](https://github.com/cockpit-project/cockpit-project.github.io/) in a pull request (from your own forked repo). Describe user-visible changes from a user's (not developer's) point of view. Include screencasts, screenshots, and thank external contributors. Use the `main` branch in your repository, then you get an automatically rendered page once you enable [GitHub pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) for your cloned repo.  

   Our [web site repository](https://github.com/cockpit-project/cockpit-project.github.io) has a [generate-release-notes.rb](https://github.com/cockpit-project/cockpit-project.github.io/blob/main/_scripts/generate-release-notes.rb) script which automates this process. Use that script to create a first draft, and iterate on changing the original PRs (and re-generating the blog post) for as long as possible to keep them in sync.

   As an example, look at the release notes of [Cockpit 169](https://cockpit-project.org/blog/cockpit-169.html) (with a video) which was done in [PR #177](https://github.com/cockpit-project/cockpit-project.github.io/pull/177), or [Cockpit 171](https://cockpit-project.org/blog/cockpit-171.html) (with external contributions) which was done in [PR #185](https://github.com/cockpit-project/cockpit-project.github.io/pull/185). Both PRs refer to the preview page.

   Let some native English speaker review the blog post for correct spelling, grammar, and legibility. Usually Garrett and Allison. Ask them to start reviewing the headings first (as that blocks the next step), and the contents later.

   Finally, remove the `release-note` label for the PRs which got included.

1. If you have a GPG key, make sure it's added and verified in your [GitHub profile](https://github.com/settings/keys) so that the release actually appears as signed. If you don't have nor want one, ask someone else in the team to push the tag for you.

1. The headings of the release notes become the "release news" summary which appears on the GitHub release page and downstream package changelogs. They are taken from the signed release tag.

   Create that tag with: `git tag -s $((PREV + 1))` (or `-a` if you don't have a GPG key). As the tag description, use the format as documented in [cockpituous release](https://github.com/cockpit-project/cockpituous/tree/main/release#cockpituous-project-release-automation):

    ```
    123

    - Add this cool new feature
    - Support Python 3
    - Fix wrong color on the bikeshed
    ```

   Push it to cockpit's main: `git push origin $((PREV + 1))` (you might use a different origin name).

1. This should trigger cockpituous release through the [release webhook](https://github.com/cockpit-project/cockpit/settings/hooks), which will call [cockpituous' release-runner](https://github.com/cockpit-project/cockpituous/tree/main/release#release-scripts) on cockpit's [release script](https://github.com/cockpit-project/cockpit/blob/main/bots/major-cockpit-release). This is a running [pod on CentOS CI](https://console.apps.ci.centos.org:8443/console/project/cockpit/browse/pods/release). It will inform about the release on IRC in #cockpit, and you can follow the release log on fedorapeople.org (link is in the IRC notification). You can watch the progress on [Actions page](https://github.com/cockpit-project/cockpit/actions/workflows/release.yml) If it does not start, or fails, ask Martin or Stef for troubleshooting.

    Depending on how loaded the Fedora koji and COPR builders are, this can easily take an hour or two.

1. Verify that the new version is:

   - current and verified on the [GitHub project release page](https://github.com/cockpit-project/cockpit/releases/)
   - [built in COPR](https://copr.fedorainfracloud.org/coprs/g/cockpit/cockpit-preview/builds/)
   - built on Dockerhub into a current [cockit/ws container](https://hub.docker.com/r/cockpit/ws/tags/)
   - current on the [cockpit documentation site](https://cockpit-project.org/guide/latest/).
   - present on [Fedora bodhi](https://bodhi.fedoraproject.org/updates/?packages=cockpit) for testing and landing.

1. Add the bodhi URLs to the release announcement blog post and merge it.

1. Create a textual release announcement and send it to [cockpit-devel@lists.fedorahosted.org](https://lists.fedorahosted.org/archives/list/cockpit-devel@lists.fedorahosted.org/) and CC: [server@lists.fedoraproject.org](https://lists.fedorahosted.org/archives/list/server@lists.fedoraproject.org/). Also BCC: two Red Hat internal mailing lists (ask Martin or Stef about these).

   Use the header, footer, and formatting like in the [Cockpit 248 announcement](https://lists.fedorahosted.org/archives/list/cockpit-devel@lists.fedorahosted.org/thread/GKF32MGGJIBEXODL7KDWFGYXTMFELB4D/).

1. Ask Martin to upload the new release to Debian. This step is not currently automated.

1. Ask Martin or Garrett to announce the new release on [Twitter](https://twitter.com/CockpitProject/)

1. Test the packages on bodhi on your machine:
   ```sh
   alias kojiget='koji download-build --arch=noarch --arch=x86_64'
   kojiget cockpit-172-1.fc28
   rpm --freshen --verbose *.rpm
   ```
   Make sure the update works, go through all the pages in Cockpit (make sure you disable your `~/.local/share/cockpit` for this!), and report back on bodhi with a +1. After getting enough karma (usually after a day or two), the package should automatically be pushed to stable.