# Get latest sources:

    $ git pull

# Change version in term_background/version.py

Update `__version__` in `term_background/version.py`.


    $ source term_background/version.py # to set in POSIX shell
    $ echo $__version__
    $ git commit -m"Get ready for release $__version__" .


# Update Changes

    $ make ChangeLog

Update `NEWS.md` from `ChangeLog`.


    $ make check
    $ git commit --amend .
    $ git push   # get CI testing going early

http://rst.ninjs.org/ can be used for checking the RsT.

# Check package from github

Todo: turn this into a script in `admin-tools`

	$ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest; pushd /tmp/gittest
	$ pyenv local 3.7.7  # Use a version that is not the most recent
	$ pip install -e git://github.com/rocky/shell-term-background.git#egg=term-background
	$ python -m term_background
	$ popd

# Make packages and check

    $ (cd ./admin-tools && bash ./make-dist.sh)
	$ twine check dist/term_background-$__version__*

# Release on Github

Goto https://github.com/rocky/shell-term-background/releases/new

Now check the *tagged* release. (Checking the untagged release was previously done).

Todo: turn this into a script in `admin-tools`

	$ git pull # to pull down new tag
    $ pushd /tmp/gittest
	$ pyenv local 3.7.7 # Use a version that is not the most recent
	$ pip install -e git://github.com/rocky/shell-term-background.git@${__version__}#egg=term-background
	$ python -m term_background
	$ popd

# Upload the release to PyPI

Upload it to PyPI with twine
```bash
$ twine upload dist/term_background-${__version__}*
```


# Post-Release

* Update `__version__` to `NEXT_VERSION.dev0`
