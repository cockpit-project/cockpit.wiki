# Sprint Pilot

On each two-week sprint there is some designated Cockpit developer responsible for maintenance tasks. Delegation, asking for help etc. is of course possible, but the Pilot is responsible for the coordination and that the tasks get done.

## Tasks
 * [Image refreshes](https://github.com/cockpit-project/bots/pulls) and [image build failures](https://github.com/cockpit-project/bots/issues?q=is%3Aissue+is%3Aopen+label%3Abot): Investigate, debug, report, and work around/adjust/naughty regressions. There should not be any open PRs/issues that are open for longer than a few days.
 * Keep an eye on [pull requests](https://github.com/cockpit-project/cockpit/pulls), especially from outside contributors, and make sure they get responded to, get appropriate reviewers assigned, and don't get stuck on trivial things or negligence. Review PRs or ask someone to review them. Retry tests if needed.
 * Check for task container updates (Mondays) and cockpitlib updates (Thursdays) in [cockpit](https://github.com/cockpit-project/cockpit/pulls), [cockpit-files](https://github.com/cockpit-project/cockpit-files/pulls), [cockpit-machines](https://github.com/cockpit-project/cockpit-machines/pulls), [cockpit-ostree](https://github.com/cockpit-project/cockpit-ostree/pulls), [cockpit-podman](https://github.com/cockpit-project/cockpit-podman/pulls), [starter-kit](https://github.com/cockpit-project/starter-kit/pulls), [subscription-manager-cockpit](https://github.com/cockpit-project/subscription-manager-cockpit/pulls)
 * Keep up with bots created PRs in all repos. These include dependabot, po-refreshes and naughty-prune: [cockpit](https://github.com/cockpit-project/cockpit/pulls?q=is%3Aopen+is%3Apr+label%3Abot).
 * Other issues tracked on our [Pilot Tasks project](https://github.com/orgs/cockpit-project/projects/4)
 * While watching over PRs be aware of tests. Are there some stability issues? Is some test broken (report it or fix it)? Are tests slower? Keep an eye on our [Grafana](https://grafana-cockpit.apps.ocp.cloud.ci.centos.org/d/ci/cockpit-ci) and the [CI weather report](https://ci-weather-cockpit.apps.ocp.cloud.ci.centos.org/tests.html)
 * In the middle of the sprint, do the [releases](./ReleaseProcess) of all our projects that have significant changes.
 * Pilot is also a good time to invest time in improving bots and tests in general. Go wild 😀

## Roster

Pilot duty rotates between these team members:

 * [Martin](https://github.com/martinpitt)
 * [Jelle](https://github.com/jelly)
 * [Marius](https://github.com/mvollmer)
 * [Lis](https://github.com/allisonkarlitskaya)
 * [Freya](https://github.com/Venefilyn)
 * [Tomas](https://github.com/tomasmatus)

The current pilot is mentioned in the [cockpit Matrix channel topic](https://chat.fedoraproject.org/#/room/#cockpit:fedoraproject.org)