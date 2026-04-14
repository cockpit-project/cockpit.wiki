Cockpit runs tests against many distribution test images. This document collects our lifecycle policy of them.

## Fedora

* `fedora-coreos`: based on the ['testing' stream](https://fedoraproject.org/coreos/download/?stream=testing) and automatically rebases on a newer Fedora release
* `fedora-rawhide`: image used for debugging Testing Farm rawhide builds, rolling release.
* `fedora-$RELEASE`: (e.g. `fedora-44`): We support andd release to the latest two branched/stable releases at the same time. We switch to a new Fedora when the Beta/RC release is out and drop the oldest Fedora image. This happens both in the test maps as well as in `packit.yaml` release policies.

## Debian

* `debian-testing`: rolling release image tracking Debian's testing repository.
* `debian-$CODENAME`: (for example `debian-trixie`) - tracks Debian's latest release, see [Debian release lifecycle](https://www.debian.org/releases/)