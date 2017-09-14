_I had a quick go at writing the windows paths info in a more prescriptive style below_


# Windows paths

Windows uses backslash `\` as the path separator.  Ansible, and YAML both consider backslash to have special meaning, so a little care is needed to construct valid Windows paths when using Ansible.

Use these guidelines to avoid problems when constructing Windows paths.

## Guidelines 

### In playbooks

    * Use YAML style key: value for module arguments (this is recommended for all playbooks), not the key=value style
    * Only quote Windows paths if you have to.
    * If you have to quote a Windows path, prefer using single quotes ' to double quotes "
    * If you cannot avoid double quoting a Windows path _make sure you use double backslashes_.
    
### When running `ansible` command to run a single module

The guidelines differ here, partly because the preferred YAML style is not available and module parameters can only be expressed as key=value pairs.

Any parameters passed via -a or -e will be treated as if double quoted - even if you pass the parameters inside single quotes.

    * Use double backslashes as the path separator for Windows paths
    
The guidelines above are the safest way to construct windows paths.
Note that some paths will 'work' without double quoting, but you will have to take care to avoid any of the escape sequences that Ansible considers, so it is safest to creating invalid paths and using double backslashes.  


## Examples
(examples from https://github.com/ansible/community/wiki/Windows%3A-documentation)


Further information
(the gory details re YAML spec and shell escape sequences from https://github.com/ansible/community/wiki/Windows%3A-documentation)

see also link to integration tests.


***

Suggestions.


Add something about where you can use %environment% values and how this can be useful workaround for tricky paths such as c:\Program Files (x86)\ - see comment here https://github.com/ansible/ansible/issues/30315#issuecomment-329328785