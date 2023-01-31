# Releasing Fab

Releases usually come in 3 different levels: Major, minor and patch. These are reflected by the numbers in the version identifier: `x.y.z`.

Major releases change the `x` value and are for API breaking changes.

Minor releases change the `y` value and are for new features.

Patch releases change the `z` value and are for bug fixes.

Obviously each level of release may also include features from lower levels. So a minor release may also include bug fixes and major releases may include new featues.

## Make a Release

  * Create a release branch
  * Update the version information
  * Create a release tag from the branch
  * Announce the release in the discussion fora

## Releasing to PyPI

In order to create the release you will need the following Python packages installed:

  * setuptools
  * wheel
  * twine

Change into a working copy and check out the relevant revision.

To create the package use `python setup.py bdist bdist_wheel`. This will create `dist` which contains both a tar-ball and a "wheel" archive.

Use `python -m twine upload dist/*` to have these distribution files sent to PyPI.

