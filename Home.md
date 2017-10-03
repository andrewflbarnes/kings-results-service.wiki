Welcome to the kings-results-service wiki!

Nothing here yet...

Except...

Release process:
Perform under a privileged user and do not fuckitup
- merge `master` to `develop` and resolve any merge conflicts
- merge `develop` to `master`
- branch release-x.y.z from `master`
- increment `master` version to x.y.z
- merge release-x.y.z to `master`
- tag `master` with release-x.y.z
- merge `master` to `develop`
- increment `develop` version to x.y.a-SNAPSHOT