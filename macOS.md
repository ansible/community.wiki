[![Github macos issues](https://img.shields.io/github/issues/ansible/ansible/macos.svg?label=macos+issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:macos)
[![Github macos PRs](https://img.shields.io/github/issues-pr/ansible/ansible/macos.svg?label=macos+PRs)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:macos)
# macOS Working Group
*The macOS Working Group collaborates on macOS and macOS-related technologies in Ansible.*

## News
- macOS works out of the box with most of the standard Unix modules.
- **We formed a Working Group to improve the macOS-specific support in Ansible.**
- We have [a macOS pinboard](https://github.com/ansible/community/issues/432), subscribe to it to stay informed!
- There is no automated testing infrastructure for macOS yet, individual testing by contributors/users is critical.
  This is why we need [integration tests](https://docs.ansible.com/ansible/latest/dev_guide/testing_integration.html) for every macOS module.

## Community
| Name             | GitHub (+ IRC)                                  | Affiliation     |
|:-----------------|:------------------------------------------------|:----------------|
| Dag Wieers       | [dagwieers](https://github.com/dagwieers) / dag | Independent     |

*Add yourself to this list if you want to help out reviewing issues/PRs and discuss future roadmaps.*

## Ideas
- Add **See Also** sections to macOS modules referring related modules and websites
- Add macOS documentation (cfr. [intro_bsd](https://docs.ansible.com/ansible/devel/user_guide/intro_bsd.html))
  [#16178](https://github.com/ansible/ansible/issues/16178)
- Fixes to existing modules to add macOS support
- Improvements to macOS-specific facts

## Action plan

### v2.8 release
- New macOS modules:
  - **homebrew_bundle** -- @danieljaouen
    [#46401](https://github.com/ansible/ansible/pull/46401)
  - **macos_pref** -- @kinglouie
    [#35683](https://github.com/ansible/ansible/pull/35683)
- Add missing integration tests to existing modules:
  - [macports](https://docs.ansible.com/ansible/devel/modules/macports_module.html),
    [homebrew](https://docs.ansible.com/ansible/devel/modules/homebrew_module.html),
    [homebrew_cask](https://docs.ansible.com/ansible/devel/modules/homebrew_cask_module.html)
    [homebrew_tap](https://docs.ansible.com/ansible/devel/modules/homebrew_tap_module.html)
- Review open pull-requests --
  [[open PRs|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:macports]]
- Review open issues --
  [[open issues|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:macports]]

### future
- **TBD**

## Links
- **TBD**