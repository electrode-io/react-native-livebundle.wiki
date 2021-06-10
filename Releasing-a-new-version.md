To release a new version of `react-native-livebundle`

- Bump the version manually in `package.json` and push to master as a single commit with message "vX.X.X" where X.X.X is the new version to be published _(the one set in `package.json`)_.
- Create a git tag "vX.X.X" where X.X.X is the new version to be published _(the one set in `package.json`)_ and push the tag to the repository. This will trigger a GitHub action that will take care of publishing this new version to npm.