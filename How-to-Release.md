## How to Release 

- When a PR is approved, right before merging, rebase with master and increment the version number in [pubspec.yaml](https://github.com/PSPDFKit/pspdfkit-flutter/blob/master/pubspec.yaml) (see [example commit](https://github.com/PSPDFKit/pspdfkit-flutter/commit/cc3b5deedd200e056011e8d3bbbacddae24818ec)).
- Update [CHANGELOG.md](https://github.com/PSPDFKit/pspdfkit-flutter/blob/master/CHANGELOG.md)
- Create a new release (and tag) with the new version (see https://github.com/PSPDFKit/pspdfkit-flutter/releases).
- Pull master on your local machine and publish (run `flutter pub pub publish`). 