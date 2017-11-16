This page shows which tickets should be prioritized by the Ansible AWS Working Group.  See the end of the list for an explanation of how issues should be prioritized

## 0) Manual high priority issues 

No more than 3 high priority tasks wo are working on as an agreed primary goal for the AWS Working Group.  N.B. we might group together multiple pull requests as one priority task if they area all needed together.  


1. [Fix ec2_ami backward compatibility bugs and other test failures ![current CI status](https://img.shields.io/github/status/s/pulls/ansible/ansible/32337.svg)](https://github.com/ansible/ansible/pull/32337)
2. [New RDS Module PRs ![current CI status](https://img.shields.io/github/status/s/pulls/ansible/ansible/30746.svg)](https://github.com/ansible/ansible/pull/30746)
3. [snake <-> camel improvements ready for 2.5 ![current CI status](https://img.shields.io/github/status/s/pulls/ansible/ansible/31400.svg)](https://github.com/ansible/ansible/pull/31400)

## 1) Top Priority:Need Merge List

PR has gone green on CI
PR has positively been reviewed and approved

[is:pr is:open label:aws  -label:needs_revision sort:updated-desc review:approved ](https://github.com/ansible/ansible/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20label%3Aaws%20%20-label%3Aneeds_revision%20sort%3Aupdated-desc%20review%3Aapproved)

## 2) Priority - bug fixes ready to review

[is:pr is:open label:aws label:bugfix_pull_request -label:needs_revision sort:updated-desc ](https://github.com/ansible/ansible/pulls?q=is%3Apr+is%3Aopen+label%3Aaws+label%3Abugfix_pull_request+-label%3Aneeds_revision+sort%3Aupdated-desc)

## 3) Priority - tickets ready for community review

these tickets are a good place to start for community members since they can directly get code improvements in quickly.  

[is:pr is:open label:aws sort:updated-desc label:community_review ](https://github.com/ansible/ansible/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20label%3Aaws%20sort%3Aupdated-desc%20label%3Acommunity_review%20)

### Low priority - excluded from above tickets 

These are generally tickets which are excluded from the above reports because their authors need to act.  We need to work out how to follow these up to get author interest early in the processes.  

If your ticket in this list then generally, by reading the comments in the ticket you should be able to resolve the problem and bring it back into the higher priority lists.  

All tickets with Needs revision: - 

[is:pr is:open label:aws label:needs_revision sort:updated-desc ](https://github.com/ansible/ansible/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20label%3Aaws%20label%3Aneeds_revision%20sort%3Aupdated-desc%20)

# Information on prioritization

## Prioritisation principles

These are our current principles for prioritisation of tickets.  Since we are always thin on volunteers work 

* work that is further into the process should get higher priority
* bug fixes should get higher priority over new features
* pull requests which deliver full test cases will be prioritized
* pull requests without test cases will typically not be prioritized.  To accellerate write test cases. 
* due to recent difficulties with boto, PRs which replace boto with boto3 or botocore are a priority
* test cases come in at very high priority
* features which have a clear maintainer / active engagement should get high priority.


## Further reading.

* [Ansible development process](https://docs.ansible.com/ansible/2.3/community/development_process.html)
* [Integration test PR document to keep track of adding CI permissions](https://etherpad.net/p/ansible_int_test_prs)
