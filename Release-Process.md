This page describes all the steps that should be executed by the release cop in order to release a new version of the extension.

_Each release should be conducted only by the member who have required permissions. If you want to be added to the release rotation, please open a bug._

# Release Process

Let's assume for the rest of the document that one releasing version 1.2.3 (X.Y.Z). 

## Pre-release

Before conducting the release:

1. Create a branch 1.2.3

```
$ git branch 1.2.3
$ git checkout -b 1.2.3
```

2. Run all the tests
3. If (and only if) all the tests are passing, tag the commit with the tag v1.2.3

```
$ git tag -f v1.2.3
```
4. Push the tags
```
$ git push --tags
$ git push origin 1.2.3 
```

## Release

1. TODO update jupyterlab extensions
2. Release PyPI package

* You need to create an account on the [PyPI](https://pypi.org/) website and specify its details in the ~/.pypirc file:

```
[distutils]
index-servers = pypi

[pypi]
repository = https://upload.pypi.org/legacy/
username = <username>
password = <password>
```

* Install twine:

```
$ pip install twine
```

* Create some distributions in the normal way:

```
$ python setup.py sdist bdist_wheel
```

* Upload to PyPI:

```
$ twine upload dist/*
```

3. Release npm package

* You need to create an account on the [npmjs](https://www.npmjs.com/) website and log in:

```
npm login
```

* Install package:

```
npm install
```

* Publish package:

```
npm publish
```

4. TODO Write announcement

## Post Release

1. Update all the source code at master (where required) to the new version (in our example: 1.3.0)
1. Push changes