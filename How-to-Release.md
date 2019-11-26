## How to Release 

- When a PR is approved, right before merging, rebase with master and increment the version number in [pubspec.yaml](https://github.com/PSPDFKit/pspdfkit-flutter/blob/master/pubspec.yaml) (see [example commit](https://github.com/PSPDFKit/pspdfkit-flutter/commit/c98b975de46303dd47c388ffcd2c3f89653e9e6e)).
- Update [CHANGELOG.md](https://github.com/PSPDFKit/pspdfkit-flutter/blob/master/CHANGELOG.md)
- Create a new release (and tag) with the new version (see https://github.com/PSPDFKit/pspdfkit-flutter/releases).
- Pull master on your local machine and publish (run `flutter pub publish`). 