Releasing:

* Make an empty release commit: ``git commit --allow-empty -m 'RLS: 0.6'``
* Tag the commit using an annotated tag. ``git tag -a 0.6 -m "Version 0.6"``
* Push the RLS commit ``git push upstream master``
* Also push the tag! ``git push upstream --tags ``

Github Actions ([this workflow](https://github.com/pygeos/pygeos/actions/workflows/release.yml)) will
start building the source and binary distributions and after approx. 1 hour these will be pushed to Github and PyPI
automatically.

Further actions:

* update on conda-forge (should be done automatically once the github release is made)
* update docs on readthedocs (trigger any build, to trigger that the new tag / version gets added)
* send announcement (based on the github release notes)
