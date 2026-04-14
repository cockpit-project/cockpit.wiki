Cockpit runs tests against several distribution test images, this document documents the lifecycle of the images.

## Fedora

* CoreOS - based on the 'testing' build and automatically rebases on a newer Fedora release
* Rawhide - image used for debugging Testing Farm rawhide builds, rolling release.

For Fedora we test two releases at the same time, we switch to a new Fedora when image when the Beta/RC release is out and drop the oldest Fedora image.


## Debian

* Testing - rolling release image tracking Debian's testing repository.
* $CODENAME (for example trixie) - tracks Debian's latest release, see [Debian release lifecycle](https://www.debian.org/releases/)