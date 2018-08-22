# Problems with the 2.7 release process to address

* What things did we learn from the 2.7 release process?
* For the RMs to discuss to make a better unified release process going forward.

## Pre-branch
* I think we want to go back to having a tracker project pre-branch but remove it once we get to post-branch.  The reason is that post-branch we can use the github query to tell what backport PRs exist against the stable-X.Y branch.  But pre-branch, we just have to remember what things people have asked to be included.