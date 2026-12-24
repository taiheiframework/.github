# Contributing to the Taihei Framework

The Taihei Framework is a private family of Scala 3 libraries, made and maintained by Innovenso BV.
New versions are not published openly; earlier versions of two libraries are on Maven Central and,
for now, receive no updates.

## Bugs and questions

- **Questions**, and **bugs in a version from Maven Central**: write to hello@taihei.dev.
- **Bugs and ideas, with access to the library's repository**: open an issue there.
- **Security problems**: never open an issue. See [SECURITY.md](SECURITY.md).

For a bug, give a minimal reproduction: the library and version, the Scala version, the platform
(JVM or Scala.js), what you expected and what happened.

## Changing a library

This part is for those with access to its repository.

1. The library's README says what its build needs.
2. Keep the change focused: one bug or one feature.
3. Add tests that fail without your change, on both platforms where the library is
   cross-platform.
4. Run `make validate` and make sure it passes.

A change to a published API follows semantic versioning: a patch fixes, a minor adds, a major
breaks. If your change breaks binary or source compatibility, say so; it can only land in a major
release.

## Code of conduct

Everyone who takes part follows the [Code of Conduct](CODE_OF_CONDUCT.md). Report unacceptable
behaviour to hello@taihei.dev.
