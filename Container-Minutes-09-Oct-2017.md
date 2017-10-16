Attendees:
- fabianvf
- ttomecek
- chouseknecht

Discussion:
- Update on K8s modules (fabianvf)
    - got the k8s_modules and python client built and tagged into RPMs (for downstream distribution with openshift 3.7)
    - worked around the issue causing some APIs to be filtered
- Ansible Container update (chouseknecht)
    - Building RHEL conductor image pushed to container catalog is waiting on j00bar to sort out PYTHONPATH issue. 
    - Did a bit more work on ConfigMaps. Will get a PR out this week. 
- Ansible Container buildah engine (ttomecek)
    - opened a slimmer version of the former PR
    - need to schedule a whiteboard session with j00bar to review engine design details
- Docker modules (chouseknecht)
    - nothing new to report.