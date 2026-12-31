# tiles

Read `CLAUDE.md` first: it covers each tile, the build and the lockout hazard.

## Code Review Rules

### Do not lock the user out

- The Wireless debug tile is the way back when adb is lost. Treat anything that could stop it from turning wireless debugging on as P1.
- Treat a weaker SSH host key check or a private key that leaves the app as P1.

### Dependency updates

- For a major update, or a minor one below 1.0, read the release notes of every version in between and check each place `app/` uses the package.
- For an update to a GitHub Action, compare the inputs and outputs the files in `.github/` use with the new version, and check whether it needs another runner, Node version or token permission. Actions stay pinned to a full commit hash with the version in a comment.
- `flake.nix` pins the JDK, Gradle and the Android SDK. An update that needs a newer one of those also needs `flake.nix` changed.
- The Android Gradle Plugin, Gradle and Kotlin depend on each other. Check that the versions in the update are compatible.
