See [#170](https://github.com/aws/aws-parallelcluster/issues/170#issuecomment-364270330)

In order to create a user for the cluster, that user needs to exist on all the compute nodes. This can be done easily by using a post_install script. For example:

1. Create users on the head node:

```bash
$ sudo useradd newuser --disabled-password
```

2. Copy keypair, authorized_keys over to the new user's `.ssh` directory:

```
$ sudo cp ~/.ssh/* /home/newuser/.ssh
$ sudo chmod 600 /home/newuser/.ssh
```

3. Create a file in the shared directory (assuming /shared) with the user's username and UID like so:

```bash
$ echo "newuser,`id -u newuser`" >> /shared/userlistfile
$ echo "newuser2,`id -u newuser2`" >> /shared/userlistfile
```

3. Create a script `create_users.sh` that contains:

```bash
#!/bin/bash

. "/etc/parallelcluster/cfnconfig"

IFS=","

if [ "${cfn_node_type}" = "ComputeFleet" ]; then
    while read USERNAME USERID
    do
        # -M do not create home since head node is exporting /homes via NFS
        # -u to set UID to match what is set on the head node
        if ! [ $(id -u $USERNAME 2>/dev/null || echo -1) -ge 0 ]; then
            useradd -M -u $USERID $USERNAME
        fi
    done < "/shared/userlistfile"
fi
```

4. Upload it to s3 and add to your config:

```ini
$ aws s3 cp create_users.sh s3://[your_bucket]/
...
# Update your config with:

[cluster clustername]
s3_read_resource = arn:aws:s3:::[your_bucket]/*
post_install = s3://[your_bucket]/create_users.sh
```

5. Stop and update the running cluster:

```
$ pcluster stop [clustername]
# no need to wait 
$ pcluster update [clustername]
$ pcluster start [clustername]
```
