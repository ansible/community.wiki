[![GitHub test issues](https://img.shields.io/github/issues/ansible/ansible/test.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:test)
[![GitHub test PRs](https://img.shields.io/github/issues-pr/ansible/ansible/test.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:test)

*This document lists actionable items discussed in meetings or on IRC.*

## Community effort (help welcome!)
Unless otherwise stated these items are tracked on the [[Progress|Testing: progress tracker]]

- Tests that use external dependencies rather than setting up their own infrastructure, and therefore are occasionally unstable
- List of important modules that don't have integration tests
- List of things that need unit tests (e.g libraries under module_utils)
- Reviewing [test_pull_requests](https://github.com/ansible/ansible/pulls?q=is%3Aopen+is%3Apr+label%3Atest_pull_requests) PRs
- Tracking and fixing instability issues

## Individual actions

- Tests to update to stop using [requirements.txt](https://github.com/ansible/ansible/blob/devel/test/runner/requirements/integration.txt) -- *shaps*
- Integrate Powershell coding style and syntax checking, coverage support -- *jborean93, mattclay*
  [#63](https://github.com/ansible/proposals/issues/63)
- Speed up Windows CI testing using own dedicated environment -- *nitzmahone, mattclay*
- Add Windows 2016 (and Windows 10 ?) test targets -- *nitzmahone, mattclay*
- Make httptester available for Windows VMs -- *mattclay*
- Testing ssh connection with flaky network [#17754](https://github.com/ansible/ansible/pull/17754) Maybe doable on AWS guests where we can force latency/packet loss
- Update `validate-modules` to check `lib/ansible/plugins/lookup/`

## Roadmap

- https://github.com/ansible/ansible/blob/devel/ROADMAP.rst