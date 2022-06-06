### Branches
There are two main branches in this repository:
#### Main 
The development branch. All features will be merged into main before they can move up to `stable`. Releases from `main` will be marked with the **prerelease** badge. 

#### Stable
The stable release branch. Builds from `unstable` and `release` will be merged into `stable` once all planned features are complete and passing tests. Releases from `stable` will be released on `crates.io`.

### Version Naming
Versions will follow the scheme of `major release` . `minor release` . `patch`, with an optional postfix designating pre-release status such as `-rc` for release candidate builds (from the `main` branch) and `-unstable` for testing builds.

Example: `0.1.0-unstable`