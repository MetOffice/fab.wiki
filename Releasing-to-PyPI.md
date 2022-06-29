# Making a release to PyPI

In order to create the release you will need the following Python packages installed:

  * setuptools
  * wheel
  * twine

Change into a working copy and check out the relevant revision.

To create the package use `python setup.py bdist bdist_wheel`. This will create `dist` which contains both a tar-ball and a "wheel" archive.

Use `python -m twine upload dist/*` to have these distribution files sent to PyPI.

