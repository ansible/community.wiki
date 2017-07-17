*This document details Windows documentation updates we want to discuss/improve before integrating these changes in the official documentation. As a result this content is temporary in nature.*

## Windows paths
Ansible has 2 ways of specifying parameters: the YAML syntax and the key=value pair syntax.
Both behave differently in how they handle quoting and backslashes.

In Windows backslashes are often used as the path-delimiter so it nec special attention.

### YAML syntax (preferred)
When using the YAML syntax for your tasks, the rules are well-defined by the YAML standard.

- When using normal strings (without quotes), YAML will not consider the backslash an escape-character !
- When using single quotes, backslashes are retained as-is, escaping backslashes is not needed.
- When using double quotes, the backslash is considered an escape-character and therefor you need to escape the backslash (double backslash).

The YAML specification considers the following [escape-sequences](http://www.yaml.org/spec/current.html#id2517668):
- \U........  -- *8-digit hex escape*
- \u....      -- *4-digit hex escape*
- \x..        -- *2-digit hex escape*
- \N{...}     -- *Unicode character by name*
- \0, \\, \", \a, \b, \e, \f, \n, \N, \r, \t and \v  -- *Single character escape*
- \<TAB>, \<SPACE>, \<NBSP>, \<LNSP>, \<PSP>  -- *Special characters*

**NOTE:** It is recommended in Ansible playbooks to only quote strings when it is absolutely required by YAML. And if quotes are required, use single quotes as much as possible.

```yaml
GOOD
tempdir: C:\Windows\Temp

WORKS
tempdir: 'C:\Windows\Temp'
tempdir: "C:\\Windows\\Temp"

BAD, BUT WORKS
tempdir: C:\\Windows\\Temp
tempdir: 'C:\\Windows\\Temp'
tempdir: C:/Windows/Temp

FAILS
tempdir: "C:\Windows\Temp"
```

**NOTE:** Using trailing backslashes is not a problem in the YAML syntax, however when using double quotes a single backslash is still considered an escape character and as such quotes the ending double quote, so you need a double backslash obviously.

```yaml
GOOD
tempdir: C:\Windows\Temp\

WORKS
tempdir: 'C:\Windows\Temp\'
tempdir: "C:\\Windows\\Temp\\"

FAILS
tempdir: "C:\Windows\Temp\"
tempdir: "C:\\Windows\\Temp\"
```

**NOTE:** If you cannot avoid double quoting a windows path, you need to use double backslashes.

```yaml
vars:
   tc_home: C:\Tomcat
- name: add log4j configuration file to tomcat
  win_copy:
    src: log4j.xml
    dest: "{{tc_home}}\\lib\\log4j.xml"
```
**TODO:** Find a better example.

### Legacy key=value syntax
The legacy key=value syntax is used on the command-line for adhoc commands, or inside playbooks (not recommended). This syntax depends on the specific implementation in Ansible, and quoting (single, double) does not have any effect on how it is parsed by Ansible.

The Ansible key=value parser `parse_kv()` considers the following escape-sequences:
- \\, \', \", \a, \b, \f, \n, \r, \t and \v  -- *Single character escape*
- \U........  -- *8-digit hex escape*
- \u....      -- *4-digit hex escape*
- \x..        -- *2-digit hex escape*
- \N{...}     -- *Unicode character by name*

This means that the backslash is an escape character for some sequences, and it is usually safer to escape a backslash to avoid accidental escape sequences when using single backslashes.

**NOTE:** This syntax conforms to using strings with double quotes in YAML, except that the escape sequences slightly differ from YAML escape sequences.

#### From the shell
If you are using the `ansible` command using the `-a` or `-e` option to define parameters or variables, it is common that the whole argument is quoted.

```bash
GOOD
ansible WIN-TEST -m win_environment -a 'level=machine name=DOTHIS value=C:\\Windows\\system32;C:\\Windows;C:\\Windows\\System32\\Wbem;C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\' 
ansible-playbook promote-component.yml -e 'installer=B:\\artifacts\\components\\testComponent\\1.2.3.4\\testComponent.1.2.3.4.zip' -c local

BAD, BUT WORKS
ansible WIN-TEST -m win_environment -a 'level=machine name=DONTDOTHIS value=C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\V1.0\' 
ansible-playbook promote-component.yml -e 'installer=B:\Artifacts\components\TestComponent\1.2.3.4\TestComponent.1.2.3.4.zip' -c local

BAD
ansible WIN-TEST -m win_environment -a 'level=machine name=DONTDOTHIS value=C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\' 
ansible-playbook promote-component.yml -e 'installer=B:\artifacts\components\testComponent\1.2.3.4\testComponent.1.2.3.4.zip' -c local
```
The first bad example will create a broken path due to the `\v` (vertical tab).
The second bad example will fail because `\a` is the 'alert' sequence and `\t` is the 'tab' sequence.

#### From a playbook
Below an overview of what we would recommend, what also works and what will fail.

```ini
GOOD
tempdir=C:\\Windows\\Temp

WORKS
tempdir='C:\\Windows\\Temp'
tempdir="C:\\Windows\\Temp"

BAD, BUT WORKS
tempdir=C:\Windows\Temp
tempdir='C:\Windows\Temp'
tempdir="C:\Windows\Temp"
tempdir=C:/Windows/Temp

FAILS
tempdir=C:\Windows\temp
tempdir='C:\Windows\temp'
tempdir="C:\Windows\temp"
```

The failing examples will actually work fine in Ansible, however it will not do what one would expect as `tempdir` is considered to be `C:\Windows<TAB>emp`.


## Reorganize Windows docs
Time to split up the Windows documentation into various sections, as we want to document DSC usage with plenty of examples and best-practices:

- Getting started / Introduction
- Setting up Windows Hosts
- Authentication options
- Windows modules
- Desired State Configuration
- Best practices / Tips and tricks / Cookbook
- Development / WWG