## `pcluster update` failure when updating master server

### Error
*Affecting pcluster v2.5.x*

If executing `pcluster update` with new parameters that require updating the master server, for example `master_instance_type`, the update will fail with error `Interface: [eni-*] in use.`

Github issue: https://github.com/aws/aws-parallelcluster/issues/1628

### Workaround

Prior to `pcluster update`, terminate the master server manually, then execute `pcluster update`.

*If you connected to the master server before, you might see an offending ssh key warning when trying to connect to the new master server after the update. Remove the ssh key entry from `~/.ssh/known_hosts` manually before connecting to the new master server.*