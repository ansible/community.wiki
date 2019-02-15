[ [[Roles]] | [[Communication]] | [[Reviewing]] | [[Checklist]] | [[TODO]] ]

# Self-assessment checklist (draft)
*A Working Group has many fronts to cover and some of them are more important than others. Below we have a list of things any Working Group can evaluate to see how they score compared to others, and what they could be working on.*

## Module status
- Does every module have an integration test that covers all aspects of the module ?
  - *Even when the module cannot be automatically tested, having integration tests helps the WG to evaluate changes.*
  - Does it cover idempotency *and* check-mode ?
  - Does it test error-conditions ?
  - Does it test special conditions or optional logic (e.g. backup) ?
- Do you have a *module_utils* library that shares codes between modules ?
  - Does it have an *argument_spec* definition that shares common module parameters ?
- Does check-mode actually cover all changes made, or is it just a stub exit-function at the top ?
  - Does check-mode behaves as closely as possible to a real run ?
  - Does it also return information as if it was run ? *(Not always possible...)*
- Are any of your modules listed to ignore certain tests (because they fail) ?
  - Did you check the [validate-modules](https://github.com/ansible/ansible/blob/devel/test/sanity/validate-modules/ignore.txt) ignore list ?
  - Did you check the [pylint](https://github.com/ansible/ansible/blob/devel/test/sanity/pylint/ignore.txt) or [pslint](https://github.com/ansible/ansible/blob/devel/test/sanity/pslint/ignore.txt) ignore list ?

## Backlog
- Is your issue backlog under control ?
  - Do all issues have recent activity ?
- Is your PR backlog under control ?
  - Do all PRs have recent activity ?

## Documentation
- Do you have a *doc_fragments* section so that the common documentation is shared between modules ?
  - Does your *doc_fragments* include a **notes:** or **seealso:** section for all modules ?
- Does your module documentation have references to other documentation ?
  - Does it include **seealso:** references to other modules ?
  - Does it include **seealso:** references to other Internet documentation ?
- Does your module documentation include type information for every parameter ?
- Does your Working Group have a guide in the official Ansible documentation on how to use your modules ?
  - Including best practices and tips-and-tricks ?