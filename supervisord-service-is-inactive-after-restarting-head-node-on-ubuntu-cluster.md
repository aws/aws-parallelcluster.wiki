## The issue
The supervisord service is inactive after stopping and restarting head node in cluster with ubuntu platform. It causes clustermgtd daemon inactive. In that case, job submission will fail and cluster can't be updated. The issue only exists on ubuntu platform, clusters with alinux2 and centos7/8 OSes don't have this issue.

## The workaround

To overcome the issue, there are steps:
1. After head node restarted, ssh into the head node
2. Check the supervisord service status
```
# supervisord service is inactive
ubuntu@ip-172-31-42-169:~$ systemctl status supervisord.service
● supervisord.service - LSB: Start/stop supervisor
   Loaded: loaded (/etc/init.d/supervisord; generated)
   Active: inactive (dead)
     Docs: man:systemd-sysv-generator(8)
```
3. Start supervisord service
```
sudo service supervisor start
```
4. Check the supervisord service status again
```
ubuntu@ip-172-31-42-169:~$ systemctl status supervisord.service
● supervisord.service - LSB: Start/stop supervisor
   Loaded: loaded (/etc/init.d/supervisord; generated)
   Active: active (running) since Fri 2021-09-17 19:56:36 UTC; 13s ago
     Docs: man:systemd-sysv-generator(8)
  Process: 1755 ExecStart=/etc/init.d/supervisord start (code=exited, status=0/S
    Tasks: 4 (limit: 4915)
   CGroup: /system.slice/supervisord.service
           ├─1778 /opt/parallelcluster/pyenv/versions/3.7.10/envs/cookbook_virtu
           ├─1786 /opt/parallelcluster/pyenv/versions/3.7.10/envs/node_virtualen
           └─1796 /opt/parallelcluster/pyenv/versions/3.7.10/envs/cookbook_virtu

```
5. (optional) Submit a job by launching a compute node to verify job submission works.