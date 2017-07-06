*This document details Windows documentation updates we want to discuss/improve before making the change upstream.*

## Windows paths
Ansible has 2 ways of specifying parameters: the YAML syntax and the key=value pair syntax.
Both behave differently in how they handle quoting and backslashes.

### YAML syntax (preferred)
When using the YAML syntax for your tasks, the rules are well-defined by the YAML standard.

- When using normal strings (without quotes), YAML will not consider the backslash an escape-character !
- When using single quotes, backslashes are retained as-is, escaping backslashes is not needed.
- When using double quotes, the backslash is considered an escape-character and therefor you need to escape the backslash (double backslash).

**NOTE:** It is recommended in YAML to only quote strings when it is absolutely required by YAML. And if quotes are required, use single quotes as much as possible.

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
tempdir: "C:\\Windows\\Temp\"
```

**NOTE:** If you cannot avoid double quoting a windows path, you need to use double backslashes. TODO find better example.

```yaml
vars:
   tc_home: C:\Tomcat
- name: add log4j configuration file to tomcat
  win_copy:
    src: log4j.xml
    dest: "{{tc_home}}\\lib\\log4j.xml"
```

### Legacy key=value syntax
The legacy key=value syntax is more complicated, because it depends on when it is used.

#### From the shell
If you are using the `ansible` command using the `-a` or `-e` option to define parameters or variables, it is common that the whole argument is quoted, this impacts how the string is interpreted.

When using `bash` shell, the following characters inside quotes have special meanings (see `man bash` and search for `Quoting` for details) and need to be avoided.  
\a, \b, \e, \E, \f, \n, \r, \t, \v, \0, \x, \u

```bash
GOOD
ansible WIN-TEST -m win_environment -a 'level=machine name=DONTDOTHIS value=C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\' 

ansible-playbook promote-component.yml -e 'installer=B:\Artifacts\components\testComponent\1.2.3.4\testComponent.1.2.3.4.zip' -c local

BAD
ansible WIN-TEST -m win_environment -a 'level=machine name=DONTDOTHIS value=C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\' 

ansible-playbook promote-component.yml -e 'installer=B:\artifacts\components\testComponent\1.2.3.4\testComponent.1.2.3.4.zip' -c local
```
The first bad example will create a broken path due to the \v (vertical tab), the second will fail because \a is the 'alert' sequence.  With the exception of \E these can be avoided by using an upper case letter.

#### From a playbook
In a playbook the syntax conforms to using strings with single quotes in YAML. This means that the backslash is NOT an escape character, and a backslash always produces a normal backslash.

```shell
GOOD
tempdir=C:\Windows\Temp

WORKS
tempdir='C:\Windows\Temp'
tempdir="C:\Windows\Temp"

FAILS
tempdir=C:\\Windows\\Temp
tempdir='C:\\Windows\\Temp'
tempdir="C:\\Windows\\Temp
```

**TODO:** We will have to create integration tests to check that the behaviour conforms to these docs.

## Reorganize Windows docs
Time to split up the Windows documentation into various sections, as we want to document DSC usage with plenty of examples and best-practices:

- Getting started / Introduction
- Setting up Windows Hosts
- Authentication options
- Windows modules
- Desired State Configuration
- Best practices / Tips and tricks / Cookbook
- Development / WWG