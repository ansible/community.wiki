## [community.postgresql](https://github.com/ansible-collections/community.postgresql/)

[![GitHub community.postgresql issues](https://img.shields.io/github/issues/ansible-collections/community.postgresql)](https://github.com/ansible-collections/community.postgresql/issues)
[![GitHub community.postgresql PRs](https://img.shields.io/github/issues-pr/ansible-collections/community.postgresql)](https://github.com/ansible-collections/community.postgresql/pulls)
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
|Pratik Gadiya        |[pgadiya](https://github.com/pratikgadiya12)                   |Reviewer  |Independent    |
|Alexander Popov      |[popov83](https://github.com/popov83)                          |Member    |Independent    |
|Milan Ilic           |[ilicmilan](https://github.com/ilicmilan)                      |Member    |Independent    |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*


## Ideas
(if you're going to start to work on some, please, inform the community by message here [pinboard](https://github.com/ansible/community/issues/435))
- Add new module **postgresql_column** with support to add/drop/alter PostgreSQL column (free)
- Add "query" returned values that return the executed queries (only for modules that changes DB: to know that
  was really happened, for debug, for CI tests).
- Add AES-256 encryption support [#41787](https://github.com/ansible/ansible/issues/41787).
- Add new module **postgresql_initdb** to support initdb (create a new PostgreSQL database cluster)
- Add new module **postgresql_fd_wrapper**
- Add new module **postgresql_fd_server**
- Change postgresql_ext module to check double quotes in passed params using module_utils.database.pg_qoute_identifier (the schema param should be presented), see other modules
- Use pg_quote_identifier for all modules, needs to be rechecked and added where needed
- Add new module **postgresql_funcs** (create, replace or alter functions)

## Action plan

### v2.10 release
- Review open pull-requests --
  [[open PRs|https://github.com/ansible-collections/community.postgresql/pulls]]
- Review open issues --
  [[open issues|https://github.com/ansible-collections/community.postgresql/issues]]

## Done for v2.10
A lot:) thanks everyone!

### future

## Links
- [How to use Ansible to manage PostgreSQL](https://opensource.com/article/17/6/ansible-postgresql-operations) on opensource.com
- [Managing PostgreSQL with Ansible](https://www.slideshare.net/GulcinYildirim/managing-postgres-with-ansible) by 2ndQuadrant
- [Ansible loves PostgreSQL](https://blog.2ndquadrant.com/ansible-loves-postgresql/) by 2ndQuadrant
- [Automating PostgreSQL provisioning using Ansible](https://www.ashnik.com/automating-postgresql-provisioning-using-ansible/)
- [Beyond Puppet and Chef: Managing PostgreSQL with Ansible](http://radar.oreilly.com/2013/05/beyond-puppet-and-chef-managing-postgresql-with-ansible.html) by oreilly.com