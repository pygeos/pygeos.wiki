Releasing:

* Make an empty release commit: ``git commit --allow-empty -m 'RLS: 0.6'``
* Tag the commit using an annotated tag. ``git tag -a 0.6 -m "Version 0.6"``
* Push the RLS commit ``git push upstream master``
* Also push the tag! ``git push upstream --tags ``
* Remove cythonized files: ``python setup.py clean``
* Create sdist: ``python setup.py sdist``
* Make github release (ensure to add the sdist as asset)

Packaging:

* update on conda-forge (should be done automatically once the github release is made)
* update pypi: ``twine upload dist/*``
* generate wheels (see https://github.com/pygeos/pygeos-wheels)
* update docs on readthedocs (trigger any build, to trigger that the new tag / version gets added)
* send announcement (based on the github release notes)
