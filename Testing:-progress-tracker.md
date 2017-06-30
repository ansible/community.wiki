*This document lists the progress of various ongoing cleanup actions*

## Tests to update to stop using requirements.txt
- Shaps to list them

## Tests that use external dependencies, and therefore are occasionally unstable
A number of pull data over http(s) (and other protocols) occasionally these fail due to unrelated issues.
The integration test should setup what it needs locally.
We shouldn't add more into `httptester` for the reasons stated in https://github.com/ansible/ansible/issues/16864

Files pulled from `ansible-ci-files.s3.amazonaws.com/` are OK.

- apt
- apt_repository
- get_url
- git
- yum
- yum_repository
- zipper_repository
- and others

- List of tests here, and what should be used instead

## List of important modules that don't have integration tests
mattclay has some sql to generate this

## List of things that need unit tests (e.g libraries under module_utils)

## Tracking and fixing instability issues

## dev_guide/testing
- ~~Main pages done~~
- Codecover detail