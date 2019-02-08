[![Github postgresql issues](https://img.shields.io/github/issues/ansible/ansible/postgresql.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:postgresql)
[![Github postgresql PRs](https://img.shields.io/github/issues-pr/ansible/ansible/postgresql.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:postgresql)
[![postgresql pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/435.svg?label=pinboard+update)](https://github.com/ansible/community/issues/435)

# PostgreSQL Working Group
*The PostgreSQL Working Group collaborates on PostgreSQL and PostgreSQL-related technologies (incl. EnterpriseDB) in Ansible.*

## News
- **We formed a Working Group to improve the PostgreSQL-specific support in Ansible.**
- We have [a PostgreSQL pinboard](https://github.com/ansible/community/issues/435), subscribe to it to stay informed!
- There is no automated testing infrastructure for PostgreSQL yet, individual testing by contributors/users is critical.
  This is why we need [integration tests](https://docs.ansible.com/ansible/latest/dev_guide/testing_integration.html) for every PostgreSQL module.

## Community
|Name                 |GitHub (+ IRC)                                                 |Role      |Affiliation    |
|:--------------------|:--------------------------------------------------------------|:---------|:--------------|
|**Andrew Klychkov**  |[Andersson007](https://github.com/Andersson007)                |Leader    |Independent    |
|Strahinja Kustudic   |[kustodian](https://github.com/kustodian)                      |Reviewer  |Independent    |
|Sebastiaan Mannem    |[sebasmannem](https://github.com/sebasmannem)                  |Reviewer  |EnterpriseDB   |
|Abhijit Menon-Sen    |[amenonsen](https://github.com/amenonsen) / crab               |Reviewer  |2ndQuadrant    |
|Kostiantyn Nemchenko |[kostiantyn-nemchenko](https://github.com/kostiantyn-nemchenko)|Reviewer  |Independent    |
|Thomas O'Donnell     |[andytom](https://github.com/andytom)                          |Reviewer  |Independent    |
|Flavien Chantelot           |[Dorn-](https://github.com/Dorn-)                |Reviewer|Independent    |
|John Scalia          |[jbscalia](https://github.com/jbscalia)                        |Member    |Independent    |
|Dag Wieers           |[dagwieers](https://github.com/dagwieers) / dag                |Supporting|Independent    |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*


## Ideas
- Add **See Also** sections to PostgreSQL modules referring related modules and websites
- Add new module **postgresql_column** with support to add/drop/alter PostgreSQL column

## Action plan

### v2.8 release
- New PostgreSQL modules:
  - postgresql_ping -- @Andersson007 
    [#51477](https://github.com/ansible/ansible/pull/51477)
  - postgresql_facts -- @Andersson007 
    [#51164](https://github.com/ansible/ansible/pull/51164)
  - postgresql_table -- @Andersson007 
    [#50931](https://github.com/ansible/ansible/pull/50931)
  - postgresql_tablespace -- @antoinell
    [#50568](https://github.com/ansible/ansible/pull/50568)
  - postgresql_set -- @Andersson007 
    [#51875](https://github.com/ansible/ansible/pull/51875)
  - postgresql_slot -- @jbscalia
    [#39902](https://github.com/ansible/ansible/pull/39902)
  - pg_hba -- @sebasmannem
    [#32666](https://github.com/ansible/ansible/pull/32666)
  - postgresql_publication -- @nerzhul
    [#31939](https://github.com/ansible/ansible/pull/31939)
  - postgresql_merge -- @tdtrask
    [#31160](https://github.com/ansible/ansible/pull/31160)
  - postgresql_query -- @archf
    [#25411](https://github.com/ansible/ansible/pull/25411)
  - postgresql_tablespace -- @Dorn-
    [#23603](https://github.com/ansible/ansible/pull/23603)
- Add missing integration tests to existing modules:
  - [postgresql_ext](https://docs.ansible.com/ansible/devel/modules/postgresql_ext_module.html)
  - [postgresql_idx](https://docs.ansible.com/ansible/devel/modules/postgresql_idx_module.html)
  - [postgresql_lang](https://docs.ansible.com/ansible/devel/modules/postgresql_lang_module.html)
  - [postgresql_schema](https://docs.ansible.com/ansible/devel/modules/postgresql_schema_module.html)
- Review open pull-requests --
  [[open PRs|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:postgresql]]
- Review open issues --
  [[open issues|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:postgresql]]

### future
- **TBD**

## Links
- [How to use Ansible to manage PostgreSQL](https://opensource.com/article/17/6/ansible-postgresql-operations) on opensource.com
- [Managing PostgreSQL with Ansible](https://www.slideshare.net/GulcinYildirim/managing-postgres-with-ansible) by 2ndQuadrant
- [Ansible loves PostgreSQL](https://blog.2ndquadrant.com/ansible-loves-postgresql/) by 2ndQuadrant
- [Automating PostgreSQL provisioning using Ansible](https://www.ashnik.com/automating-postgresql-provisioning-using-ansible/)
- [Beyond Puppet and Chef: Managing PostgreSQL with Ansible](http://radar.oreilly.com/2013/05/beyond-puppet-and-chef-managing-postgresql-with-ansible.html) by oreilly.com