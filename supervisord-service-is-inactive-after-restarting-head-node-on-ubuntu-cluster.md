## The issue
The supervisord service is inactive after restarting the head node in a cluster that is running on Ubuntu. This causes the `clustermgtd` daemon to be inactive after restart. Consequently, job submission will fail and the cluster cannot  be updated. This issue only exists on the Ubuntu platform, clusters running on other OSes don't experience this issue.

## The workaround

To overcome the issue, use the steps below:
1. After the head node is restarted, connect to it via ssh
2. Check the `supervisord` service status
```
# supervisord service is inactive
ubuntu@ip-172-31-42-169:~$ systemctl status supervisord.service
● supervisord.service - LSB: Start/stop supervisor
   Loaded: loaded (/etc/init.d/supervisord; generated)
   Active: inactive (dead)
     Docs: man:systemd-sysv-generator(8)
```
3. Start the `supervisord` service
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
5. (optional) Submit a job by launching a compute node to verify that job submission works.