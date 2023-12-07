[![GitHub bsd issues](https://img.shields.io/github/issues/ansible/ansible/bsd.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:bsd)
[![GitHub bsd PRs](https://img.shields.io/github/issues-pr/ansible/ansible/bsd.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:bsd)
[![BSD pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/430.svg?label=pinboard+update)](https://github.com/ansible/community/issues/430)

THIS PAGE IS OLD and no longer maintained. For questions, please use the [Ansible forum](https://forum.ansible.com/).

# BSD Working Group
*The BSD Working Group collaborates on BSD and BSD-related technologies (incl. DragonFly, FreeBSD, NetBSD, OpenBSD, TrueOS, FreeNAS, OPNSense, pfSense) in Ansible.*

## News
- BSD works out of the box with most of the standard Unix modules.
- **We formed a Working Group to improve the BSD-specific support in Ansible.**
- We have [a BSD pinboard](https://github.com/ansible/community/issues/430), subscribe to it to stay informed!

## Community
|Name            |GitHub (+ IRC)                                      |Flavours            |Role    |Affiliation     |
|:---------------|:---------------------------------------------------|:-------------------|:-------|:---------------|
|Antonio Huete   |[tuxillo](https://github.com/tuxillo)               |DragonFly BSD       |Reviewer|Independent     |
|Brian Coca      |[bcoca](https://github.com/bcoca)                   |                    |Reviewer|Red Hat/Ansible |
|Goran Mekić     |[mekanix](https://github.com/mekanix) / meka        |FreeBSD, HardenedBSD|Reviewer|Independent     |
|Orion Poplawski |[opoplawski](https://github.com/opoplawski) / orionp|pfSense             |Reviewer|Independent     |
|Ross Williams   |[overhacked](https://github.com/overhacked)         |FreeBSD, pfSense, FreeNAS|Reviewer|Independent|
|MacLemon        |[MacLemon](https://github.com/MacLemon)             |FreeBSD             |Reviewer  |Independent   |
|Dag Wieers      |[dagwieers](https://github.com/dagwieers) / dag     |pfSense, OPNsense   |Supporting|Independent   |
|Dave Cottlehuber|[dch](https://github.com/dch)                       |FreeBSD, maybe Open |Reviewer  |Independent   |
|Vladimir Botka|[vbotka](https://github.com/vbotka) / vlado           |FreeBSD |Reviewer  |Independent   |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*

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
- **DragonFly BSD**
  - Fix mount module (missing mount(8) -T option)
  - hammer_facts / hammer2_facts (similar to community [zpool_facts](https://docs.ansible.com/ansible/latest/modules/zpool_facts_module.html))
  - hammer / hammer2 module (similar to community [zfs](https://docs.ansible.com/ansible/latest/modules/zfs_module.html))
- **FreeBSD**
  - Improve and officialize [iocage module](https://github.com/fractalcells/ansible-iocage)

## Links
- **TBD**