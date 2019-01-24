[![Github bsd issues](https://img.shields.io/github/issues/ansible/ansible/bsd.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:bsd)
[![Github bsd PRs](https://img.shields.io/github/issues-pr/ansible/ansible/bsd.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:bsd)
[![BSD pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/430.svg?label=pinboard+update)](https://github.com/ansible/community/issues/430)

# BSD Working Group
*The BSD Working Group collaborates on BSD and BSD-related technologies (incl. DragonFly, FreeBSD, NetBSD, OpenBSD, TrueOS, FreeNAS, OPNSense, pfSense) in Ansible.*

## News
- BSD works out of the box with most of the standard Unix modules.
- **We formed a Working Group to improve the BSD-specific support in Ansible.**
- We have [a BSD pinboard](https://github.com/ansible/community/issues/430), subscribe to it to stay informed!

## Community
|Name            |GitHub (+ IRC)                                      |Affiliation    |Flavours                  |
|:---------------|:---------------------------------------------------|:--------------|:-------------------------|
|Antonio Huete   |[tuxillo](https://github.com/tuxillo)               |Independent    |DragonFly BSD             |
|Brian Coca      |[bcoca](https://github.com/bcoca)                   |Red Hat/Ansible|                          |
|Dag Wieers      |[dagwieers](https://github.com/dagwieers) / dag     |Independent    |FreeBSD, pfSense, OPNsense|
|Dmitry Marakasov|[AMDmi3](https://github.com/AMDmi3)                 |FreeBSD        |FreeBSD                   |
|Jasper Lievisse Adriaanse|[jasperla](https://github.com/jasperla)    |Independent    |OpenBSD                   |
|Orion Poplawski |[opoplawski](https://github.com/opoplawski) / orionp|Independent    |pfSense                   |
|Ross Williams   |[overhacked](https://github.com/overhacked)         |Independent    |FreeBSD, pfSense, FreeNAS |
|Goran Mekić     |[mekanix](https://github.com/mekanix) / meka        |Independent    |FreeBSD, HardenedBSD       |

*Add yourself to this list if you want to help out reviewing issues/PRs and discuss future roadmaps.*

## Ideas
- **TBD** *What can be improved?*

## Action plan

### v2.8 release
- New BSD modules:
  - freebsd_update -- @loqutus
    [#41976](https://github.com/ansible/ansible/pull/41976)
  - ezjail -- @hc42
    [#35111](https://github.com/ansible/ansible/pull/35111)
  - freebsdport -- @basarevych
    [#32727](https://github.com/ansible/ansible/pull/32727)
  - rc_service -- @thnee
    [#26251](https://github.com/ansible/ansible/pull/26251)
- Update [the BSD documentation](https://docs.ansible.com/ansible/latest/user_guide/intro_bsd.html):
  - Add information about specific BSD-flavors
  - Tips and tricks section
  - Mention BSD Working Group
- Add **See Also** sections to BSD modules referring related modules and websites
- Add missing integration tests to existing modules:
  - [pkgng](https://docs.ansible.com/ansible/devel/modules/pkgng_module.html),
    [portinstall](https://docs.ansible.com/ansible/devel/modules/portinstall_module.html)
- Review open pull-requests --
  [[open PRs|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:bsd]]
- Review open issues --
  [[open issues|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:bsd]]

### future
- **TBD**

## Links
- **TBD**