## Releasing a new main version (0.x.0)

1) Pull the latest from `upstream/master`

1) Create a new main version branch off master _(i.e for new version 0.20 => `git checkout -b v0.20`)_

1) Update the [master manifest](https://github.com/electrode-io/electrode-native-manifest/blob/master/manifest.json) by adding entry for new platform version.

1) Make sure you are logged in NPM public with the `electrode-native` NPM user account

1) Update version in `lerna.json` file kept at the root of the repository _(i.e if version to be released is 0.20.0, just set the version to this one)_.

1) Git add all changes and push them to remote version branch  
i.e for version `0.20.0` => `git add .` / `git commit -m "v0.20.0"` / `git push upstream v0.20 --no-verify`

1) Git tag with current version  
i.e for version `0.20.0` => `git tag v0.20.0`

1) Push tag to upstream
i.e for version `0.20.0` => `git push upstream v0.20.0 --no-verify`\
**This will trigger the release to npm**

1) Write release notes for new version tag in GitHub and publish the release notes
Go through all PRs since previous released version

## Releasing a new patch version (0.x.y)

1) Checkout the minor version branch  
i.e if you are planning to release `0.20.1` => `git checkout 0.20`  
*If this command does not find the branch, just run `git fetch upstream` and retry*

1) Make sure your local version branch is in-sync with the remote  
i.e for `0.20` => `git pull upstream 0.20`

1) Cherry pick all commits from master that need to make it in this patch version  
*For each commit `git cherry-pick COMMIT-SHA`*  
*If specific commit SHA is not found, it means that it is not in your local master branch. Make sure that you have the latest of master locally, beforehand*

1) Run `yarn install`

1) Make sure you are logged in NPM public with the `electrode-native` NPM user account  
*Can run `npm whoami` to validate*

1) Update version in `lerna.json` file kept at the root of the repository _(i.e if version to be released is 0.20.0, just set the version to this one)_.

1) Validate that publication properly worked by trying to install the version you just published through 
`ern platform use latest`, and if installation succeeds, follow with `ern` to make sure that there is no exception when running this version.

1) Git add all changes and push them directly to upstream minor version branch (no PR) 
i.e for version `0.20.1` => `git add .` / `git commit -m "v0.20.1" -n` / `git push upstream v0.20 --no-verify`

1) Git tag with current version  
i.e for version `0.20.1` => `git tag v0.20.1`

1) Push tag to upstream
i.e for version `0.20.1` => `git push upstream v0.20.1 --no-verify`\
**This will trigger the release to npm**

1) Write release notes for new version tag in GitHub and publish the release notes


