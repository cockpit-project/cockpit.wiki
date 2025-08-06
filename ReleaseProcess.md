# Release Process

Our releases are highly automated. Contact Martin, Allison, Jelle, or ask on Matrix for help if you need to use it or something broke with it.

We release every other Wednesday. Detailed release procedure:

1. Issues and PRs that are urgent for the next release should have a [release-blocker label](https://github.com/cockpit-project/cockpit/labels/release-blocker). Review the list, and ask team members if they still have anything for the current release. Check [cockpit-machines](https://github.com/cockpit-project/cockpit-machines/labels/release-blocker), [cockpit-files](https://github.com/cockpit-project/cockpit-files/labels/release-blocker) and [cockpit-podman](https://github.com/cockpit-project/cockpit-podman/labels/release-blocker) as well.

1. Find out the previous release: 
    - bash/zsh: `PREV=$(git describe --abbrev=0 --tags); echo $PREV`
    - fish: `set PREV $(git describe --abbrev=0 --tags); echo $PREV`

1. Look at [the list of closed issues with the release-note label](https://github.com/cockpit-project/cockpit/issues?q=label%3Arelease-note+is%3Aclosed) for likely inclusions into the release notes.  Review the changes since the previous release with `git shortlog $PREV..` and pick out other noteworthy bits. Stick to new features and ignore changes to tests and bug fixes. Do the same for our other projects, in particular [cockpit-podman](https://github.com/cockpit-project/cockpit-podman/), [cockpit-files](https://github.com/cockpit-project/cockpit-files/) and [cockpit-machines](https://github.com/cockpit-project/cockpit-machines/).

1. From that, draft a new release note blog post on the [cockpit-project.org repo](https://github.com/cockpit-project/cockpit-project.github.io/) in a pull request (from your own forked repo). Describe user-visible changes from a user's (not developer's) point of view. Include screencasts, screenshots, and thank external contributors. Use the `main` branch in your repository, then you get an automatically rendered page once you enable [GitHub pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) for your cloned repo.  

   Our [web site repository](https://github.com/cockpit-project/cockpit-project.github.io) has a [generate-release-notes.rb](https://github.com/cockpit-project/cockpit-project.github.io/blob/main/_scripts/generate-release-notes.rb) script which automates this process. Use that script to create a first draft, and iterate on changing the original PRs (and re-generating the blog post) for as long as possible to keep them in sync.

   As an example, look at the release notes of [Cockpit 169](https://cockpit-project.org/blog/cockpit-169.html) (with a video) which was done in [PR #177](https://github.com/cockpit-project/cockpit-project.github.io/pull/177), or [Cockpit 171](https://cockpit-project.org/blog/cockpit-171.html) (with external contributions) which was done in [PR #185](https://github.com/cockpit-project/cockpit-project.github.io/pull/185). Both PRs refer to the preview page.

   Let some native English speaker review the blog post for correct spelling, grammar, and legibility. Usually Garrett and Allison. Ask them to start reviewing the headings first (as that blocks the next step), and the contents later.

   Finally, remove the `release-note` label for the PRs which got included.

1. If you have a GPG key, make sure it's added and verified in your [GitHub profile](https://github.com/settings/keys) so that the release actually appears as signed. If you don't have nor want one, ask someone else in the team to push the tag for you.

1. When Cockpit is released the [Flatpak creation script](https://github.com/cockpit-project/cockpit/blob/main/containers/flatpak/prepare#L25) includes a subset of plugins, so Cockpit has to be tagged last to include the latest version of those plugins.

1. The headings of the release notes become the "release news" summary which appears on the GitHub release page and downstream package changelogs. They are taken from the signed release tag.

   Create that tag with: `git tag -s $((${PREV%.*} + 1))` (or `-a` if you don't have a GPG key). As the tag description, use the format as documented in [cockpituous release](https://github.com/cockpit-project/cockpituous/tree/main/release#cockpituous-project-release-automation):

    ```
    123

    - Add this cool new feature
    - Support Python 3
    - Fix wrong color on the bikeshed
    ```

   Push it to cockpit's main: `git push origin $((${PREV%.*} + 1))` (you might use a different origin name).

1. This triggers the [GitHub release workflow](https://github.com/cockpit-project/cockpit/blob/main/.github/workflows/release.yml), which does the upstream GitHub release, updates the guide on the website, and prepares a [Cockpit Client](https://flathub.org/apps/details/org.cockpit_project.CockpitClient) [Flathub](https://flathub.org/) release. It also triggers [Packit](https://packit.dev/) to do the Fedora and our [COPR](https://copr.fedorainfracloud.org/coprs/g/cockpit/cockpit-preview/builds/) releases, controlled through [packit.yaml](https://github.com/cockpit-project/cockpit/blob/main/packit.yaml).

   The best way to watch the progress and review failure logs is to start on the [Cockpit releases page](https://github.com/cockpit-project/cockpit/releases). Click on the tagged commit (7 hex numbers), then click on the Statuses icon to the left of the commit subject (✅, ❌, or 🟡), and click on a "propose-downstream" or "rpm-build" Details link. This gets you to a `https://github.com/cockpit-project/cockpit/runs/...` page with all the relevant logs and links.

1. Packit will generate [Fedora dist-git pull requests](https://src.fedoraproject.org/rpms/cockpit/pull-requests) for Rawhide and currently supported releases. Wait for them to appear and pass the scratch build and integration test, and merge them. This step is not currently automated, but work is underway to use [osbuild fedora-bot](https://github.com/osbuild/fedora-bot). You can use it manually like this:

   ```
   git clone https://github.com/osbuild/fedora-bot
   cd fedora-bot
   podman run -it --rm -v .:/bot:ro ghcr.io/osbuild/fedora-bot /bot/fedora_bot.py -c cockpit:2 --apikey YOURPAGUREAPIKEY
   ```

   You can also run this without an API key for "check mode" only, or generate an API key [here](https://src.fedoraproject.org/settings#nav-api-tab).

   Landing the PR will then trigger a corresponding koji build and bodhi update automatically through Packit.

1. Repeat the tagging for the other projects which should be released.

1. Verify that the new version is:

   - current and verified on the [GitHub project release page](https://github.com/cockpit-project/cockpit/releases/)
   - [built in COPR](https://copr.fedorainfracloud.org/coprs/g/cockpit/cockpit-preview/builds/)
   - current on the [cockpit documentation site](https://cockpit-project.org/guide/latest/).
   - present on [Fedora bodhi](https://bodhi.fedoraproject.org/updates/?packages=cockpit) for testing and landing.

1. After COPR is built, run Cockpit's [build-ws-container](https://github.com/cockpit-project/cockpit/actions/workflows/build-ws-container.yml) workflow to update the [quay.io/cockpit/ws container](https://quay.io/repository/cockpit/ws?tab=tags). (This step needs to be automated)

1. Merge the release blog post.

1. Create a textual release announcement and send it to [cockpit-devel@lists.fedorahosted.org](https://lists.fedorahosted.org/archives/list/cockpit-devel@lists.fedorahosted.org/) and CC: [server@lists.fedoraproject.org](https://lists.fedorahosted.org/archives/list/server@lists.fedoraproject.org/) (requires mailing list membership). Also BCC: two Red Hat internal mailing lists (ask Martin about these).

   Use the header, footer, and formatting like in the [Cockpit 248 announcement](https://lists.fedorahosted.org/archives/list/cockpit-devel@lists.fedorahosted.org/thread/GKF32MGGJIBEXODL7KDWFGYXTMFELB4D/).

1. Ask Martin to upload the new release to Debian. This step is not currently automated.

1. Ask Jelle to upload the new release to Arch Linux. This step is not currently automated.

1. Ask Lis to upload the new release to Flathub.  This step is not currently automated.

1. Ask Martin to announce the new release on [Mastodon](https://fosstodon.org/@Cockpit)

1. Test the packages on bodhi on your machine:
   ```sh
   alias kojiget='koji download-build --arch=noarch --arch=x86_64'
   kojiget cockpit-172-1.fc36
   rpm --freshen --verbose *.rpm
   ```
   Make sure the update works, go through all the pages in Cockpit (make sure you disable your `~/.local/share/cockpit` for this!), and report back on bodhi with a +1. After getting enough karma (usually after a day or two), the package should automatically be pushed to stable.