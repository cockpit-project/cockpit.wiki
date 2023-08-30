# Sprint Pilot

On each two-week sprint there is some designated Cockpit developer responsible for maintenance tasks. Delegation, asking for help etc. is of course possible, but the Pilot is responsible for the coordination and that the tasks get done.

## Tasks
 * [Image refreshes](https://github.com/cockpit-project/bots/pulls) and [image build failures](https://github.com/cockpit-project/bots/issues?q=is%3Aissue+is%3Aopen+label%3Abot): Investigate, debug, report, and work around/adjust/naughty regressions. There should not be any open PRs/issues that are open for longer than a few days.
 * Keep an eye on [pull requests](https://github.com/cockpit-project/cockpit/pulls), especially from outside contributors, and make sure they get responded to, get appropriate reviewers assigned, and don't get stuck on trivial things or negligence. Review PRs or ask someone to review them. Retry tests if needed.
 * Keep up with bots created PRs in all repos. These include npm-updates, po-refreshes and naughty-prune: [cockpit](https://github.com/cockpit-project/cockpit/pulls?q=is%3Aopen+is%3Apr+label%3Abot), [c-podman](https://github.com/cockpit-project/cockpit-podman/pulls?q=is%3Aopen+is%3Apr+label%3Abot), [c-machines](https://github.com/cockpit-project/cockpit-machines/pulls?q=is%3Aopen+is%3Apr+label%3Abot), [c-ostree](https://github.com/cockpit-project/cockpit-ostree/pulls?q=is%3Aopen+is%3Apr+label%3Abot), [c-certificates](https://github.com/cockpit-project/cockpit-certificates/pulls?q=is%3Aopen+is%3Apr+label%3Abot), [starter-kit](https://github.com/cockpit-project/starter-kit/pulls?q=is%3Aopen+is%3Apr+label%3Abot) 
.
 * While watching over PRs be aware of tests. Are there some stability issues? Is some test broken (report it or fix it)? Are tests slower? Keep an eye on our [Grafana boards](https://grafana-frontdoor.apps.ocp.ci.centos.org/) and the [CI weather report](https://logs-https-frontdoor.apps.ocp.ci.centos.org/tests.html)
 * In the middle of the sprint, do the [releases](./ReleaseProcess) of all our projects that have significant changes.
 * Pilot is also a good time to invest time in improving bots and tests in general. Go wild 😀

## Roster

Pilot duty rotates between these team members:

 * [Tomas](https://github.com/tomasmatus/)
 * [Martin](https://github.com/martinpitt)
 * [Jelle](https://github.com/jelly)
 * [Lis](https://github.com/allisonkarlitskaya)
 * [Marius](https://github.com/mvollmer)
 * [Simon](https://github.com/skobyda)
 * [Katerina](https://github.com/kkoukiou)

The current pilot is mentioned in the [cockpit Matrix channel topic](https://chat.fedoraproject.org/#/room/#cockpit:fedoraproject.org)