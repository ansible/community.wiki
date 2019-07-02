[![Github windows issues](https://img.shields.io/github/issues/ansible/ansible/windows.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:windows)
[![Github windows PRs](https://img.shields.io/github/issues-pr/ansible/ansible/windows.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:windows)
[![Windows agenda](https://img.shields.io/github/issues/detail/last-update/ansible/community/420.svg?label=agenda+update)](https://github.com/ansible/community/issues/420)
[![Windows pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/208.svg?label=pinboard+update)](https://github.com/ansible/community/issues/208)

*This document lists a number of open items anyone could help contributing with*

## Ideas / Issues to fix
| Module / Element | Category | Comment |
|---|---|---|
| All | PSLint errors | [list of ignored PSLint issues](https://github.com/ansible/ansible/blob/devel/test/sanity/pslint/ignore.txt)|
| win_acl | Idempotency | jborean93 will work on this in 2.7/2.8 |
| win_dotnet_ngen | Idempotency | |
| win_iis_virtualdirectory | Idempotency | |
| win_iis_website | Idempotency | [#25902](https://github.com/ansible/ansible/pull/25902) (@jborean93) |
| win_owner | Idempotency | jborean93 will work on this in 2.7/2.8 - See comment on [#21385 (comment)](https://github.com/ansible/ansible/pull/21385) |
| win_regmerge | Idempotency | |
| win_robocopy | Idempotency | |
| win_user | Idempotency | |
| win_webipcmd | Idempotency | |
| win_file| diff support | jborean93 will work on this in 2.7/2.8 |
| win_regmerge| diff support | |
| win_diskimage | Integration tests | |
| win_dns_client | Integration tests | |
| win_domain | Integration tests | |
| win_domain_controller | Integration tests | |
| win_file_version | Integration tests | |
| win_iis_virtualdirectory | Integration tests | |
| win_iis_webapplication | Integration tests | |
| win_iis_website | Integration tests | [#25902](https://github.com/ansible/ansible/pull/25902) (@jborean93) |
| win_robocopy | Integration tests | |
| win_webipcmd | Integration tests | |
| win_blockinfile | feature parity with python | vs blockinfile |
| win_copy | feature parity with python | vs copy |
| win_file | feature parity with python | vs file, <br /><ul><li>Managing links [#43060](https://github.com/ansible/ansible/issues/43060)</li><li>Managing file attributes (archive, hidden, ...)</li></ul> |
| win_find | feature parity with python | vs find |
| win_get_url | feature parity with python | vs get_url, **[#39587](https://github.com/ansible/ansible/issues/39587)** |
| win_lineinfile | feature parity with python | vs lineinfile |
| win_template | feature parity with python | vs template |
| win_uri | feature parity with python | vs uri, [#48629](https://github.com/ansible/ansible/issues/48629) |
| win_xml | feature parity with python | vs xml |

## Open Pull requests
| PR | Module/element | Activity status |
|---|---|---|
| [58383](https://github.com/ansible/ansible/pull/58383) | win_domain_user | |
| [58357](https://github.com/ansible/ansible/pull/58357) | win_domain_user | |
| [58331](https://github.com/ansible/ansible/pull/58331) | win_netbios | |
| [58483](https://github.com/ansible/ansible/pull/58483) | setup.ps1 | |
| [58259](https://github.com/ansible/ansible/pull/58259) | windows_setup.rst | |
| [58234](https://github.com/ansible/ansible/pull/58234) | win_domain_controller | |
| [58225](https://github.com/ansible/ansible/pull/58225) | win_partition | |
| [57918](https://github.com/ansible/ansible/pull/57918) | win_pester | |
| [57641](https://github.com/ansible/ansible/pull/57641) | win_domain | |
| [57662](https://github.com/ansible/ansible/pull/57662) | winrm, psrp | |
| [57804](https://github.com/ansible/ansible/pull/57804) | win_acl | |
| [58466](https://github.com/ansible/ansible/pull/58466) | win_find | |
| [56196](https://github.com/ansible/ansible/pull/56196) | WIP - win_uri | Active after Mar 2019 |
| [55862](https://github.com/ansible/ansible/pull/55862) | PSLint | Active after Mar 2019 |
| [57281](https://github.com/ansible/ansible/pull/57281) | win_acl | Active after Mar 2019 |
| [57267](https://github.com/ansible/ansible/pull/57267) | win_firewall_rule | Active after Mar 2019 |
| [57901](https://github.com/ansible/ansible/pull/57901) | win_domain_user, win_domain_group | Active after Mar 2019 |
| [57902](https://github.com/ansible/ansible/pull/57902) | win_defrag | Active after Mar 2019 |
| [58090](https://github.com/ansible/ansible/pull/58090) | win_psmodule | Active after Mar 2019 |
| [49701](https://github.com/ansible/ansible/pull/49701) | WinRM | Active after Mar 2019 |
| [55013](https://github.com/ansible/ansible/pull/55013) | win_firewall_rule.py | Active after Mar 2019 |
| [56033](https://github.com/ansible/ansible/pull/56033) | win_iis_webapplication | Active after Mar 2019 |
| [50528](https://github.com/ansible/ansible/pull/50528) | win_iis_webapppool | Active after Mar 2019 |
| [45998](https://github.com/ansible/ansible/pull/45998) | win_iis_webhandler | Active after Mar 2019 |
| [51595](https://github.com/ansible/ansible/pull/51595) | win_disk_facts | Active after Mar 2019 |
| [50864](https://github.com/ansible/ansible/pull/50864) | win_package | Active after Mar 2019 |
| [56953](https://github.com/ansible/ansible/pull/56953) | win_domain_group_membership.ps1 | Active after Mar 2019 |
| [56547](https://github.com/ansible/ansible/pull/56547) | Link and IO C# utils | Active after Mar 2019 |
| [25902](https://github.com/ansible/ansible/pull/25902) | win_iis_website | Active after Mar 2019 |
| [56677](https://github.com/ansible/ansible/pull/56677) | win_pester | Active after Mar 2019 |
| [52586](https://github.com/ansible/ansible/pull/52586) | win_blockinfile | Active after Mar 2019 |
| [52243](https://github.com/ansible/ansible/pull/52243) | Added if for checking if the OU is existing and to avoid a cryptical  | Active after Mar 2019 |
| [43666](https://github.com/ansible/ansible/pull/43666) | Ansible.IO c# code | Active after Mar 2019 |
| [52391](https://github.com/ansible/ansible/pull/52391) | win_domain_member.ps1 | Active after Mar 2019 |
| [55109](https://github.com/ansible/ansible/pull/55109) | win_firewall_rule | Active after Mar 2019 |
| [54334](https://github.com/ansible/ansible/pull/54334) | win_domain_user  | Active after Mar 2019 |
| [56966](https://github.com/ansible/ansible/pull/56966) | WIP - win_format  | Active after Mar 2019 |
| [50417](https://github.com/ansible/ansible/pull/50417) | win_hyperv_guest | Active after Mar 2019 |
| [54759](https://github.com/ansible/ansible/pull/54759) | WIP - common util for web requests | Active after Mar 2019 |
| [54965](https://github.com/ansible/ansible/pull/54965) | WIP - Add unit testing with Pester for PowerShell modules | Active after Mar 2019 |
| [53148](https://github.com/ansible/ansible/pull/53148) | WIP win_find | Active after Mar 2019 |
| [56475](https://github.com/ansible/ansible/pull/56475) | win_compact | Active after Mar 2019 |
| [56967](https://github.com/ansible/ansible/pull/56967) | win_domain_computer | Active after Mar 2019 |
| [56445](https://github.com/ansible/ansible/pull/56445) | win_service | Active after Mar 2019 |
| [57577](https://github.com/ansible/ansible/pull/57577) | win_dns_client | Active after Mar 2019 |
| [38356](https://github.com/ansible/ansible/pull/38356) | - | Inactive |
| [23775](https://github.com/ansible/ansible/pull/23775) | - | Inactive |
| [43574](https://github.com/ansible/ansible/pull/43574) | - | Inactive |
| [32930](https://github.com/ansible/ansible/pull/32930) | - | Inactive |
| [32930](https://github.com/ansible/ansible/pull/32930) | - | Inactive |
| [40535](https://github.com/ansible/ansible/pull/40535) | - | Inactive |
| [41002](https://github.com/ansible/ansible/pull/41002) | - | Inactive |
| [45870](https://github.com/ansible/ansible/pull/45870) | - | Inactive |
| [41105](https://github.com/ansible/ansible/pull/41105) | - | Inactive |
| [45521](https://github.com/ansible/ansible/pull/45521) | - | Inactive |
| [33978](https://github.com/ansible/ansible/pull/33978) | - | Inactive |
| [31748](https://github.com/ansible/ansible/pull/31748) | - | Inactive |
| [29170](https://github.com/ansible/ansible/pull/29170) | - | Inactive |
| [28365](https://github.com/ansible/ansible/pull/28365) | - | Inactive |
| [34998](https://github.com/ansible/ansible/pull/34998) | - | Inactive |
| [49524](https://github.com/ansible/ansible/pull/49524) | - | Inactive |
| [52211](https://github.com/ansible/ansible/pull/52211) | - | Inactive |