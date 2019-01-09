[![Github solaris issues](https://img.shields.io/github/issues/ansible/ansible/solaris.svg?label=solaris+issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:solaris)
[![Github solaris PRs](https://img.shields.io/github/issues-pr/ansible/ansible/solaris.svg?label=solaris+PRs)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:solaris)
# Solaris Working Group
*The Solaris Working Group collaborates on Solaris and Solaris-related technology (incl. SunOS, Illumos, SmartOS) in Ansible.*

## News
- **We are forming a new Working Group to improve the Solaris support in Ansible.**
- There is no automated testing infrastructure for Solaris yet, individual testing by contributors/users is critical.
  This is why we need integration tests for every Solaris module.

## Community
- [Dag Wieers](https://github.com/dagwieers) (@dagwieers)

## Action plan

### v2.8 release
- New AIX modules:
  - aix_chsec -- @molekuul
    [#49057](https://github.com/ansible/ansible/pull/49057)
  - aix_devices -- @kairoaraujo
    [#32290](https://github.com/ansible/ansible/pull/32290)
  - aix_efix -- @molekuul
    [#49058](https://github.com/ansible/ansible/pull/49058)
  - aix_facts -- @molekuul
    [#49062](https://github.com/ansible/ansible/pull/49062) &rarr; *Should go into default setup*
- Add missing integration tests to existing modules:
  - TBD
- Review open pull-requests --
  [[open PRs|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:solaris]]
- Review open issues --
  [[open issues|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:solaris]]

### future
- **TBD**