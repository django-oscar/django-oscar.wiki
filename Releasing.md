These are the steps involved:

Before pushing to PyPI:
* Make sure the tests pass (obviously)
* Update the CHANGELOG with details of the new release, including any relevant upgrading notes

Push to PyPI:

    ./setup.py sdist upload

Post-release:
* Tweet about it
* Email mailing list with link to release notes
* Update readthedocs to use the new version as the latest (only relevant for major version bumps)
* Update Google Drive stats
* Update oscarcommerce.com
* Clean up remote branches that are no longer needed.  Delete with:

    git push origin :branch-to-delete
