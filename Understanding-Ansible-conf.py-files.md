Ansible builds three documentation sites out of a similar set of files. We make heavy use of the options within the Sphinx conf.py file.  Specifically, we have four conf.py files in the [sphinx_conf](https://github.com/ansible/ansible/tree/devel/docs/docsite/sphinx_conf) directory. The [docs/docsite/makefile](https://github.com/ansible/ansible/blob/devel/docs/docsite/Makefile) selects the correct `conf.py` file and simlinks it appropriately based on the docs build selected.

## 


## See also
[Ansible documentation release checklists](https://github.com/ansible/community/wiki/Ansible-documentation-release-checklists)
