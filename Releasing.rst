=================================================
Making a Mathics3 Module Natural-Language Release
=================================================

*Note: This package depends on ``mathics-core``, so if that needs a release too, do that before this.*

If there is a newer release of mathics-core, update ``.github/workflows`` to use from PyPI rather than from github.

Check to see if we use newer releases of numpy, sympy, scipy, etc.

Look over https://pypi.org/project/Mathics3-Module-nltk to see that the page renders properly. Update or fix if necessary.


.. code::

    $ PACKAGE="Mathics3-Module-nltk"
    $ root_dir="pymathics/natlang"

Edit ``${root_dir}/version.py``

.. code::

    $ source ${root_dir}/version.py # to set in POSIX shell
    $ echo $__version__

Create a new branch
===================

.. code:: bash

    $ git checkout -b release-$__version__
    $ git commit -m"Get ready for release $__version__" .

If ChangeLog has spelling typos, make the corrections and:

.. code:: bash

    $ mv -v ChangeLog ChangeLog-spell-corrected
    $ cp -vp ChangeLog.orig ChangeLog
    $ diff -u ChangeLog ChangeLog-spell-corrected > ChangeLog-spell-corrected.diff

If the diff looks like it captures the corrections::

.. code:: bash

    $ diff -u ChangeLog ChangeLog.spell-corrected > ChangeLog-spell-corrected.diff
    $ make ChangeLog


And see that everything patches fine.

Update ``CHANGES.rst`` from ``ChangeLog``

.. code:: bash

    $ make -j3 check
    $ git commit --amend .
    $ git push -u origin HEAD # get CI testing going early



Update Changes
==============

.. code:: bash

    $ make ChangeLog
    $ codespell ChangeLog
    # Fix errors and rename to ChangeLog.spell-corrected
    $ mv -v ChangeLog.orig ChangeLog
    $ diff -u ChangeLog ChangeLog.spell-corrected > ChangeLog-spell-corrected.diff



If there are errors, fix the errors and:

.. code:: bash

    $ mv -v ChangeLog ChangeLog.spell-corrected
    $ mv -v ChangeLog.orig ChangeLog
    $ diff -u ChangeLog ChangeLog.spell-corrected > ChangeLog-spell-corrected.diff

Update ``CHANGES.rst`` from ``ChangeLog``

::

    $ make check
    $ git commit --amend .
    $ git push -u origin HEAD # get CI testing going early

Check Python versions
======================

.. code::

   $ ./admin-tools/check-versions.sh

Merge release
=============

Go to GitHub and merge the release into the master branch.

Then...

.. code::bash
::

    $ git checkout master
    $ git pull

If we are tracking an API change, check ``.github/workflows`` to see if we can use PyPI packages instead of GitHub repositories.


Check the package from GitHub.
==============================

TODO: turn this into a script in ``admin-tools``

.. code::bash

    $ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest; pushd /tmp/gittest
    $ pyenv local 3.12.10 # Use a version that is not the most recent
    $ pip install -e git+https://github.com/Mathics3/${PACKAGE}.git#egg=${PACKAGE}[full]
    $ mathics3 -c 'LoadModule["pymathics.natlang"]; Pluralize["try"]'
    $ pip uninstall ${PACKAGE}
    $ popd

Make packages and check
=======================

.. code::bash

    $ bash ./admin-tools/make-dist.sh
    $ twine check dist/mathics3_module_nltk-$__version__*

Go over what is in the ``dist`` directory, and remove unnecessary files in ``dist``.

.. code:: bash

    $ tar -tvf ../dist/mathics3_module_nltk-${__version}.tar.gz

Try out the wheel in a separate Python version

.. code:: bash

    $ cd dist
    $ pyenv local *not_currenv_python*
	$ pip install mathics3_module_nltk-${__version__}-py3-none-any.whl
	$ cd ..

Release on GitHub
=================

Go to https://github.com/Mathics3/Mathics3-Module-nltk/releases/new

https://cloudconvert.com/rst-to-md can be used to change the CHANGES.rst
section to markdown.

Now check the *tagged* release. (Checking the untagged release was
previously done).

TODO: turn this into a script in ``admin-tools``

.. code:: bash

    $ git pull # to pull down the new tag
    $ pushd /tmp/gittest
    $ pip install -e git+https://github.com/Mathics3/${PACKAGE}.git@${__version__}#egg=${PACKAGE}[full]
    $ mathics3 -c 'LoadModule["pymathics.natlang"]; Pluralize["try"]'
    $ pip uninstall ${PACKAGE}
    $ popd

Upload the release to PyPI.
==========================

Upload it to PyPI with ``twine``:

.. code::bash

    $ twine upload --verbose dist/*-${__version__}*{whl,gz}

Move dist files to save
========================

.. code::bash

    $ [[ ! -d dist/uploaded ]] || mkdir dist/uploaded
    $ mv -v dist/$PACKAGE*{whl,gz} dist/uploaded/


Post-Release
============

    Add 1 to the release number of the version in ``${PACKAGE}/version.py``; also append "dev0".
