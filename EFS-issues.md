## Stack Fails creation when using EFS with master and compute subnets in different availability zones (valid for version <= 2.5.1)

### Error

_Affecting pcluster versions <= 2.5.1_

If in your config you have enabled EFS and are using master and compute subnets that are in different availability zones:

```
[vpc diff]
vpc_id = vpc-01234567
master_subnet_id = subnet-0123abcd123 # in us-east-1a
compute_subnet_id = subnet-0123efg123 # in us-east-1b

[efs fs]
shared_dir = /efs
```

Stack creation will fail, this is because we are only creating EFS mount targets in the master AZ and not creating a mount target in the compute AZ.

### Fix

Official fix coming in the next release. Please try to use master and compute subnet that are in the same AZ when using EFS for pcluster versions <= 2.5.1.