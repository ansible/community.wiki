# Frequently asked questions about Ansible VMware module

vmware_guest : 

Disk change scenarios - 


| Sr.No. | Scenario | Tested| Idempotency |
|--------|----------|-------|-------------|
| 1. | Add More than 15 disks | No | No |
| 2. | Remove disks | Yes | Yes | 
| 3. | Reduce the size of disk | Yes | Yes |
| 4. | Increase the size of disk | Yes | Yes |
