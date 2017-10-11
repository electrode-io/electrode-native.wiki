## Releasing a new main version (0.x.0)

1) Pull the latest from upstream/master

1) Create a new main version branch off master (i.e for new version 0.20 => `git checkout -b v0.20`)

1) Update the [master manifest](https://github.com/electrode-io/electrode-native-manifest/blob/master/manifest.json) by adding entry for new platform version

1) Make sure you are logged in NPM public with the `electrode-native` NPM user account

1) Update version in [postinstall.js](https://github.com/electrode-io/electrode-native/blob/master/ern-local-cli/scripts/postinstall.js#L18) script  
For `const PLATFORM_VERSION =` replace with the right new version (i.e if 0.20.0 => `const PLATFORM_VERSION = '0.20.0'`

1) Run `node_modules/.bin/lerna publish --skip-git --exact`  
When prompted to select a new version choose `Minor` and hit Enter. Confirm when prompted to proceed.

1) Git add all changes and push them to remote version branch  
i.e for version `0.20.0` => `git add .` / `git commit -m "v0.20.0"` / `git push upstream v0.20`

1) Git tag with current version  
i.e for version `0.20.0` => `git tag v0.20.0`

1) Push tag to upstream
i.e for version `0.20.0` => `git push upstream v0.20.0`

1) Write release notes for new version tag in GitHub and publish the release notes
Go through all PRs since previous released version

1) Slack all user channels to announce new version, linking release notes

## Releasing a new patch version (0.x.y)

1) Checkout the main version branch  
i.e if you are planning to release `0.20.1` => `git checkout 0.20`

1) Make sure the version branch is in-sync with the remote  
i.e for `0.20` => `git pull upstream 0.20`

1) Cherry pick all commits from master that need to make it in this patch version

1) Make sure you are logged in NPM public with the `electrode-native` NPM user account

1) Update version in [postinstall.js](https://github.com/electrode-io/electrode-native/blob/master/ern-local-cli/scripts/postinstall.js#L18) script  
For `const PLATFORM_VERSION =` replace with the right new version (i.e if 0.20.1 => `const PLATFORM_VERSION = '0.20.1'`

1) Run `node_modules/.bin/lerna publish --skip-git --exact`  
When prompted to select a new version choose `Patch` and hit Enter. Confirm when prompted to proceed.

1) Git add all changes and push them to remote version branch  
i.e for version `0.20.1` => `git add .` / `git commit -m "v0.20.1"` / `git push upstream v0.20`

1) Git tag with current version  
i.e for version `0.20.1` => `git tag v0.20.1`

1) Push tag to upstream
i.e for version `0.20.1` => `git push upstream v0.20.1`

1) Write release notes for new version tag in GitHub and publish the release notes
Go through all PRs since previous released version

1) Slack all user channels to announce new version, linking release notes
