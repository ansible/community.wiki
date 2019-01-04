[![Github xml issues](https://img.shields.io/github/issues/ansible/ansible/m:xml.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:m:xml)
[![Github xml PRs](https://img.shields.io/github/issues-pr/ansible/ansible/m:xml.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:m:xml)

# Welcome to the xml module community
*This space is to collaborate on [the Ansible xml module](https://github.com/ansible/ansible/blob/devel/lib/ansible/modules/files/xml.py) which is documented [here](https://docs.ansible.com/ansible/latest/xml_module.html).
Feel free to add ideas or help out where you can.*

## News
- This module ships with Ansible v2.4 !
- We are looking for more active maintainers. If you want to help, let us know !
- More examples are available from the original project documentation and integration tests
  - [Integration tests](https://github.com/ansible/ansible/tree/devel/test/integration/targets/xml/tasks)
  - [Original project README](https://github.com/cmprescott/ansible-xml)
  - Support examples:
    [#15](https://github.com/cmprescott/ansible-xml/issues/15),
    [#27](https://github.com/cmprescott/ansible-xml/issues/27),
    [#48](https://github.com/cmprescott/ansible-xml/issues/48),
    [#95](https://github.com/cmprescott/ansible-xml/issues/95),
    [#117](https://github.com/cmprescott/ansible-xml/issues/117)

## Contact
- Dag Wieers (@dagwieers)
- Marko Stanković (@sm4rk0)
- Christopher Prescott (@cmprescott)

## Notes/Caveats
- lxml >= 2.3.0 is required but CentOS 6.x has 2.2.3.
  - Workaround: install pip, libxml2-devel and libxslt-devel (using yum) and then `sudo pip install lxml` (gets you v3.8.0 at the moment - August 2017.)
  - References: [cmprescott/ansible-xml#114](https://github.com/cmprescott/ansible-xml/issues/114), [cmprescott/ansible-xml#115](https://github.com/cmprescott/ansible-xml/issues/115)
- lxml >= 3.0.0 is required for predictable ordering of attributes, the module will warn if the lxml version is lower than 3.0.0.
- White spaces between tags will break `pretty_print`.
  - Reference: [cmprescott/ansible-xml#84](https://github.com/cmprescott/ansible-xml/issues/84)

## TODO
- Review open issues --
  [[open issues|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:xml]]
- Make adding attribute values work with just xpath (no attribute parameter)
- Add more examples or a dedicated xml-module section in official documentation -- 
  [integration tests](https://github.com/ansible/ansible/tree/devel/test/integration/targets/xml/tasks) /
  [original project](https://github.com/cmprescott/ansible-xml)

## Ideas / Questions
- Currently `pretty_print` forces `remove_blank_text` and maybe that's not always needed/wanted ?
- What is considered a change ?
  - Does a modification to the XML file or the xmlstring count as a change ?
  - Or do we only look at XML object changes ?
- Implement different XML output rules
  [[#28920|https://github.com/ansible/ansible/issues/28920]]
- The xml module can be used for adding, removing or querying nodes
  - Currently the module implicitly adds nodes if they're not found
  - We only have a absent/present state, not a query state so this can be dangerous !
  - Should we split the querying functionality to an explicit state=query ?
- There is a new [XML filter plugin](https://github.com/ansible/ansible/pull/31948)
  and a new [win_xml module](https://docs.ansible.com/ansible/devel/modules/win_xml_module.html).

## Completed actions
- ~Upstream xml module to ship with Ansible v2.4 -- *(@dagwieers)* Done: [[PR#25323|https://github.com/ansible/ansible/pull/25323]]~
- ~Add examples using namespaces to module document -- *(@sm4rk0)* Done: [[PR#28113|https://github.com/ansible/ansible/pull/28113]]~
- ~Add stub issue/PR templates in https://github.com/cmprescott/ansible-xml *(@sm4rk0)* Done~
- ~Update README and repo title at https://github.com/cmprescott/ansible-xml~
- ~Add diff support -- *(@dagwieers)*
  [[#27952|https://github.com/ansible/ansible/issues/27952]]
  [[#28592|https://github.com/ansible/ansible/pull/28592]]~
- ~Add backup support -- *(@dagwieers)*
  [[#27949|https://github.com/ansible/ansible/issues/27949]]
  [[#28595|https://github.com/ansible/ansible/issues/28595]]~
- ~Make parameters combinations more restricted -- *(@dagwieers)*
  [[#28657|https://github.com/ansible/ansible/pull/28657]]~
  - ~Implement required_by functionality in param_spec -- *(@dagwieers)*
     [[#28662|https://github.com/ansible/ansible/pull/28662]]~
- ~Fix issues with idempotency/change detection -- *(@dagwieers)*
  [[#28460|https://github.com/ansible/ansible/pull/28460]]~
- ~Document reading attribute value in Ansible -- *(@dagwieers)*
  [[#27951|https://github.com/ansible/ansible/issues/27951]]~
- ~Close all open issues on original repository --
  [[open issues|https://github.com/cmprescott/ansible-xml/issues]]~
- ~Specific error message in case of XPath exceptions due to missing namespace argument, as this is the common stumbling stone for this module -- *(@sm4rk0)* [[#30271|https://github.com/ansible/ansible/issues/30271]]~

The original repository for this module was located at: https://github.com/cmprescott/ansible-xml