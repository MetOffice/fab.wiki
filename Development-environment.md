There are various ways to initialise a local environment to develop Fab, but we will collect the ones we are currently using here for now as a reference.  Longer term we expect to implement a more streamlined method for installation (e.g. a proper Conda manifest/recipe)

# Creating a development environment with Conda + pip

To create a new conda environment named `fab` with the required packages the following set of commands can be used:

`conda create -n fab python=3.8 flake8 pytest pytest-mock pytest-cov libclang python-clang mypy`

(and then activate the new environment with `conda activate fab`)

The system testing module `systest` is not available from `conda` so we install it with `pip` from within the environment:

`pip install systest`

And finally you will need to "install" your working copy of Fab using the `setup.py`:

`python setup.py install`

(you can also use `develop` rather than `install` which will point the environment directly at your working copy)