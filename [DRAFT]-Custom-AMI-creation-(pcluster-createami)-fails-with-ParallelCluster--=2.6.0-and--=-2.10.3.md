### The issue

On 2021-05-12 all the Slurm packages other than 20.02.7 and 20.11.7 have been removed from the SchedMD repository. This package is a dependency of the `aws-parallelcluster-cookbook`, which provides the recipes to install and configure the Slurm scheduler. 
The removal of Slurm package causes the execution of the recipes to fail when running a `pcluster createami` command or for those use cases that build the AMI at cluster runtime. This issue does not affect AMIs which already have the aforementioned packages installed.


### Affected ParallelCluster versions

This issue affects all versions of ParallelCluster from v2.6.0 to to v2.10.3 included.

### Error details

When creating AMIs via either the `pcluster createami` command or at cluster runtime, the `slurm_install` recipe in the ParallelCluster cookbook will fail with the following error message:

```
packer status: custom-alinux:     =======================================================================..
packer status: custom-alinux:     error executing action `create` on resource 'remote_file[/opt/parallelc..
packer status: custom-alinux:     =======================================================================..
packer status: custom-alinux:
packer status: custom-alinux:     net::httpserverexception
packer status: custom-alinux:     ------------------------
packer status: custom-alinux:     404 "not found"
```

### The workaround

For v2.10.3 the recommended workaround is to use the archive of a patched cookbook that can be found [here](https://raw.githubusercontent.com/aws/aws-parallelcluster-cookbook/release-2.10/patched-cookbooks/aws-parallelcluster-cookbook-2.10.3.tgz). This cookbook contains the contents of the release-2.10 branch up until [this commit](https://github.com/aws/aws-parallelcluster-cookbook/commit/TODO). It can be used as the value passed to the `-cc` argument of the `pcluster createami` command:

```bash
pcluster createami -ai $BASE_AMI_ID -os $BASE_AMI_OS \
  -cc https://raw.githubusercontent.com/aws/aws-parallelcluster-cookbook/release-2.10/patched-cookbooks/aws-parallelcluster-cookbook-2.10.3.tgz
```
It can also be used as the value of the `custom_chef_cookbook` parameter in the `[cluster]` section of a ParallelCluster configuration file:

```ini
custom_chef_cookbook = https://raw.githubusercontent.com/aws/aws-parallelcluster-cookbook/release-2.10/patched-cookbooks/aws-parallelcluster-cookbook-2.10.3.tgz
```

If you'd like to apply these fixes but do not wish to use the patched cookbook you can do so by making the changes from the following commits:
* https://github.com/aws/aws-parallelcluster-cookbook/commit/TODO