### Problem description

The Linux Kernel community recently [introduced](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/commit/?id=9011e49d54dcc7653ebb8a1e05b5badb5ecfa9f9) a change that is incompatible with EFA and Nvidia drivers. This change has propagated to recent releases of Linux distributions including Amazon Linux. When using instance types with [GPUDirect RDMA](https://docs.nvidia.com/cuda/gpudirect-rdma/index.html) (the option to write/read directly from the EFA device to the GPU memory), EFA kernel module is unable to retrieve GPU memory information. 

Nvidia introduced a [open-source (OSS) version](https://github.com/NVIDIA/open-gpu-kernel-modules) of their drivers, known as OpenRM, that is compatible with this kernel change. EFA released a new version, 1.29.0, that is compatible with recent kernels and with OSS Nvidia driver.

The use of P4 or P5 instance types, with a recently released Linux Kernel RPM, in combination with EFA and the non-OSS Nvidia drivers (ParallelCluster < 3.8.0) will cause the communication between your workload nodes (via EFA) to stop working.

Starting from ParallelCluster 3.8.0 we installed the OSS Nvidia drivers and EFA 1.29.0, as default in all official ParallelCluster AMIs, to permit the customers to use recent kernels and safely ingest security fixes.

Unfortunately, OSS Nvidia drivers can only be used on any Turing, Ampere, Hopper or later GPU. Full list of compatible GPUs is available [here](https://github.com/NVIDIA/open-gpu-kernel-modules?tab=readme-ov-file#compatible-gpus). This means that P3, P2, G3 and G2 instances are no longer supported with official ParallelCluster 3.8.0+ AMIs.

### Impact

P4 or P5 instance types in combination with EFA and the non-OSS Nvidia drivers (**ParallelCluster <= 3.7.2**) won’t work after updating Linux kernel starting with the following version numbers: 4.14.326, 5.4.257, 5.10.195, 5.15.131, 6.1.52. In the logs you can find an error like the following:

```
kernel: failing symbol_get of non-GPLONLY symbol nvidia_p2p_get_pages.
```

P3, P2, G3 and G2 instances, with **ParallelCluster >= 3.8.0** official AMIs, are unable to bootstrap. You can find in the logs of the failing instances an error like the following:

```
[2024-01-10T18:34:22+00:00] FATAL: Mixlib::ShellOut::ShellCommandFailed: gdrcopy[Configure gdrcopy] (aws-parallelcluster-platform::nvidia_config line 22) had an error: Mixlib::ShellOut::ShellCommandFailed: service[gdrcopy] (aws-parallelcluster-platform::nvidia_config line 103) had an error: Mixlib::ShellOut::ShellCommandFailed: Expected process to exit with [0], but received '1'init-output
---- Begin output of ["/bin/systemctl", "--system", "start", "gdrcopy"] ----
STDOUT:
STDERR: Job for gdrcopy.service failed because the control process exited with error code. See "systemctl status gdrcopy.service" and "journalctl -xe" for details.
---- End output of ["/bin/systemctl", "--system", "start", "gdrcopy"] ----
Ran ["/bin/systemctl", "--system", "start", "gdrcopy"] returned
+ error_exit 'Failed to run bootstrap recipes. If --norollback was specified, check /var/log/cfn-init.log and /var/log/cloud-init-output.log.'
+ echo 'Bootstrap failed with error: Failed to run bootstrap recipes. If --norollback was specified, check /var/log/cfn-init.log and /var/log/cloud-init-output.log.'
Bootstrap failed with error: Failed to run bootstrap recipes. If --norollback was specified, check /var/log/cfn-init.log and /var/log/cloud-init-output.log.
```

How to check affected components:

* Kernel version: `uname -r`
* Installed Nvidia driver version: `nvidia-smi`
* Nvidia license of the kernel: `modinfo -F license nvidia`, it will return `Dual MIT/GPL` or `NVIDIA` for the open source or closed driver, respectively
* GDRCopy version: `modinfo -F version gdrdrv`
* EFA installed version: `cat /opt/amazon/efa_installed_packages | grep -E -o "EFA installer version: [0-9.]+"`



### Mitigation for ParallelCluster <= 3.7.2 - How to create a custom AMI with Open Source Nvidia drivers for P4 and P5

If you’re using ParallelCluster 3.7.2 and you’re using official ParallelCluster AMIs, you will be affected by the issue only if you update the kernel to a newer version.

A first alternative is to lock kernel. The instructions for that can be found in the DLAMI release notes in the kernel section: https://aws.amazon.com/releasenotes/aws-deep-learning-base-ami-amazon-linux-2/. Going forward, you should migrate to the OSS Nvidia driver to keep your ability to ingest security fixes in the kernel.

To build a custom AMI for 3.7.2 with an updated kernel and with OSS Nvidia drivers, you need to create your base AMI with EFA and OSS Nvidia driver installed on it and then use this image as [`ParentImage`](https://docs.aws.amazon.com/parallelcluster/latest/ug/Build-v3.html#yaml-build-image-Build-ParentImage) for the [build-image](https://docs.aws.amazon.com/parallelcluster/latest/ug/pcluster.build-image-v3.html) approach to install ParallelCluster stuff on top of it.

Select the base AMI you prefer and launch an instance for it. 
Login to the instance and install: Nvidia, Cuda, Fabric Manager, GDRCopy and EFA:

* to install OSS Nvidia drivers, the Nouveau drivers must first be disabled. Each distribution of Linux has a different method for disabling Nouveau, see [official instructions](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#disabling-nouveau),
* [install](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html) Nvidia drivers, [](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html)selecting the appropriate driver version you prefer but adding the `-m=kernel-open` flag to the `nvidia.run` command:
  ```
  sudo CC=/usr/bin/gcc10-gcc ./nvidia.run --silent --dkms --disable-nouveau --no-cc-version-check -m=kernel-open
  ```
* [install](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#runfile-installation) CUDA,
* [install](https://docs.nvidia.com/datacenter/tesla/fabric-manager-user-guide/index.html) Nvidia Fabric manager,
* install [GDRCopy](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa-start-nccl-base.html#nccl-start-base-gdrcopy) to improve libfabric performances,
* install EFA 1.29.0+ in the AMI, by following [official documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa-start.html#efa-start-enable).

Then create new AMI starting from this. An alternative approach to this is to start from a ParallelCluster official AMIs, update the kernel and then uninstall existing Nvidia drivers, GDRCopy and EFA, and install an updated GDRCopy and EFA version and OSS Nvidia drivers. 


### Mitigation for ParallelCluster == 3.8.0 - How to build a custom AMI with Closed Source Nvidia drivers for P3, P2, G3 and G2

If you want to use P3, P2, G3 or G2 instance types in ParallelCluster 3.8.0 you need to build your own custom AMI. 
The possibility to choose between Open and Closed Source drivers [has been introduced](https://download.nvidia.com/XFree86/Linux-x86_64/515.43.04/README/kernel_open.html) in the Nvidia installer starting from Nvidia version 515.

To build a custom AMI for ParallelCluster == 3.8.0. with non-OSS Nvidia drivers, you can follow the [build-image](https://docs.aws.amazon.com/parallelcluster/latest/ug/pcluster.build-image-v3.html) approach.
Through an attribute, specified at AMI creation time, it’s possible to select the version of Nvidia drivers to install but up to ParallelCluster 3.8.0 is not possible to choose between Closed and Open Source Nvidia drivers. This means that if you’re using ParallelCluster 3.8.0, you need to use an Nvidia version where the installer does not permit to choose the open source version of the drivers (e.g. 470).

You should:

* use a GPU instance type for the build,
* select the ParentImage you prefer,
* pass an old non-OSS Nvidia version driver (<515) as `ExtraChefAttributes` (e.g. `470.223.02`),
* Nvidia drivers, CUDA, Fabric Manager, GDRCopy and EFA will be installed by the build-image process.

```
Build:
  InstanceType: p2.xlarge # graphic instance type
  ParentImage: ami-0c0b74d29acd0cd97 # amzn2-ami-kernel-5.10-hvm-2.0.20240109.0-x86_64-gp2 us-east-1
  Imds:
    ImdsSupport: v2.0
DevSettings:
  Cookbook:
    ExtraChefAttributes: |
      {"cluster": {"nvidia": {"enabled": true, "driver_version": "470.223.02"}}}
```

If you want to use in the same cluster, instance types with [GPUDirect RDMA](https://docs.nvidia.com/cuda/gpudirect-rdma/index.html) support, like P4 and P5, you should use the official ParallelCluster AMIs for the related Compute Resources.


### Mitigation for ParallelCluster > 3.8.0 (not available yet) - How to build a custom AMI with Closed Source Nvidia drivers for P3, P2, G3 and G2

For ParallelCluster > 3.8.0 [we added](https://github.com/aws/aws-parallelcluster-cookbook/pull/2615) the possibility to select the type of NVIDIA kernel to install. It means that through an attribute, specified at AMI creation time, it’s possible to select both the version and the type of Nvidia drivers to install.

This is useful if you want to use P3, P2, G3 or G2 instance and want to create an AMI with a recent version of non-OSS Nvidia drivers.

To build a custom AMI for ParallelCluster > 3.8.0, with non-OSS Nvidia drivers you can follow the [build-image](https://docs.aws.amazon.com/parallelcluster/latest/ug/pcluster.build-image-v3.html) approach:
* use a GPU instance type for the build,
* select the ParentImage you prefer,
* select the Nvidia driver version you prefer and pass it as `ExtraChefAttributes` (e.g. `535.129.03`),
* Nvidia drivers, CUDA, Fabric Manager, GDRCopy and EFA will be installed by the build-image process.

```
Build:
  InstanceType: p2.xlarge # graphic instance type
  ParentImage: ami-0c0b74d29acd0cd97 # amzn2-ami-kernel-5.10-hvm-2.0.20240109.0-x86_64-gp2 us-east-1
  Imds:
    ImdsSupport: v2.0
DevSettings:
  Cookbook:
    ExtraChefAttributes: |
      {"cluster": {"nvidia": {"enabled": true, "driver_version": "470.223.02", "`kernel_open`": true }}}
```

If you want to use in the same cluster, instance types with [GPUDirect RDMA](https://docs.nvidia.com/cuda/gpudirect-rdma/index.html) support, like P4 and P5, you should use the official ParallelCluster AMIs for the related Compute Resources.



### References

AWS

* [EC2 Instance types and GPU correspondence](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html#public-nvidia-driver)
* [GPU powered instance-types supported by EFA](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa-start-nccl-base.html#nccl-start-base-gdrcopy)
* [RDMA EFA support](https://aws.amazon.com/about-aws/whats-new/2020/11/efa-supports-nvidia-gpudirect-rdma/)
* [Instructions to pin kernel](https://aws.amazon.com/releasenotes/aws-deep-learning-base-ami-amazon-linux-2/)

Nvidia

* [Open RM documentation](https://developer.nvidia.com/blog/nvidia-releases-open-source-gpu-kernel-modules/)
* [OpenRM compatible GPUs](https://github.com/NVIDIA/open-gpu-kernel-modules?tab=readme-ov-file#compatible-gpus)
* [OpenRM introduction](https://download.nvidia.com/XFree86/Linux-x86_64/515.43.04/README/kernel_open.html)
* [GPUDirect RDMA documentation](https://docs.nvidia.com/cuda/gpudirect-rdma/index.html)

Linux

* [Kernel Source change](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/commit/?id=9011e49d54dcc7653ebb8a1e05b5badb5ecfa9f9)


