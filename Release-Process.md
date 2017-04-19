1. On the latest `develop`, check out a new branch (e.g. `release/v3.1.0`). Bump the `package.json` and `bower.json` version.
3. Commit with a message like "preparing release 3.1.0" and send a PR -- example at https://github.com/palantir/plottable/pull/3249
4. Draft up release notes. When the PR is green and things look good, merge the PR.
5. Create a new Github release at https://github.com/palantir/plottable/releases.
6. Tag it with the same version (e.g. "v3.1.0"), and put in the release notes.
7. Review release notes to make sure everything looks good.
8. Publish the release. CircleCI will build and publish to NPM for us.
9. Tag and publish the next pre-release (e.g. "v3.2.0-dev") on the release commit (likely still develop). CircleCI will publish to NPM for us.