## Stack Fails creation when specifying `imported_file_chunk_size`

### Error

If in your config you have:

```
[fsx fs]
shared_dir = /fsx
storage_capacity = 14400
imported_file_chunk_size = 1024
```

Stack creation will fail, this is because the `import_path` is required when using `imported_file_chunk_size` or `export_path`.

### Fix

Add `import_path` to your FSx config.

```
[fsx fs]
shared_dir = /fsx
storage_capacity = 14400
import_path = s3://your_bucket
imported_file_chunk_size = 1024
```

## File System fails creation when using requester-pay Buckets

### Error 

If during stack creation you see this:

```bash
$ pcluster create fsx-requester-pay-s3
Beginning cluster creation for cluster: fsx-requester-pay-s3
Creating stack named: parallelcluster-fsx-requester-pay-s3
Status: parallelcluster-fsx-requester-pay-s3 - ROLLBACK_IN_PROGRESS
Cluster creation failed.  Failed events:
  - AWS::CloudFormation::Stack EBSCfnStack Resource creation cancelled
  - AWS::IAM::InstanceProfile RootInstanceProfile Resource creation cancelled
  - AWS::EC2::EIPAssociation AssociateEIP Resource creation cancelled
  - AWS::CloudFormation::Stack FSXSubstack Embedded stack arn:aws:cloudformation:us-east-1:753979222379:stack/parallelcluster-fsx-requester-pay-s3-FSXSubstack-1WHT3VJ4298XE/ed68b7e0-3c3f-11e9-a755-0e0d3a451244 was not successfully created: The following resource(s) failed to create: [FileSystem].
```

And your config specifies a bucket with the **requester-pay** model:

```
[fsx fs]
shared_dir = /fsx
storage_capacity = 3600
imported_file_chunk_size = 1024
import_path = s3://gcgrid . # requester pay bucket
```

See [#901](https://github.com/aws/aws-parallelcluster/issues/901)

#### Fix

The bucket doesn't allow the `GetBucketAcl` Permission. You can check it by:

```
$ aws s3api get-bucket-acl --bucket gcgrid
An error occurred (AccessDenied) when calling the GetBucketAcl operation: Access Denied
```

If you are the bucket owner you can add this permission to the bucket. Otherwise contact the bucket owner and have them add it.

