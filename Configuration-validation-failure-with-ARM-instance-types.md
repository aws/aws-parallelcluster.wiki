### The issue

Beginning on 2021-02-25 the creation of clusters with ARM instances started failing. The problem affects all use cases where ARM instance types (for example m6g.*, c6g.*, c6gn.* etc.) are used in the cluster configuration for either the head or compute nodes. The issue affects the `pcluster create` and `pcluster update` commands. Cluster configurations using instance types of different architectures (e.g. x86_64) are not affected. 
 Only the validations performed in ParallelCluster CLI are impacted by this issue; the creation of the cluster stack itself is not affected, and existing clusters using ARM instances will continue to work. The issue is due to a dryrun call that is performed during configuration validation, which always uses the x86_64 Amazon Linux AMI as parameter.

### Affected ParallelCluster versions

The issue affects all versions from 2.8.0 to 2.10.1 when ARM instances are used.

### Error details

When using the `pcluster create` or `pcluster update` command with a configuration containing a arm64 instance type an error will be thrown like the one below:

 ```
 ERROR: Unable to validate configuration parameters for instance type 'c6g.medium'. Please double check your cluster configuration.
 The architecture 'arm64' of the specified instance type does not match the architecture 'x86_64' of the specified AMI. Specify an instance type and an AMI that have matching architectures, and try again. You can use 'describe-instance-types' or 'describe-images' to discover the architecture of the instance type or AMI.
 ```

### The workaround

Since the issue involves only the validation phase in the CLI and not the cluster creation itself, the workaround is just to disable sanity checks in the configuration:

 ```
 [global]
 ...
 sanity_check = false
 ```

 Be aware that setting `sanity_check = false` disables all validations for cluster configuration settings with the risk to propagate invalid settings data to the cluster.

### The fix

The issue was fixed in the develop branch by patch [#2487](https://github.com/aws/aws-parallelcluster/pull/2487) and released in version 2.10.2.