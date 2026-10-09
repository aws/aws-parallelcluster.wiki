# Upgrade the NVIDIA GPU driver on a Slurm cluster managed with AWS ParallelCluster

Each AWS ParallelCluster release ships a set of AMIs whose NVIDIA driver has been validated against the ParallelCluster software stack. This guide shows how to upgrade that driver on your cluster.

If you install a different NVIDIA driver version, it is your responsibility to ensure it works with the rest of the software stack: it may well work, but technical support is limited.

> **This tutorial assumes** you are upgrading to **NVIDIA driver `595.91.07`** and **CUDA `13.2.2`** on **Amazon Linux 2023 (x86_64)**. Adapt the versions, package/repository names and architecture in the examples below to your target versions and platform. Use the NVIDIA [CUDA Toolkit downloads](https://developer.nvidia.com/cuda-downloads) and [driver downloads](https://www.nvidia.com/download/index.aspx) pages to determine the correct installer and package names for your platform.

## Overview

To upgrade the NVIDIA software stack, build a new custom AMI with the desired versions using [`pcluster build-image`](https://docs.aws.amazon.com/parallelcluster/latest/ug/pcluster.build-image-v3.html), then roll it out to the compute nodes with [`pcluster update-cluster`](https://docs.aws.amazon.com/parallelcluster/latest/ug/pcluster.update-cluster-v3.html).

This procedure upgrades:

- the **NVIDIA GPU driver**, installed from the [NVIDIA driver local repository](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/index.html#local-repo-installation-of-nvidia-drivers);
- the **NVLink software stack**: Fabric Manager (`nvidia-fabricmanager`), IMEX (`nvidia-imex`) and the NVLink Subnet Manager (`nvlsm`), which must be aligned to the driver version;
- the **CUDA toolkit**, installed from the [NVIDIA CUDA local repository](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/#local-repo-installation), at the version recommended by NVIDIA for the driver (see NVIDIA's [forward compatibility guidance](https://docs.nvidia.com/deploy/cuda-compatibility/latest/forward-compatibility.html));
- the **CUDA samples**, installed from the corresponding [NVIDIA/cuda-samples GitHub repository](https://github.com/NVIDIA/cuda-samples);
- **GDRCopy** built from the [NVIDIA/gdrcopy GitHub repository](https://github.com/NVIDIA/gdrcopy), versioned independently of the driver;
- **Data Center GPU Manager (DCGM)**, installed from the NVIDIA CUDA repository, versioned independently of the driver.

There are two ways to build the custom AMI:

1. **[Custom component (recommended)](#method-1-custom-component-recommended):** you attach a custom [EC2 Image Builder component](https://docs.aws.amazon.com/parallelcluster/latest/ug/Build-v3.html#Build-v3-Components) to the image configuration. This is the recommended approach as it is based on official features.
2. **[DevSettings for ParallelCluster 3.16.0+](#method-2-devsettings-for-parallelcluster-3160)** (simpler, based on experimental features): you override the ParallelCluster cookbook's NVIDIA attributes via `DevSettings`, letting the cookbook install the requested versions.

> **Choosing compatible versions.** The CUDA release you install must be compatible with the driver version. See NVIDIA's [forward compatibility guidance](https://docs.nvidia.com/deploy/cuda-compatibility/latest/forward-compatibility.html) to pick a CUDA version for a given driver. `CUDA_RELEASE_NVIDIA_VERSION` below is the driver version NVIDIA embeds in the CUDA local-repo installer filename for that CUDA release; it is fixed per CUDA version and is generally *not* the driver version you are installing.

> **Note on the OS.** The commands below target **Amazon Linux 2023** (`amzn2023` local-repo package names, `dnf`). Adapt the package/repository names for other operating systems.

## Method 1: Custom component (recommended)

### 1. Create custom component

Create a component document that installs the driver, the NVLink stack, CUDA, GDRCopy and DCGM. Set the versions you want in the `constants` section.

```yaml
name: update-nvidia
description: >-
  Update the NVIDIA software stack: driver, CUDA, Fabric Manager, IMEX, NVLSM, GDRCopy and DCGM.
schemaVersion: 1.0

constants:
  - NVIDIA_DRIVER_VERSION:
      type: string
      value: "595.91.07"
  - ARCH:
      type: string
      value: "x86_64"
  - CUDA_VERSION:
      type: string
      value: "13.2.2"
  # Driver version NVIDIA bundles with the CUDA release, embedded in the CUDA local-repo installer filename.
  # This is fixed per CUDA version and is generally NOT the driver this component installs (NVIDIA_DRIVER_VERSION);
  # it is only used to build the installer file name.
  - CUDA_RELEASE_NVIDIA_VERSION:
      type: string
      value: "595.71.05"
  - GDRCOPY_VERSION:
      type: string
      value: "2.6"
  - DCGM_VERSION:
      type: string
      value: "4.6.1-1"

phases:
  - name: build
    steps:
      - name: InstallDriver
        action: ExecuteBash
        inputs:
          commands:
            - |
              #!/bin/bash
              set -ex

              NVIDIA_DRIVER_VERSION="{{ NVIDIA_DRIVER_VERSION }}"
              ARCH="{{ ARCH }}"
              TMP_DIR="/pcluster-tmp/$(date +"%Y-%m-%dT%H-%M-%S")"

              # Register the driver local repo (kept for the NVLink stack step), then install the driver.
              LOCAL_REPO_PKG="nvidia-driver-local-repo-amzn2023-${NVIDIA_DRIVER_VERSION}"
              LOCAL_REPO_RPM="${LOCAL_REPO_PKG}-1.0-1.${ARCH}.rpm"
              wget -P "${TMP_DIR}" "https://developer.download.nvidia.com/compute/nvidia-driver/${NVIDIA_DRIVER_VERSION}/local_installers/${LOCAL_REPO_RPM}"
              dnf install -y "${TMP_DIR}/${LOCAL_REPO_RPM}"
              dnf clean all

              dnf -y module enable nvidia-driver:open-dkms
              dnf clean all
              dnf install -y nvidia-open nvidia-xconfig xorg-x11-nvidia

              rm -rf "${TMP_DIR}"

      - name: InstallNVLinkStack
        action: ExecuteBash
        inputs:
          commands:
            - |
              #!/bin/bash
              set -ex

              # Fabric Manager and IMEX must match the driver version exactly; NVLSM is installed at
              # the version bundled in the driver local repo registered by InstallDriver.
              NVIDIA_DRIVER_VERSION="{{ NVIDIA_DRIVER_VERSION }}"
              LOCAL_REPO_PKG="nvidia-driver-local-repo-amzn2023-${NVIDIA_DRIVER_VERSION}"

              # Clear stale version locks so the new versions are not filtered out of the transaction.
              dnf versionlock delete nvidia-fabricmanager nvidia-imex nvlsm || true

              # --best is required on Amazon Linux 2023 (dnf.conf ships best=False).
              dnf install -y --best \
                "nvidia-fabricmanager-${NVIDIA_DRIVER_VERSION}-1*" \
                "nvidia-imex-${NVIDIA_DRIVER_VERSION}-1*" \
                nvlsm \
                infiniband-diags libibumad

              dnf versionlock add nvidia-fabricmanager nvidia-imex nvlsm
              dnf remove -y "${LOCAL_REPO_PKG}"

      - name: InstallCuda
        action: ExecuteBash
        inputs:
          commands:
            - |
              #!/bin/bash
              set -ex

              CUDA_VERSION="{{ CUDA_VERSION }}"
              CUDA_RELEASE_NVIDIA_VERSION="{{ CUDA_RELEASE_NVIDIA_VERSION }}"
              ARCH="{{ ARCH }}"
              TMP_DIR="/pcluster-tmp/$(date +"%Y-%m-%dT%H-%M-%S")"

              # CUDA major-minor, e.g. 13.2.2 -> "13.2"; repos/packages use the dashed form "13-2".
              CUDA_MAJOR_MINOR="$(echo "${CUDA_VERSION}" | cut -d. -f1-2)"
              CUDA_MAJOR_MINOR_DASH="${CUDA_MAJOR_MINOR//./-}"
              CUDA_REPO_PKG="cuda-repo-amzn2023-${CUDA_MAJOR_MINOR_DASH}-local"
              CUDA_REPO_RPM="${CUDA_REPO_PKG}-${CUDA_VERSION}_${CUDA_RELEASE_NVIDIA_VERSION}-1.${ARCH}.rpm"
              wget -P "${TMP_DIR}" "https://developer.download.nvidia.com/compute/cuda/${CUDA_VERSION}/local_installers/${CUDA_REPO_RPM}"
              dnf install -y "${TMP_DIR}/${CUDA_REPO_RPM}"
              dnf clean all

              dnf install -y "cuda-toolkit-${CUDA_MAJOR_MINOR_DASH}"
              dnf remove -y "${CUDA_REPO_PKG}"

              # CUDA samples are not in the local repo; they are tagged by CUDA major-minor.
              CUDA_SAMPLES_ARCHIVE="v${CUDA_MAJOR_MINOR}.tar.gz"
              wget -P "${TMP_DIR}" "https://github.com/NVIDIA/cuda-samples/archive/refs/tags/v${CUDA_MAJOR_MINOR}.tar.gz"
              tar xf "${TMP_DIR}/${CUDA_SAMPLES_ARCHIVE}" --directory "/usr/local/"

              rm -rf "${TMP_DIR}"

              CUDA_PATH="/usr/local/cuda"
              echo "export PATH=${CUDA_PATH}/bin:\${PATH}" > /etc/profile.d/pcluster_cuda.sh
              echo "export LD_LIBRARY_PATH=${CUDA_PATH}/lib64:\${LD_LIBRARY_PATH}" >> /etc/profile.d/pcluster_cuda.sh
              chmod +x /etc/profile.d/pcluster_cuda.sh

      - name: InstallGdrcopy
        action: ExecuteBash
        inputs:
          commands:
            - |
              #!/bin/bash
              set -ex

              GDRCOPY_VERSION="{{ GDRCOPY_VERSION }}"
              ARCH="{{ ARCH }}"
              TMP_DIR="/pcluster-tmp/$(date +"%Y-%m-%dT%H-%M-%S")"

              # GDRCopy is not distributed in any package repo; build the RPMs from the release
              # tarball and install them (mirrors the ParallelCluster cookbook's gdrcopy resource).
              dnf install -y dkms rpm-build make check check-devel chkconfig
              wget -P "${TMP_DIR}" "https://github.com/NVIDIA/gdrcopy/archive/refs/tags/v${GDRCOPY_VERSION}.tar.gz"
              tar xf "${TMP_DIR}/v${GDRCOPY_VERSION}.tar.gz" --directory "${TMP_DIR}"
              cd "${TMP_DIR}/gdrcopy-${GDRCOPY_VERSION}/packages"
              CUDA=/usr/local/cuda ./build-rpm-packages.sh
              rpm -Uvh "gdrcopy-kmod-${GDRCOPY_VERSION}-1dkms."*.noarch.rpm
              rpm -Uvh "gdrcopy-${GDRCOPY_VERSION}-1."*".${ARCH}.rpm"
              rpm -Uvh "gdrcopy-devel-${GDRCOPY_VERSION}-1."*.noarch.rpm

              cd /
              rm -rf "${TMP_DIR}"

      - name: InstallDcgm
        action: ExecuteBash
        inputs:
          commands:
            - |
              #!/bin/bash
              set -ex

              DCGM_VERSION="{{ DCGM_VERSION }}"
              CUDA_VERSION="{{ CUDA_VERSION }}"
              ARCH="{{ ARCH }}"
              TMP_DIR="/pcluster-tmp/$(date +"%Y-%m-%dT%H-%M-%S")"

              # DCGM is not installed from a package repo; download the prebuilt RPMs and install the
              # files directly (mirrors the ParallelCluster cookbook's nvidia_dcgm resource). DCGM 4.x
              # ships as a core package plus a CUDA-major variant.
              # The NVIDIA repo path uses "sbsa" for ARM, while the RPM file name uses "aarch64".
              if [ "${ARCH}" = "aarch64" ]; then REPO_ARCH="sbsa"; else REPO_ARCH="x86_64"; fi
              CUDA_MAJOR="$(echo "${CUDA_VERSION}" | cut -d. -f1)"
              DCGM_REPO_URL="https://developer.download.nvidia.com/compute/cuda/repos/amzn2023/${REPO_ARCH}"
              for pkg in "datacenter-gpu-manager-4-core" "datacenter-gpu-manager-4-cuda${CUDA_MAJOR}"; do
                DCGM_RPM="${pkg}-${DCGM_VERSION}.${ARCH}.rpm"
                wget -P "${TMP_DIR}" "${DCGM_REPO_URL}/${DCGM_RPM}"
                dnf install -y "${TMP_DIR}/${DCGM_RPM}"
              done

              rm -rf "${TMP_DIR}"

      - name: Validation
        action: ExecuteBash
        inputs:
          commands:
            - |
              #!/bin/bash
              set -ex

              NVIDIA_DRIVER_VERSION="{{ NVIDIA_DRIVER_VERSION }}"

              source /etc/profile.d/pcluster_cuda.sh
              ls -l /usr/local
              which nvcc
              nvcc --version
              which nvidia-smi
              nvidia-smi

              # Fabric Manager and IMEX must match the driver version exactly.
              for pkg in nvidia-fabricmanager nvidia-imex; do
                installed="$(rpm -q --qf '%{VERSION}' "${pkg}")"
                echo "${pkg} version: ${installed} (driver: ${NVIDIA_DRIVER_VERSION})"
                if [ "${installed}" != "${NVIDIA_DRIVER_VERSION}" ]; then
                  echo "ERROR: ${pkg} ${installed} does not match driver ${NVIDIA_DRIVER_VERSION}" >&2
                  exit 1
                fi
              done

              ## NVLSM, GDRCopy and DCGM are versioned independently of the driver.
              rpm -q nvlsm
              rpm -q gdrcopy gdrcopy-kmod
              rpm -q datacenter-gpu-manager-4-core
              dcgmi --version
```

### 2. Register custom component

Register the document as an EC2 Image Builder component and note the returned ARN:

```bash
aws imagebuilder create-component \
  --name update-nvidia \
  --semantic-version 1.0.0 \
  --platform Linux \
  --data file://update-nvidia.yaml \
  --region <region>
```

### 3. Build the AMI

```yaml
Build:
  InstanceType: g4dn.xlarge          # an instance type with NVIDIA GPUs
  ParentImage: ami-xxxxxxxxxxxxxxxxx  # base OS AMI, e.g. Amazon Linux 2023 (NOT a ParallelCluster AMI)
  Installation:
    NvidiaSoftware:
      Enabled: false                 # the custom component installs NVIDIA; keep the cookbook install off
  Components:
    - Type: arn
      Value: arn:aws:imagebuilder:<region>:<account-id>:component/update-nvidia/1.0.0/1
```

Use this configuration to build a custom AMI with the [`pcluster build-image`](https://docs.aws.amazon.com/parallelcluster/latest/ug/pcluster.build-image-v3.html) command.

## Method 2: DevSettings, for ParallelCluster 3.16.0+

Instead of a custom component, override the cookbook's NVIDIA attributes so it installs the requested versions during the build. This method is simpler but supported only starting ParallelCluster 3.16.0+ and also relies on internal `DevSettings`, which are not officially supported.

```yaml
Build:
  InstanceType: g4dn.xlarge          # an instance type with NVIDIA GPUs
  ParentImage: ami-xxxxxxxxxxxxxxxxx  # base OS AMI, e.g. Amazon Linux 2023 (NOT a ParallelCluster AMI)
DevSettings:
  Cookbook:
    ExtraChefAttributes: |
      {
  "cluster": {
    "nvidia": {
      "enabled": "yes",
      "driver_version": "595.91.07",
      "driver_base_url": "https://developer.download.nvidia.com/compute/nvidia-driver/595.91.07/local_installers",
      "gdrcopy": {
        "version": "2.6",
        "sha256": "c9eaf0593567ac5765d04c48cf7923dacb2644240b35bb5f025edb3bde1d5b4f",
        "base_url": "https://github.com/NVIDIA/gdrcopy/archive/refs/tags/v2.6.tar.gz"
      },
      "dcgm_version": "4.6.1-1",
      "dcgm_base_url": "https://developer.download.nvidia.com/compute/cuda/repos",
      "cuda": {
        "version": "13.2.2",
        "driver_version_suffix": "595.71.05",
        "base_url": "https://developer.download.nvidia.com/compute/cuda/13.2.2/local_installers",
        "samples_base_url": "https://github.com/NVIDIA/cuda-samples/archive/refs/tags"
      }
    }
  }
}
```

Use this configuration to build a custom AMI with the [`pcluster build-image`](https://docs.aws.amazon.com/parallelcluster/latest/ug/pcluster.build-image-v3.html) command.

## Rolling the custom AMI out to a cluster

After successfully building the custom AMI, you can use it for a new cluster, or update the compute nodes of a running cluster by setting the [`Scheduling/SlurmQueues/Queue/Image/CustomAmi`](https://docs.aws.amazon.com/parallelcluster/latest/ug/Scheduling-v3.html#yaml-Scheduling-SlurmQueues-Image-CustomAmi) cluster configuration parameter and launching a [`pcluster update-cluster`](https://docs.aws.amazon.com/parallelcluster/latest/ug/pcluster.update-cluster-v3.html) command. Once the update is applied and the compute nodes have started with the new custom AMI, verify that the new driver version is installed by launching the `nvidia-smi` command.

## Validating the NVIDIA software

Connect to a GPU compute node and check that each component is installed at the expected version:

```bash
# NVIDIA driver: both the installed kernel module and the driver loaded by the running GPU.
modinfo -F version nvidia
nvidia-smi --query-gpu=driver_version --format=csv,noheader

# CUDA toolkit.
/usr/local/cuda/bin/nvcc --version

# NVLink stack: Fabric Manager and IMEX must match the driver version exactly.
rpm -q --qf '%{VERSION}\n' nvidia-fabricmanager nvidia-imex

# NVLSM, GDRCopy and DCGM are versioned independently of the driver.
rpm -q --qf '%{VERSION}\n' nvlsm
rpm -q --qf '%{VERSION}\n' gdrcopy gdrcopy-kmod
rpm -q --qf '%{VERSION}\n' datacenter-gpu-manager-4-core
dcgmi --version
```

Then run a GPU workload through the scheduler (for example, a CUDA sample) and confirm it completes successfully.