[![Github windows issues](https://img.shields.io/github/issues/ansible/ansible/windows.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:windows)
[![Github windows PRs](https://img.shields.io/github/issues-pr/ansible/ansible/windows.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:windows)
[![Windows agenda](https://img.shields.io/github/issues/detail/last-update/ansible/community/420.svg?label=agenda+update)](https://github.com/ansible/community/issues/420)
[![Windows pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/208.svg?label=pinboard+update)](https://github.com/ansible/community/issues/208)

*This document lists a number of open items anyone could help contributing with*

## Ideas / Issues to fix
| Done | Module / Element | Category | Comment |
|---|---|---|---|
| <ul><li>[ ] </li></ul> | All | PSLint errors | [list of ignored PSLint issues](https://github.com/ansible/ansible/blob/devel/test/sanity/pslint/ignore.txt)|
| <ul><li>[ ] </li></ul> | win_acl | Idempotency | jborean93 will work on this in 2.7/2.8 |
| <ul><li>[ ] </li></ul> | win_dotnet_ngen | Idempotency | |
| <ul><li>[ ] </li></ul> | win_iis_virtualdirectory | Idempotency | |
| <ul><li>[ ] </li></ul> | win_iis_website | Idempotency | [#25902](https://github.com/ansible/ansible/pull/25902) (@jborean93) |
| <ul><li>[ ] </li></ul> | win_owner | Idempotency | jborean93 will work on this in 2.7/2.8 - See comment on [#21385 (comment)](https://github.com/ansible/ansible/pull/21385) |
| <ul><li>[ ] </li></ul> | win_regmerge | Idempotency | |
| <ul><li>[ ] </li></ul> | win_robocopy | Idempotency | |
| <ul><li>[ ] </li></ul> | win_user | Idempotency | |
| <ul><li>[ ] </li></ul> | win_webipcmd | Idempotency | |
| <ul><li>[ ] </li></ul> | win_file| diff support | jborean93 will work on this in 2.7/2.8 |
| <ul><li>[ ] </li></ul> | win_regmerge| diff support | |
| <ul><li>[ ] </li></ul> | win_diskimage | Integration tests | |
| <ul><li>[ ] </li></ul> | win_dns_client | Integration tests | |
| <ul><li>[ ] </li></ul> | win_domain | Integration tests | |
| <ul><li>[ ] </li></ul> | win_domain_controller | Integration tests | |
| <ul><li>[ ] </li></ul> | win_file_version | Integration tests | |
| <ul><li>[ ] </li></ul> | win_iis_virtualdirectory | Integration tests | |
| <ul><li>[ ] </li></ul> | win_iis_webapplication | Integration tests | |
| <ul><li>[ ] </li></ul> | win_iis_website | Integration tests | [#25902](https://github.com/ansible/ansible/pull/25902) (@jborean93) |
| <ul><li>[ ] </li></ul> | win_robocopy | Integration tests | |
| <ul><li>[ ] </li></ul> | win_webipcmd | Integration tests | |
| <ul><li>[ ] </li></ul> | win_blockinfile | feature parity with python | vs blockinfile |
| <ul><li>[ ] </li></ul> | win_copy | feature parity with python | vs copy |
| <ul><li>[ ] </li></ul> | win_file | feature parity with python | vs file, <br /><ul><li>Managing links [#43060](https://github.com/ansible/ansible/issues/43060)</li><li>Managing file attributes (archive, hidden, ...)</li></ul> |
| <ul><li>[ ] </li></ul> | win_find | feature parity with python | vs find |
| <ul><li>[ ] </li></ul> | win_get_url | feature parity with python | vs get_url, **[#39587](https://github.com/ansible/ansible/issues/39587)** |
| <ul><li>[ ] </li></ul> | win_group | feature parity with python | vs group |
| <ul><li>[ ] </li></ul> | win_lineinfile | feature parity with python | vs lineinfile |
| <ul><li>[X] </li></ul> | win_stat | feature parity with python | vs stat |
| <ul><li>[ ] </li></ul> | win_template | feature parity with python | vs template |
| <ul><li>[ ] </li></ul> | win_uri | feature parity with python | vs uri, [#48629](https://github.com/ansible/ansible/issues/48629) |
| <ul><li>[ ] </li></ul> | win_user | feature parity with python | vs user |
| <ul><li>[ ] </li></ul> | win_xml | feature parity with python | vs xml |

## Open Pull requests
| Done | PR | Module/element | Activity status |
|---|---|---|---|
| <ul><li>[ ] </li></ul> | [58383](https://github.com/ansible/ansible/pull/58383) | win_domain_user | |
| <ul><li>[ ] </li></ul> | [58357](https://github.com/ansible/ansible/pull/58357) | win_domain_user | |
| <ul><li>[ ] </li></ul> | [58331](https://github.com/ansible/ansible/pull/58331) | win_netbios | |
| <ul><li>[ ] </li></ul> | [58483](https://github.com/ansible/ansible/pull/58483) | setup.ps1 | |
| <ul><li>[ ] </li></ul> | [58259](https://github.com/ansible/ansible/pull/58259) | windows_setup.rst | |
| <ul><li>[ ] </li></ul> | [58234](https://github.com/ansible/ansible/pull/58234) | win_domain_controller | |
| <ul><li>[ ] </li></ul> | [58225](https://github.com/ansible/ansible/pull/58225) | win_partition | |
| <ul><li>[ ] </li></ul> | [57918](https://github.com/ansible/ansible/pull/57918) | win_pester | |
| <ul><li>[ ] </li></ul> | [57641](https://github.com/ansible/ansible/pull/57641) | win_domain | |
| <ul><li>[ ] </li></ul> | [57662](https://github.com/ansible/ansible/pull/57662) | winrm, psrp | |
| <ul><li>[ ] </li></ul> | [57804](https://github.com/ansible/ansible/pull/57804) | win_acl | |
| <ul><li>[ ] </li></ul> | [58466](https://github.com/ansible/ansible/pull/58466) | win_find | |
| <ul><li>[ ] </li></ul> | [56196](https://github.com/ansible/ansible/pull/56196) | WIP - win_uri | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [55862](https://github.com/ansible/ansible/pull/55862) | PSLint | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [57281](https://github.com/ansible/ansible/pull/57281) | win_acl | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [57267](https://github.com/ansible/ansible/pull/57267) | win_firewall_rule | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [57901](https://github.com/ansible/ansible/pull/57901) | win_domain_user, win_domain_group | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [57902](https://github.com/ansible/ansible/pull/57902) | win_defrag | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [58090](https://github.com/ansible/ansible/pull/58090) | win_psmodule | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [49701](https://github.com/ansible/ansible/pull/49701) | WinRM | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [55013](https://github.com/ansible/ansible/pull/55013) | win_firewall_rule.py | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [56033](https://github.com/ansible/ansible/pull/56033) | win_iis_webapplication | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [50528](https://github.com/ansible/ansible/pull/50528) | win_iis_webapppool | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [45998](https://github.com/ansible/ansible/pull/45998) | win_iis_webhandler | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [51595](https://github.com/ansible/ansible/pull/51595) | win_disk_facts | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [50864](https://github.com/ansible/ansible/pull/50864) | win_package | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [56953](https://github.com/ansible/ansible/pull/56953) | win_domain_group_membership.ps1 | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [56547](https://github.com/ansible/ansible/pull/56547) | Link and IO C# utils | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [25902](https://github.com/ansible/ansible/pull/25902) | win_iis_website | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [56677](https://github.com/ansible/ansible/pull/56677) | win_pester | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [52586](https://github.com/ansible/ansible/pull/52586) | win_blockinfile | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [52243](https://github.com/ansible/ansible/pull/52243) | Added if for checking if the OU is existing and to avoid a cryptical  | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [43666](https://github.com/ansible/ansible/pull/43666) | Ansible.IO c# code | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [52391](https://github.com/ansible/ansible/pull/52391) | win_domain_member.ps1 | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [55109](https://github.com/ansible/ansible/pull/55109) | win_firewall_rule | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [54334](https://github.com/ansible/ansible/pull/54334) | win_domain_user  | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [56966](https://github.com/ansible/ansible/pull/56966) | WIP - win_format  | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [50417](https://github.com/ansible/ansible/pull/50417) | win_hyperv_guest | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [54759](https://github.com/ansible/ansible/pull/54759) | WIP - common util for web requests | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [54965](https://github.com/ansible/ansible/pull/54965) | WIP - Add unit testing with Pester for PowerShell modules | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [53148](https://github.com/ansible/ansible/pull/53148) | WIP win_find | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [56475](https://github.com/ansible/ansible/pull/56475) | win_compact | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [56967](https://github.com/ansible/ansible/pull/56967) | win_domain_computer | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [56445](https://github.com/ansible/ansible/pull/56445) | win_service | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [57577](https://github.com/ansible/ansible/pull/57577) | win_dns_client | Active after Mar 2019 |
| <ul><li>[ ] </li></ul> | [38356](https://github.com/ansible/ansible/pull/38356) | - | Inactive |
| <ul><li>[ ] </li></ul> | [23775](https://github.com/ansible/ansible/pull/23775) | - | Inactive |
| <ul><li>[ ] </li></ul> | [43574](https://github.com/ansible/ansible/pull/43574) | - | Inactive |
| <ul><li>[ ] </li></ul> | [32930](https://github.com/ansible/ansible/pull/32930) | - | Inactive |
| <ul><li>[ ] </li></ul> | [32930](https://github.com/ansible/ansible/pull/32930) | - | Inactive |
| <ul><li>[ ] </li></ul> | [40535](https://github.com/ansible/ansible/pull/40535) | - | Inactive |
| <ul><li>[ ] </li></ul> | [41002](https://github.com/ansible/ansible/pull/41002) | - | Inactive |
| <ul><li>[ ] </li></ul> | [45870](https://github.com/ansible/ansible/pull/45870) | - | Inactive |
| <ul><li>[ ] </li></ul> | [41105](https://github.com/ansible/ansible/pull/41105) | - | Inactive |
| <ul><li>[ ] </li></ul> | [45521](https://github.com/ansible/ansible/pull/45521) | - | Inactive |
| <ul><li>[ ] </li></ul> | [33978](https://github.com/ansible/ansible/pull/33978) | - | Inactive |
| <ul><li>[ ] </li></ul> | [31748](https://github.com/ansible/ansible/pull/31748) | - | Inactive |
| <ul><li>[ ] </li></ul> | [29170](https://github.com/ansible/ansible/pull/29170) | - | Inactive |
| <ul><li>[ ] </li></ul> | [28365](https://github.com/ansible/ansible/pull/28365) | - | Inactive |
| <ul><li>[ ] </li></ul> | [34998](https://github.com/ansible/ansible/pull/34998) | - | Inactive |
| <ul><li>[ ] </li></ul> | [49524](https://github.com/ansible/ansible/pull/49524) | - | Inactive |
| <ul><li>[ ] </li></ul> | [52211](https://github.com/ansible/ansible/pull/52211) | - | Inactive |