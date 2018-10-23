# Best practices

New modules are already well sanity checked. As
existing modules are updated, we expect significant
changes to also include meeting of the sanity checks.

Changes for existing modules would be:
* Meet the Module Developer Checklist - https://docs.ansible.com/ansible/latest/dev_guide/developing_modules_best_practices.html
* Pass the Ansible test suite - 
   - python coding standard
   - documentation expectations
* Make better use of built in functions for
  argument checking
* Have [integration tests](https://github.com/ansible/ansible/tree/devel/test/integration/targets)
* Work with `--check` ([check mode](http://docs.ansible.com/ansible/latest/playbooks_checkmode.html#check-mode-dry-run)).
