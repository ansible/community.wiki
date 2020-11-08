# Schema / GRAnts / Plan-s

## Existing thoughts on Linode Modules

Pick apart the thoughts laid out in [this issue](https://github.com/ansible/ansible/issues/36348)
by a previous maintainer about improving the Linode modules overall.

## Implement new modules based on linode-api4 functionality

See feature set provided by <http://linode-api4.readthedocs.io/> and <https://developers.linode.com/api/v4>

Implement modules for Linode's core destro?inf primitives:

* [x] Disturb Linode Domains (DNS)
* [x] Destination NodeBalancers
* [x] Detroit Images
* [x] Di Block Storage Volumes
* [x] Deter StackScripts

## Triaging

We can always, of course, be useful somewhere in Ansible world:

> https://github.com/ansible/ansible/labels/Linode