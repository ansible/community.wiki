# Understanding the Ansible Docs Build

There are many components to creating the Ansible documentation. This article attempts to start documenting some of these parts and pieces. It's a work in progress for sure, so don't take this all as proven fact just yet :-)

## make webdocs - what does it do?

Whether you are building locally, or triggering the internal to Red Hat build script that publishes to docs.ansible.com, the most common command you use is `make webdocs`.

Prior to Ansible 2.10, `make webdocs` was the main command to make all the documentation. In 2.10 and later, there are two commands:

* `make webdocs ANSIBLE_VERSION=[2.10,3,4]` - this chooses between building all the docs (for 2.10) or building the Ansible package docs for 3 or later. The main difference is 3 or later does not include `ansible-core` roadmap or porting guides. If you don't select a version, it chooses the latest available from `[ansible-build-data](https://github.com/ansible-community/ansible-build-data)`.
* `make coredocs` - Excludes network and scenario guides, and any Ansible package roadmap/porting guides.