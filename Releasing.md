# Get latest sources:

    $ git pull

# Change version in pymathics-natlang/pymathics/natlang/version.py

On Mathics3/pymathics-natlang master branch. For each release candidate:

update `__version__` in `pymathics/natlang/version.py`

    $ source pymathics/natlang/version.py # to set in POSIX shell
    $ echo $__version__

# Make release branch:

    $ git checkout -b release-$__version__
    $ git commit -m"Get ready for release $__version__" .


# Update Changes

    $ make ChangeLog

Update `CHANGES.rst` from `ChangeLog`

    $ make check
    $ git commit --amend .
    $ git push   # get CI testing going early

# Check package from github, then...

    $ get checkout master
	$ git pull origin HEAD

Todo: turn this into a script in `admin-tools`

    $ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest; pushd /tmp/gittest
    $ pyenv local pyston-2.3.4  # Use a version that is not the most recent
    $ pip install -e git+https://github.com/Mathics3/pymathics-natlang.git#egg=pymathics-natlang
    $ mathics
    In[1]:= LoadModule["pymathics.natlang"]
    Out[1]= pymathics.natlang
    In[2]:= Pluralize["try"]
    Out[2]= tries
    In[3]:= Pluralize["color"]
    Out[3]= colors
    In[4]= <Ctrl-D>

    $ pip uninstall pymathics.natlang
    $ popd

# Make packages and check

    $ ./admin-tools/make-dist.sh
    $ twine check dist/pymathics[-_]natlang-$__version__*

# Release on Github

Goto https://github.com/Mathics3/pymathics-natlang/releases/new

https://cloudconvert.com/rst-to-md can be used to change the CHANGES.rst section to markdown.

Now check the *tagged* release. (Checking the untagged release was previously done).

Todo: turn this into a script in `admin-tools`

    $ git pull # to pull down new tag
    $ pushd /tmp/gittest
    $ pip install -e git+https://github.com/Mathics3/pymathics-natlang.git@${__version__}#egg=pymathics-natlang
    $ mathics

    In[1]:= LoadModule["pymathics.natlang"]
    Out[1]= pymathics.natlang
    In[2]:= Pluralize["try"]
    Out[2]= tries

    $ pip uninstall pymathics-natlang
    $ popd

# Upload the release to PyPI

Upload it to PyPI with twine
```bash
$ twine upload dist/pymathics[_-]natlang-${__version__}*
```

# Post-Release

* Update docker setup
* Announce release on Google-Groups pages
  * https://groups.google.com/forum/#!forum/mathics-devel,
  * https://groups.google.com/forum/#!forum/mathics-users, and
  * https://groups.google.com/g/sage-develsage-users
* Update `__version__` to `NEXT_VERSION.dev0`
