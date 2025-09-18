# Look at the PyPI page for errors in documentation

Look at https://pypi.org/project/term_background/ and check over documentation. 

# Get latest sources:

    $ git pull

# Change version in term_background/version.py

Update `__version__` in `term_background/version.py`.


    $ source term_background/version.py # to set in POSIX shell
    $ echo $__version__
    $ git commit -m"Get ready for release $__version__" .
    $ export PYMODULE_NAME=term_background


# Update ChangeLog

    $ make ChangeLog
    $ codespell ChangeLog

Fix errors and rename to ``ChangeLog.spell-corrected``

    $ mv -v ChangeLog.orig ChangeLog
    $ diff -u ChangeLog ChangeLog.spell-corrected > ChangeLog-spell-corrected.diff

# Update ``Changes.rst`` from ``ChangeLog``

Update ``Changes.rst`` from ``ChangeLog``. Then::

    $ make check
    $ git commit --amend .
    $ git push   # get CI testing going early

# Make sure pyenv is running and check newer versions

    $ ./admin-tools/check-newest-versions.sh

# Python 3.6 to 3.10

    $ ./admin-tools/merge-for-3.6.sh
    $ git commit && git commit .
    $ make check
    $ ./admin-tools/check-3.6-3.11-versions.sh
    $ git push origin HEAD

# Python 3.3 to 3.5

    $ ./admin-tools/merge-for-3.3.sh
    $ make check
    $ ./admin-tools/check-3.3-3.5-versions.sh
    $ git push origin HEAD

# Python 3.0 to 3.2

    $ ./admin-tools/merge-for-3.0.sh
    $ make check-full
    $ admin-tools/check-3.0-3.2-versions.sh
    $ git push origin HEAD

# Python 2.4 to 2.7

    $ ./admin-tools/merge-for-2.4.sh
    $ make check-full
    $ . ./admin-tools/check-2.4-2.7-versions.sh
    $ git push origin HEAD

# Make packages and tag

Note that the order is from oldest to newest.

    $ admin-tools/make-dist-2.4-2.7.sh
    $ git tag release-python-2.4-$__version__
	$ pyenv local 3.12
    $ twine check dist/${PYMODULE_NAME}-$__version__*
    $ . ./admin-tools/make-dist-3.0-3.2.sh
    $ git tag release-python-3.0-$__version__
    $ . ./admin-tools/make-dist-3.3-3.5.sh
    $ git tag release-python-3.3-$__version__
    $ . ./admin-tools/make-dist-3.6-3.10.sh
    $ git tag release-python-3.6-$__version__
    $ . ./admin-tools/make-dist-newest.sh
    $ twine check dist/${PYMODULE_NAME}*.{whl,egg}

# Check package from GitHub

Todo: turn this into a script in `admin-tools`

	$ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest; pushd /tmp/gittest
	$ pyenv local 3.12.6 # Use a version that is not the most recent
	$ pip install -e git+https://github.com/rocky/shell-term-background.git#egg=${PYMODULE_NAME}
	$ python -m ${PYMODULE_NAME}
	$ pip uninstall term_background
	$ popd

# Release on GitHub

Goto https://github.com/rocky/shell-term-background/releases/new

Now check the *tagged* release. (Checking the untagged release was previously done).

Todo: turn this into a script in `admin-tools`

	$ git pull # to pull down the new tag
    $ pushd /tmp/gittest
	$ pip install -e git+https://github.com/rocky/shell-term-background.git@${__version__}#egg=${PYMODULE_NAME}
	$ python -m term_background
	$ pip uninstall term_background
	$ popd

# Upload the release to PyPI

Upload it to PyPI with twine
```bash
$ twine upload dist/${PYMODULE_NAME}-${__version__}*
```


# Post-Release

* Update `__version__` to `NEXT_VERSION.dev0`
