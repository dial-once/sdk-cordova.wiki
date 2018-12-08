## Prerequisites
 - Get release approvement and It's release time now! 😎 
 - Write access to https://github.com/dial-once/sdk-cordova
 - [Set up git flow for sdk-cordova](https://github.com/dial-once/contributing-guidelines/blob/master/README.md#git-flow-set-up)
 - Account with access to [cordova-plugin-dialonce](https://www.npmjs.com/package/cordova-plugin-dialonce) on http://npmjs.org/

## Release SDK
 - If milestone wasn't created before, create it:
   - Based on tasks which was done decide is this [minor, major or patch](https://docs.npmjs.com/cli/version) release.
   - !!! Don't use `nano` section in version, because you will get unexpected result, example: `2.6.13.1` -> `2.6.1-3.1`
   - Decide what is a new version (I will use `$SDK_VERSION` below) based on type of release update specific section of the `$SDK_VERSION`, Example: `1.2.0`
 - Switch to `develop` branch on [`sdk-cordova`](https://github.com/dial-once/sdk-android) project: `git checkout develop`
 - Make sure that current stage of build good
   - Check last CI build (it should be success)
   - Run `make build` to double-check
   - Start `Genymotion` emulator & run `make test`
     - Make sure that all tests passed
 - Start releasing: `git flow release start $SDK_VERSION`
   ```
   Switched to a new branch 'release/1.2.0'

   Summary of actions:
    - A new branch 'release/1.2.0' was created, based on 'develop'
    - You are now on branch 'release/1.2.0'

   Follow-up actions:
    - Bump the version number now!
    - Start committing last-minute fixes in preparing your release
    - When done, run:

        git flow release finish '1.2.0'
   ```
 - Update version in `package.json`
 - Update version of dependency in `src/android/dialonce.gradle`
 - Update version in `plugin.xml` for `/@plugin` xpath
 - Commit updated version 
   - `git add package.json src/android/dialonce.gradle plugin.xml`
   - `git commit -m "Bump version to $SDK_VERSION"`
   ```
   [release/1.2.0 7bb6f5b] Bump version to 1.2.0
    1 file changed, 1 insertions(+), 1 deletions(-)
   ```
 - Run `make build` to rebuild SDK with new version 
 - Finish releasing: `git flow release finish '$SDK_VERSION'`
 - Push all changes to remote:
   - `git push origin master --tags`
   - `git push origin develop --tags`
 - Wait for CI
 - Create release `on github` 
   - Select tag `$SDK_VERSION`
   - And type name `v$SDK_VERSION` in field below
   - Write release manifest based on issues from milestone & or if this just update of dependencies not about current version of SDK
 - Update `#releases` in slack
   - `sdk-cordova@$SDK_VERSION` released ! https://github.com/dial-once/sdk-cordova/releases/tag/$SDK_VERSION | https://www.npmjs.com/package/cordova-plugin-dialonce
 - Publish SDK to `npmjs.org` by
   - `npm login` (type your user, password and email)
   - `npm publish .`<sup>[1]</sup>
   ```
   + cordova-plugin-dialonce@$SDK_VERSION
   ```
 - Check that update available on https://www.npmjs.com/package/cordova-plugin-dialonce

### Notes

[1] Be careful with `npm publish .` because npmjs.org may be unavailable sometimes and there is not possible to rollback release