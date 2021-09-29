Status: **PLANNED**

*This is an uncommitted roadmap for 2021 till Dec (some things might get dropped or added over the period).* 

Feedback welcome in `#ansible-devtools` on IRC Libera.chat and in the [matrix room](https://matrix.to/#/#devtools:ansible.im)

## Ansible Devtools Working Group:

[Devtools Group](https://github.com/ansible/community/wiki/Ansible-developer-tools).

## Follow our progress:

[GitHub Project Board](https://github.com/orgs/ansible/projects/72).

### Ansible Language Server:
*. Complete migration to a new ansible-language-server repository
   https://github.com/ansible/ansible-language-server/pull/1

*. Setup CI and automate release process to npm
   https://github.com/ansible/ansible-language-server/pull/18
   https://github.com/ansible/ansible-language-server/issues/9

*. Add support for completion with execution-environments
   https://github.com/ansible/ansible-language-server/pull/42

*. Add support to provide diagnostics information with execution-environments

*. For diagnostic messages, if ansible-lint is not installed, provide diagnostics information by running ansible syntax check command 
   https://github.com/ansible/ansible-language-server/pull/5

*. Add sub-option completions support for tasks

*. Add task completion name to work with collection completions. Currently, module name completion is supported

### Ansible VSCode Client:
*. Use ansible-language-server as a backend to support language server protocol features
   https://github.com/ansible/vscode-ansible/pull/142

*. Complete the migration of the new vscode plugin
   https://marketplace.visualstudio.com/items?itemName=redhat.ansible

*. CI setup and automated release pipeline 

*. Provide a run entry point for ansible-playbook and ansible-navigator for playbook file with IDE browser
   https://github.com/ansible/vscode-ansible/pull/137

*. EE configuration options [Review]
   https://github.com/ansible/vscode-ansible/pull/200

*. Provide auto-completion for fully qualified collection name (FQCN) by default
   https://github.com/ansible/vscode-ansible/pull/196

### Ansible Navigator:

*. Add subcommand to run ansible-lint with local and execution-environment support
   https://github.com/ansible/ansible-navigator/issues/531

*. Add subcommand to run molecule with local and execution-environment support
   https://github.com/ansible/ansible-navigator/issues/532

*. Add an option to disable tls-verify for the EE pull
   https://github.com/ansible/ansible-navigator/issues/505	

*. Tasks names do not resolve variables
   https://github.com/ansible/ansible-navigator/issues/541

### Ansible lint:

*. Bug fixes [WIP] 

*. Supportability assessment
   1) Dependency matrix
   2) Packaging
   3) Collections and execution environment support
   4) Security considerations and so on

### Molecule:

*. Bug fixes [WIP]

*. Supportability assessment
   1) Dependency matrix
   2) Packaging
   3) Collections and execution environment support
   4) Security considerations and so on

### ansible-test:



