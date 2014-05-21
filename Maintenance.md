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
 * Go to: https://github.com/cockpit-project/cockpit/releases
 * Click the 0.X tag you just pushed
 * Click *Edit tag*
 * Type a title in the form:
   * 0.X: Main feature
 * Attach the tarball you created above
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
