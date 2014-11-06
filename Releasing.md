_This page is a guide to releasing new versions of Oscar.  It's documented as there are quite a few things to do._

These are the steps involved.

## Pre-release

### Ensure tests are passing

* Run them `./runtests.py`

* Check Travis

* Run tox to check all versions are working

        tox

### Lint

        ./lint.sh

### Translation strings

* Pull updates from Transifex (forcing download of all files) with:
      
        tx pull -a -f

* Update compiled message files and commit:

        make compiledmessages

### CSS

Build the CSS files from LESS using (it should match the committed CSS):

    make css

### Docs

Ensure the docs build correctly (without warnings):

    make docs

Ensure the release branch is enabled on readthedocs and the docs are building correctly there.

### Contributors

Update list of Oscar contributors:

    git log --format="%aN" | sort | uniq -c | sort -rn | awk '$1>=$THRESHOLD {$1=""; print $0}' | cut -d" " -f2- > AUTHORS

### Migrations

Ensure that any new migrations are correctly numbered (i.e. there are no apps with two migrations using the same   number).  You can view the migrations committed since a tag using:

    git log --name-status 0.3.. | grep migration 

Or just view all migrations:

    find . | grep migrations | grep 0

Ensure that the User model isn't hard-coded in any of the migrations. You can either do the manual process below or try [swapify](https://github.com/elbaschid/swapify).

    ack-grep --noignore-dir=south_migrations "'auth.[uU]ser'"

The following commands can be used to do most of the necessary work if matches are found. You still need to add the import ``from oscar.core.compat import AUTH_USER_MODEL, AUTH_USER_MODEL_NAME`` to changed files.

    find . -type f -name 00*.py -path "*/south_migrations/*" | xargs sed -i "s/u'auth.user':/AUTH_USER_MODEL:/g" &&
    find . -type f -name 00*.py -path "*/south_migrations/*" | xargs sed -i "s/u\"orm\['auth.User'\]\"/u\"orm['{0}']\".format(AUTH_USER_MODEL)/g" &&
    find . -type f -name 00*.py -path "*/south_migrations/*" | xargs sed -i "s/'object_name': 'User'/'object_name': AUTH_USER_MODEL_NAME/g" &&
    find . -type f -name 00*.py -path "*/south_migrations/*" | xargs sed -i "s/to=orm\['auth.User'\]/to=orm[AUTH_USER_MODEL]/g"

## Release

Make a commit that bumps the version number to ``final``, and tag that commit, e.g.:

    $ git tag <version, e.g 1.0>

Push the branch and the tag:

    $ git push
    $ git push origin -t <tag name, e.g 1.0>

Release both a source distribution and a wheel to PyPi:

    $ pip install --upgrade pip wheel
    $ ./setup.py sdist bdist_wheel upload 

## Post-release

* Tweet about it via @django_oscar
* Email mailing list with link to release notes
* Update readthedocs to use the new version as the latest (only relevant for major version bumps)
* Update Google Drive stats
* Update oscarcommerce.com (if appropriate)
* Clean up remote branches that are no longer needed.  Delete with:
    
        git push origin :branch-to-delete

* Merge release branch back into master
* Update ReadTheDocs branches
* Bump the Oscar version on master, and add release notes for the new version. Onwards!


Have a banana!