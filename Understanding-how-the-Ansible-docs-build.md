# Understanding the Ansible Docs Build

There are many components to creating the Ansible documentation. This article attempts to start documenting some of these parts and pieces. It's a work in progress for sure, so don't take this all as proven fact just yet :-)

## Sphinx - The workhorse of it all
Ansible uses [Sphinx](https://www.sphinx-doc.org/en/master/index.html) to convert our rst files to html. Fairly straightforward, but the main file it uses to configure it all is [conf.py](https://github.com/ansible/ansible/blob/devel/docs/docsite/rst/conf.py). We won't repeat the [Sphinx conf.py documentation](https://www.sphinx-doc.org/en/master/usage/configuration.html?highlight=conf.py), but we do make use of a few items that we describe later in order to create two docsites from the ansible/ansible Github repository.

## make webdocs - What does it do?

Whether you are building locally, or triggering the internal to Red Hat build script that publishes to docs.ansible.com, the most common command you use is `make webdocs`.

Prior to Ansible 2.10, `make webdocs` was the main command to make all the documentation. In 2.10 and later, there are two commands:

* `make webdocs ANSIBLE_VERSION=[2.10,3,4]` - this chooses between building all the docs (for 2.10) or building the Ansible package docs for 3 or later. The main difference is 3 or later does not include `ansible-core` roadmap or porting guides. If you don't select a version, it chooses the latest available from [ansible-build-data](https://github.com/ansible-community/ansible-build-data).
* `make coredocs` - Excludes network and scenario guides, and any Ansible package roadmap/porting guides.

## make webdocs - How does it do it?

This level of detail is mostly for the curious or anyone who has to change what and how these commands work. Feel free to ignore.

Not ignoring? Okay, let's take a walk through Makefiles and some python code.

### Makefiles

In docs/docsite/ you'll see two makefiles:
* [Makefile](https://github.com/ansible/ansible/blob/devel/docs/docsite/Makefile) - sets up what `make webdocs` and `make coredocs` do at the highest level.
* Makefile.sphinx - sets up what [Sphinx](https://www.sphinx-doc.org/en/master/index.html) (the tool that converts our rst files to html) does.

There is also a section in the main [Ansible Makefile](https://github.com/ansible/ansible/blob/devel/Makefile#L269) `make webdocs` etc that allows you to run the `make` commands from the root directory instead of from `docs/docsite`. If you add some new variant on making the docs, consider if you should also add that variant to the main Ansible Makefile as well. Otherwise your new variant only works from `docs/docsite/

#### Docs Makefile

There's quite a lot in this Makefile, but let's start with the basics. Starting in Ansible 2.10, we need to create two separate docsites effectively from the same set of .rst files. To do this, we use a few Sphinx  and Makefile tricks:
* Use the `sphinx -c <path>` option for a separate `conf.py` file to control the docsites and some other parameters.
* Use exclude_pattern[] to exclude network, galaxy, and scenario guides and the individual porting guides and roadmap files from the appropriate sites. 
* Use symlinks in the Makefile to link index.rst from either ansible_index file for ansible or core_index.rst for core.


