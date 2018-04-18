# Versa developer notes

## Preparation

You need Github & PyPI update access.

You should also have pypandoc installed, if possible. On Debian-ish systems:

    sudo apt-get install pandoc
    #pandoc is Python 2.x only, so switch to a py2 VM, then:
    pip install pypandoc

Actually at present, until pandoc supports Python 3 we have to generate an RST README by hand and then paste it into setup.py, as discussed below.

## Release

    #Update README.md
    vi README.md
    #Generate RST from MD
    pandoc -t rst README.md > /tmp/README.rst 
    #Next copy the contents of /tmp/README.rst into the LONGDESC constant in setup.py
    #Upload to PyPI Test
    python setup.py sdist #Then check the contents of dist folder
    twine upload dist/* -r testpypi

Now check the [updated package page](https://testpypi.python.org/pypi/versa). For example if you're seeing raw RST description rather than HTML, it might be a [link whitelist issue](http://stackoverflow.com/questions/16367770/my-rst-readme-is-not-formatted-on-pypi-python-org).  Once it looks all good, proceed to the real release.

    #Upload to PyPI
    python setup.py sdist #Then check the contents of dist folder
    twine upload dist/*
    #Select tag name, update according to released version
    export RELEASETAG=v0.3.6 #This works for bash. Tweak to taste.

[Create release online](https://github.com/uogbuji/versa/releases)

## One-time step per developer: Preparation for pushing to PyPI

Assumes you use [testpypi](https://wiki.python.org/moin/TestPyPI) and so have set up `index-servers` in [`~/.pypirc`](https://packaging.python.org/tutorials/distributing-packages/#uploading-your-project-to-pypi)

    [distutils]
    index-servers=
        pypi
        testpypi

    [pypi]
    username = <your user name goes here>
    password = <your live password optionally goes here>

    [testpypi]
    repository = https://testpypi.python.org/pypi
    username = <your user name goes here>
    password = <your test password goes here>

## Obsolete release tagging/creation

    #Tag release
    git tag -am "Release of version $RELEASETAG" $RELEASETAG #Must be double, not single quotes
    #Push the tag to Github
    git push origin $RELEASETAG
    #Hmm how about git push --tags origin master ?
    #Bump version for next release
    vi tools/py/version.py
