### The issue
On 2022-06-13, version 2.0-12 of the [aws-cfn-bootstrap package](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/releasehistory-aws-cfn-bootstrap.html) was released. This package contains [AWS CloudFormation helper scripts](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-helper-scripts-reference.html). This package depends on `pystache` python package, which depends on `setuptools` python package.
The new version of `aws-cfn-bootstrap` package limits `pystache` version to `<=0.5.4`. Because of [a breaking change](https://setuptools.pypa.io/en/latest/history.html#v58-0-0) in `setuptools==58.0.0`, `pystache==0.5.4` is incompatible with `setuptools>=58.0.0`. 

In conclusion, if `setuptools>=58.0.0` is installed in the base AMI, AMIs creation using `pcluster build-image` (ParallelCluster 3.x) or `pcluster createami` (ParallelCluster 2.x) fails because of `aws-cfn-bootstrap package` installation failure. 

### Affected ParallelCluster versions and AMIs

This issue affects all versions of ParallelCluster up to v3.1.4 and v2.11.7 when the base AMI of `pcluster build-image` or `pcluster createami` contains `setuptools>=58.0.0`. As of 2022-06-17, we know Deep Learning AMI (Ubuntu 20.04) is affected.

### Error details

When building AMIs via the `pcluster build-image` or `pcluster createami` commands the process fails with the following error message, that can be found in the build log:

```bash
if [[ ${OS} =~ ^(centos7|ubuntu(18|20)04)$ ]]; then
  curl --retry 3 -L -o /tmp/aws-cfn-bootstrap-latest.tar.gz https://s3.amazonaws.com/cloudformation-examples/aws-cfn-bootstrap-py3-latest.tar.gz
  pip3 install /tmp/aws-cfn-bootstrap-latest.tar.gz
fi
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  3  578k    3 19035    0     0  43359      0  0:00:13 --:--:--  0:00:13 43261
100  578k  100  578k    0     0   622k      0 --:--:-- --:--:-- --:--:--  621k
  error: subprocess-exited-with-error
  
  × python setup.py egg_info did not run successfully.
  │ exit code: 1
  ╰─> [3 lines of output]
      pystache: using: version '62.4.0' of <module 'setuptools' from '/usr/local/lib/python3.8/dist-packages/setuptools/__init__.py'>
      Warning: 'classifiers' should be a list, got type 'tuple'
      error in pystache setup command: use_2to3 is invalid.
      [end of output]
```

#### Note
* for ParallelCluster 3.x the build log events can be retrieved using the command `pcluster get-image-log-events`
* for ParallelCluster 2.x the build log file path (packer log) is printed by the `pcluster createami` command  

### The workaround
#### v3.0.2
For v3.0.2 the workaround is to patch the ParallelCluster ImageBuilder Component using the provided script
1. create a script named `patch_pcluster.sh` with the following content:

```bash
#!/bin/bash
PCLUSTER_MAIN_COMPONENT_FILE="$(find "$(dirname $(which pcluster))/../" -name "parallelcluster.yaml")"
echo "Found PCluster main component file at (${PCLUSTER_MAIN_COMPONENT_FILE})."
echo "Backing up original file to ${PCLUSTER_MAIN_COMPONENT_FILE}.BAK"
cp "${PCLUSTER_MAIN_COMPONENT_FILE}" "${PCLUSTER_MAIN_COMPONENT_FILE}.BAK"
echo "Patching it..."
sed -i 's/"pip2"/"pip3"/g' "${PCLUSTER_MAIN_COMPONENT_FILE}"
sed -i 's/"pip"/"pip3"/g' "${PCLUSTER_MAIN_COMPONENT_FILE}"
sed -i 's/aws-cfn-bootstrap-latest.tar.gz/aws-cfn-bootstrap-py3-2.0-10.tar.gz/g' "${PCLUSTER_MAIN_COMPONENT_FILE}"
sed -i 's/aws-cfn-bootstrap-py3-latest.tar.gz/aws-cfn-bootstrap-py3-2.0-10.tar.gz/g' "${PCLUSTER_MAIN_COMPONENT_FILE}"
echo "Patch done. You can now start build AMI process with 'pcluster build-image' command"
```

2. make the script executable and execute it
```bash
chmod +x patch_pcluster.sh
./patch_pcluster.sh
``` 

You can now use the `pcluster build-image` command to create a custom AMI.
For example, create the following build configuration file `build.yaml`:
```yaml
Region: eu-south-1
Build:
  ParentImage: ${BASE_AMI_ID}
  InstanceType: c5.12xlarge
```
And run the following command to create the image:
```bash
pcluster build-image --image-id fixed-ubuntu2004 --image-configuration build.yaml --region ${AWS_REGION}
```

#### v2.11.3
Workaround to be provided