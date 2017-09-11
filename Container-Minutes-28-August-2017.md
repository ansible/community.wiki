Present
* ryansb
* j00bar
* gregdek
* fabianvf
* chouseknecht

Minutes
* Pre-baked conductor images and release 1.0.0
    * chouseknecht opened the meeting with two items left over from the prior meeting:
        * point release prior to 1.0.0 and release of 'pre-baked conductor images'
        * status of releasing 1.0.0 
    * j00bar reiterated that he was happy to do a point release, but if 'pre-baked conductor images' is only a week or two away, it might be better to hold off. 
    * j00bar asked ryansb for a status on 'pre-baked conductor images'
    * ryansb stated he is working to get it pushed out this week. Remaining items include:
        * Community testing and feedback on PR #681
        * Finish release script to build and push pre-baked images to Docker Hub
        * Fix the strange docker/jessie bug mentioned here https://github.com/ansible/ansible-container/pull/681#issuecomment-320706362
    * gregdek asked for instructions on testing. ryansb replied:
        * basically same instructions as running from source to get my branch down locally
        * python ./setup.py prebake --debug --distros centos:7
        * then use a-c as you would on your existing projects
    * gregdek asked, could we push a 0.99 release to accelerate testing? Advisable or no?
    * ryansb feels that pushing right now without further testing might break existing projects
    * j00bar asserted that none of the outstanding issues were blockers to merging the 'pre-baked conductor images' branch into the `develop` branch.
    * chouseknecht raised the point that the branch contains no documentation, which is a blocker to including 'pre-baked conductor images' in a release.
    * The discussion of 'pre-baked conductor images' concluded, with agreement that ryansb would work to complete the following tasks by the end of the week:
        * Merge the pre-bake branch `develop`
        * Finish the release script
        * Write docs
* Finding a person or persons to maintain the openshift-restclient-python / K8s modules
    * fabianvf took ownership of the project
    * chouseknecht gave him admin access to the repo
    * fabianvf stated that he will have time during each ASB sprint to work on maintaining the project
* Discussion of submitting talks to any upcoming conferences
    * j00bar submitted to kubecon
    * It was noted that we missed the windows for All Things Open
    * No other upcoming conferences in the near term 
* Discussion of any outstanding items preventing the 1.0.0 release
    * j00bar noted we should bump the version we're shipping in the Conductor images to latests CE release
