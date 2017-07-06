*This document details Windows documentation updates we want to discuss/improve before making the change upstream.*

## Windows paths
### YAML syntax
When using the YAML syntax for your tasks, the rules are well defined by the YAML standard.

- When using normal strings (without any quotes), YAML will not consider the backslash an escape-character !
- When using single quotes, backslashes are retained as-is, escaping backslashes is not needed.
- When using double quotes, the backslash is considered an escape-character and therefor you need to escape the backslash.

It is recommended in YAML to only quote strings when it is absolutely required by YAML. And if quotes are required, to using single quotes if possible.

```yaml
BEST
tempdir: C:\Windows\Temp

GOOD
tempdir: 'C:\Windows\Temp'
tempdir: "C:\\Windows\\Temp"

BAD, BUT WORKS
tempdir: C:\\Windows\\Temp
tempdir: 'C:\\Windows\\Temp'
tempdir: C:/Windows/Temp

FAILS
tempdir: "C:\Windows\Temp"
```

### Legacy key=value syntax
The legacy key=value syntax is more complicated, because it depends on when it is used.

#### From the shell
If you are using the `ansible` command using the `-a` or `-e` option to define parameters or variables, it is common that the whole argument is quoted, this impacts how the string is interpreted.

EXAMPLES TO FOLLOW

#### From a playbook
In a playbook the syntax conforms to using strings with double quotes in YAML. This means that the backslash is an escape character, and to produce a real backslash you have to escape it (so double backslashes).

```shell
BEST
tempdir=C:\Windows\Temp

GOOD
tempdir='C:\Windows\Temp'
tempdir="C:\Windows\Temp"

FAILS
tempdir=C:\\Windows\\Temp
tempdir='C:\\Windows\\Temp'
tempdir="C:\\Windows\\Temp
```

NOTE: We will have to create integration tests to check that the behaviour conforms to these docs.

## Reorganize Windows docs
Time to split up the Windows documentation into various sections, as we want to document DSC usage with plenty of examples and best-practices:

- Getting started / Introduction
- Authentication options
- Windows modules
- Desired State Configuration
- Best practices / Tips and tricks / Cookbook
- Development / WWG