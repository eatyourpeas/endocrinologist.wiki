## Creating A Release

1. **Update the version name** using semver in `pubspec.yml`.
   Note the version **number** (which appears after the '+' in `pubspec.yml` eg v1.0.0+3) is ignored if deployed through CI. Here the Github     Run number is used instead to ensure new values are always used on the App Store and Google Play.
2. Ideally for each new change, create a new branch and merge this into main. This means on creation of a new release, all the previous pull requests contributing to the new release can be gathered into the release notes
3. In the Github `<> Code` tab select `releases` and create a new release and tag (this must be unique).
4. Create release notes (there is a button that automatically generates these)
5. If there are different updates in iOS or Android, give each of these different headings
6. If deploying only to Google Play, put `[ANDROID_ONLY]` in the release note
7. If deploying only to iOS App Store, put `[IOS_ONLY]` in the release note
8. If deploying to both Google Play and iOS App Store, this is the default. No need to add anything to the release note.

Currently the github action is not set to deploy to production. For android, it is set to internal testing, and for iOS for testflight.