How to make releases.

### Upstream
 * Update ```configure.ac```
 * Commit the change with a message:
   * Release version 0.X
 * ```make distcheck```
 * ```git push origin master```
 * ```git tag -as 0.X```
   * Describe the changes with bullet points in the tag
 * ```git push origin 0.X```
 * ```cd test && ./make-srpm 0.X```
 * Go to: https://github.com/cockpit-project/cockpit/releases
 * Click the 0.X tag you just pushed
 * Click *Edit tag*
 * Type a title in the form:
   * 0.X: Main feature
 * Attach the tarball and SRPM you created above
 * Click ```This is a pre-release```
 * Wait for upload
 * Click ```Publish release```

### Fedora Rawhide
 * First time you do this:
   * ```fedpkg clone cockpit```
 * ```git checkout master```
 * ```git pull --rebase```
 * Copy the tarball you made above into this directory
 * Edit ```cockpit.spec```:
   * New ```Version:```
   * Update ```%changeLog```
   * Check ```test/cockpit.spec.in``` for any updates to move over
     * ```git diff 0.Y..0.X test/cockpit.spec.in```
 * ```fedpkg local```
 * ```fedpkg scratch-build --srpm /path/to/created-above.src.rpm```
 * ```fedpkg new-sources cockpit-0.X.tar.bz2 cockpit.pam```
 * ```git add cockpit.spec sources```
 * ```git commit```
 * ```git push```
 * ```fedpkg build```

### Fedora COPR
 * Open a browser window to https://github.com/cockpit-project/cockpit/releases
 * Copy the link to the SRPM in the release that you want to build in COPR. This should have been uploaded as part of the _Upstream_ instructions above.
 * Open a browser window to https://copr.fedoraproject.org/coprs/sgallagh/cockpit-preview/ and log in.
 * First time you do this:
  * Open a browser window to https://copr.fedoraproject.org/coprs/sgallagh/cockpit-preview/permissions/ and request permission to build in this COPR.
 * Click on New Build.
 * Ensure that all target platforms are selected. (Include Rawhide builds, since the COPR will make them available to end-users more quickly as well as carrying the latest SELinux policy).
 * Paste the link to the SRPM into the textarea.
 * Click "Build"

### Updating a Javascript Dependency
 * Not for the faint of heart ... javascript dependencies are notorious for not having stable API. Dragons etc...
 * Update the version number in ```tools/bower.json``` 
 * Run 'make update-lib'
 * Use git commands to examine what changed, make sure it matches expectations, and turn it into a pull request.

[Merging Pull Requests](How-@mvollmer-merges-pull-requests)