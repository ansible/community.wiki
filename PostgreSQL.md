[![Github postgresql issues](https://img.shields.io/github/issues/ansible/ansible/postgresql.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:postgresql)
[![Github postgresql PRs](https://img.shields.io/github/issues-pr/ansible/ansible/postgresql.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:postgresql)
[![postgresql pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/435.svg?label=pinboard+update)](https://github.com/ansible/community/issues/435)

# PostgreSQL Working Group
*The PostgreSQL Working Group collaborates on PostgreSQL and PostgreSQL-related technologies (incl. EnterpriseDB) in Ansible.*

## News
- **We formed a Working Group to improve the PostgreSQL-specific support in Ansible.**
- We have [a PostgreSQL pinboard](https://github.com/ansible/community/issues/435), subscribe to it to stay informed!

## Community
|Name                 |GitHub (+ IRC)                                                 |Role      |Affiliation    |
|:--------------------|:--------------------------------------------------------------|:---------|:--------------|
|**Andrew Klychkov**  |[Andersson007](https://github.com/Andersson007)                |Leader    |Independent    |
|Strahinja Kustudic   |[kustodian](https://github.com/kustodian)                      |Reviewer  |Independent    |
|Sebastiaan Mannem    |[sebasmannem](https://github.com/sebasmannem)                  |Reviewer  |EnterpriseDB   |
|Abhijit Menon-Sen    |[amenonsen](https://github.com/amenonsen) / crab               |Reviewer  |2ndQuadrant    |
|Kostiantyn Nemchenko |[kostiantyn-nemchenko](https://github.com/kostiantyn-nemchenko)|Reviewer  |Independent    |
|Thomas O'Donnell     |[andytom](https://github.com/andytom)                          |Reviewer  |Independent    |
|Flavien Chantelot    |[Dorn-](https://github.com/Dorn-)                              |Reviewer  |Independent    |
|Tobias Birkefeld     |[tcraxs](https://github.com/tcraxs)                            |Reviewer  |Independent    |
|John Scalia          |[jbscalia](https://github.com/jbscalia)                        |Member    |Independent    |
|Pratik Gadiya          |[pgadiya](https://github.com/pratikgadiya12)                        |Reviewer    |Independent    |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*


## Ideas
(if you're going to start to work on some, please, inform the community by message here [pinboard](https://github.com/ansible/community/issues/435))
- Add **See Also** sections to PostgreSQL modules referring related modules and websites
- Add new module **postgresql_column** with support to add/drop/alter PostgreSQL column (free)
- Add "query" returned values that return the executed queries (only for modules that changes DB: to know that
  was really happened, for debug, for CI tests).
- Add AES-256 encryption support [#41787](https://github.com/ansible/ansible/issues/41787).
- Add new module **postgresql_subscription** with support PostgreSQL 10+ (free).
- Implement more options for **postgresql_lang**, at least, "owner"

## Action plan

### v2.9 release
- New PostgreSQL modules:
  - [postgresql_publication](https://github.com/ansible/ansible/pull/59439) - **merged**
  - [postgresql_sequence](https://github.com/ansible/ansible/pull/55027) - **merged**
  - [postgresql_copy](https://github.com/ansible/ansible/pull/56835) - **merged**
- Review open pull-requests --
  [[open PRs|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:postgresql]]
- Review open issues --
  [[open issues|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:postgresql]]

## Done
- Add missing integration tests to
[postgresql_idx](https://docs.ansible.com/ansible/devel/modules/postgresql_idx_module.html)
- New module postgresql_query -- @archf @Andersson007
  [#52555](https://github.com/ansible/ansible/pull/52555)
- postgresql_ping -- @Andersson007 
  [#51477](https://github.com/ansible/ansible/pull/51477)
- postgresql_tablespace -- @Dorn- @antoinell @Andersson007
  [#52914](https://github.com/ansible/ansible/pull/52914)
- postgresql_facts -- @Andersson007 
  [#51164](https://github.com/ansible/ansible/pull/51164)
- postgresql_set -- @Andersson007 
  [#51875](https://github.com/ansible/ansible/pull/51875)
- Added missing integration tests for [postgresql_ext](https://docs.ansible.com/ansible/devel/modules/postgresql_ext_module.html) -- @Andersson007
- Added missing integration tests for [postgresql_schema](https://docs.ansible.com/ansible/devel/modules/postgresql_schema_module.html) -- @tcraxs [#54185](https://github.com/ansible/ansible/pull/54185)
- postgresql_pg_hba -- @sebasmannem
  [#32666](https://github.com/ansible/ansible/pull/32666)
- postgresql_membership -- @Andersson007
  [#53733](https://github.com/ansible/ansible/pull/53733)
- postgresql_table -- @Andersson007 
  [#52077](https://github.com/ansible/ansible/pull/52077)
- Added missing integration tests for [postgresql_lang](https://docs.ansible.com/ansible/devel/modules/postgresql_lang_module.html) -- @Andersson007
- postgresql_slot -- @jbscalia, @Andersson007
  [#55079](https://github.com/ansible/ansible/pull/55079)
- slot, membership, ext, idx, lang, owner, query, schema, tablespace, table, set: movied connection related code to connect_to_db() in module_utils/postgres.py -- @Andersson007 [#55514](https://github.com/ansible/ansible/pull/55514)
- postgres_privs, it uses `postgres_common_argument_spec`, though it goes on an adds `login`, `password` again -- @Andersson007 [#54717](https://github.com/ansible/ansible/pull/54717)
- Move connection params (login_user, login_host, etc.) from all modules to a separate file -- @Andersson007 [#55363](https://github.com/ansible/ansible/pull/55363)
- Move the code related with connection establishment to postgres.py/connect_to_db() for postgresql_info and postgresql_ping module (maybe for old modules: db, user, privs too) -- @Andersson007 [#55549](https://github.com/ansible/ansible/pull/55549)
- Add support for tablespaces in postgresql_db module [#56390](https://github.com/ansible/ansible/pull/56390) -- @Andersson007
- Completely rewrite unittests for module_utils/postgres.py (using **pytest**) -- @Andersson007
- postgresql_copy -- @Andersson007 [#56835](https://github.com/ansible/ansible/pull/56835)
- postgresql_sequence -- @tcraxs [#55027](https://github.com/ansible/ansible/pull/55027)
- Recheck existing tests (all options covered, etc.), improve tests for all modules, move them from main.yml to separate files
- **postgresql_ext** add support for a specific extension version (not finished is [here](https://github.com/ansible/ansible/pull/26737), but please, don't mix all in one PR like there)
- postgresql_publication -- @nerzhul @Andersson007 [#59439](https://github.com/ansible/ansible/pull/59439)

### future
- **TBD**

## Links
- [How to use Ansible to manage PostgreSQL](https://opensource.com/article/17/6/ansible-postgresql-operations) on opensource.com
- [Managing PostgreSQL with Ansible](https://www.slideshare.net/GulcinYildirim/managing-postgres-with-ansible) by 2ndQuadrant
- [Ansible loves PostgreSQL](https://blog.2ndquadrant.com/ansible-loves-postgresql/) by 2ndQuadrant
- [Automating PostgreSQL provisioning using Ansible](https://www.ashnik.com/automating-postgresql-provisioning-using-ansible/)
- [Beyond Puppet and Chef: Managing PostgreSQL with Ansible](http://radar.oreilly.com/2013/05/beyond-puppet-and-chef-managing-postgresql-with-ansible.html) by oreilly.com