# Upgrade Slurm in an AWS ParallelCluster cluster

An AWS ParallelCluster release comes with a set of AMIs for the supported operating systems and EC2 platforms. Each AMI contains a software stack, including the Slurm version that was validated at ParallelCluster release time.

This page describes how to upgrade Slurm on a cluster you already created.

> [**IMPORTANT**] The supported way to update to a newer Slurm is to create a new cluster with a ParallelCluster release that ships it. Use this procedure only when you must patch an existing cluster in place and cannot recreate it, for example due to a critical Slurm bug or security fix.
>
> Only the Slurm version shipped with your ParallelCluster release is validated by AWS; after you upgrade, verifying that the cluster still works is your responsibility.

## Before you begin

Familiarize yourself with the official Slurm upgrade procedure: [https://slurm.schedmd.com/upgrades.html](https://slurm.schedmd.com/upgrades.html). The following procedure is a simplified version which only covers the requirements for a ParallelCluster cluster.

1. **Plan for cluster maintenance.** This procedure requires downtime. If you want to block access to the cluster, ensure login nodes are scaled down to zero for the whole duration of the procedure.
2. **Identify the target Slurm version to update to.** Slurm supports in-place updates within a compatibility window ([https://slurm.schedmd.com/upgrades.html#compatibility_window](https://slurm.schedmd.com/upgrades.html#compatibility_window)), which depends on the major version currently running. Prefer the latest patch on the same major version used by your cluster. Upgrade to a different major only if the fix you need is not available on the major version used by your cluster.
3. **Identify the Slurm source archive URL to use.** ParallelCluster compiles Slurm from sources. Slurm sources are available for each version at [https://github.com/SchedMD/slurm/tags](https://github.com/SchedMD/slurm/tags) (e.g. `https://github.com/SchedMD/slurm/releases/tag/slurm-25-11-8-1`). ParallelCluster also keeps a mirror of Slurm releases that are shipped with ParallelCluster in S3 buckets (`https://<region>-aws-parallelcluster.s3.<region>.<url-suffix>/archives/dependencies/slurm/<tag>.tar.gz`, e.g. `https://us-east-1-aws-parallelcluster.s3.us-east-1.amazonaws.com/archives/dependencies/slurm/slurm-25-11-8-1.tar.gz`).
4. **Check if your cluster is using Slurm accounting**. If you are upgrading to a new Slurm major version, the first start of the new `slurmdbd` migrates the accounting database to the new schema. The migration is one-way, that is the older Slurm cannot read the converted database, so the backup you take in [Step 3](#step-3-back-up) is the only way back.\
   If your cluster configuration contains `Scheduling/SlurmSettings/ExternalSlurmdbd`, accounting runs on a separate instance that this procedure does not cover. Slurm requires `slurmdbd` to be at the same major version as `slurmctld` or higher, so that instance must be upgraded first, and every cluster that shares it must stay stopped until its upgrade is complete. See [Appendix A](#appendix-a-clusters-with-an-external-slurmdbd-instance).
5. **Check if your are using plugins and libraries built against Slurm.** If you are upgrading to a new Slurm major version, `libslurm` changes, so anything linked against it (e.g. SPANK plugins, custom `job_submit` plugins) must be recompiled. Building them against the new Slurm is your responsibility. A plugin listed as `required` in `plugstack.conf` prevents `slurmd` from accepting jobs if it fails to load, so plan the rebuild before upgrading Slurm.See [Appendix B](#appendix-b-plugins-and-libraries-built-against-slurm).

## Step Overview

- [ ] 1. [Stop the compute fleet](#step-1-stop-the-compute-fleet)
- [ ] 2. [Stop the daemons on the head node](#step-2-stop-the-daemons-on-the-head-node)
- [ ] 3. [Back up](#step-3-back-up)
- [ ] 4. [Install the new Slurm version](#step-4-install-the-new-slurm-version-on-head-node)
- [ ] 5. [Start the daemons](#step-5-start-the-daemons-on-head-node)
- [ ] 6. [Start the compute fleet](#step-6-start-the-compute-fleet)
- [ ] 7. [Verify the cluster](#step-7-verify-the-cluster-on-head-node)

## Step 1. Stop the compute fleet

Execute this step on a machine with `pcluster` installed.

> [**WARNING**] Running jobs are interrupted, and jobs that cannot be requeued are lost. If you can wait, stop new submissions and let running jobs finish before stopping the fleet.

```bash
pcluster update-compute-fleet --cluster-name <cluster_name> --status STOP_REQUESTED
```

Confirm compute fleet is stopped:

```bash
$ pcluster describe-compute-fleet --cluster-name <cluster_name>
{
  "status": "STOPPED",
  ...
}
```

## Step 2. Stop the daemons on the head node

Log in to the head node and stop the ParallelCluster daemons and the Slurm daemons.

```bash
SUPERVISORCTL=$(ls /opt/parallelcluster/pyenv/versions/*/envs/cookbook_virtualenv/bin/supervisorctl)
sudo $SUPERVISORCTL stop clusterstatusmgtd
sudo $SUPERVISORCTL stop clustermgtd
sudo systemctl stop slurmrestd       # only if present
sudo systemctl stop slurmctld
sudo systemctl stop slurmdbd         # only if accounting is enabled on the head node
```

## Step 3. Back up

1. **Backup the Slurm controller state and Slurm installation.** Execute the following from the head node to create a backup of the Slurm state:
   
   Confirm the state file location:

   ```bash
   $ grep -rih StateSaveLocation /opt/slurm/etc/
   StateSaveLocation=/var/spool/slurm.state
   ```
   Back up the state file:
   ```bash
   STATE_BACKUP_PATH="/opt/slurm_state_backup_$(date -u +%Y%m%d-%H%M%S).tar.gz"
   sudo tar -czf "${STATE_BACKUP_PATH}" -C /var/spool slurm.state
   sudo tar -tzf "${STATE_BACKUP_PATH}" >/dev/null || echo "The slurm state backup archive is not readable. Please retry because having the backup readable is important!"
   INSTALLATION_BACKUP_PATH="/opt/slurm_backup_$(date -u +%Y%m%d-%H%M%S).tar.gz"
   sudo tar -czf "${INSTALLATION_BACKUP_PATH}" -C /opt slurm
   sudo tar -tzf "${INSTALLATION_BACKUP_PATH}" >/dev/null || echo "The slurm installation backup archive is not readable. Please retry because having the backup readable is important!"
   ```
2. **Backup the accounting database**, if accounting is enabled. How to back it up depends on how the database is deployed, so this page does not prescribe a procedure. See [Slurm's `slurmdbd` upgrade guidance](https://slurm.schedmd.com/upgrades.html#slurmdbd) and the [Amazon RDS documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_CommonTasks.BackupRestore.html) if your database runs on RDS. The Slurm daemons are already stopped at this point, so the database is not changing while you back it up.

## Step 4. Install the new Slurm version on Head Node 

Save the script below as `rebuild_slurm.sh` on the head node and run it as root with the Slurm version you selected:

```bash
sudo SLURM_VERSION_NEW=slurm-25-11-8-1 ./rebuild_slurm.sh
```

If the cluster has no internet access, you can point the script at the ParallelCluster bucket in your Region:

```bash
sudo SLURM_VERSION_NEW=slurm-25-11-8-1 \
       SLURM_SOURCE_URL=https://us-east-1-aws-parallelcluster.s3.us-east-1.amazonaws.com/archives/dependencies/slurm/slurm-25-11-8-1.tar.gz \
       ./rebuild_slurm.sh
```

The script builds the new version with the same options ParallelCluster used for the shipped build, and replaces the installation in `/opt/slurm`:

- It refuses to run while `slurmctld` or `slurmdbd` is active.
- It builds the new version before it uninstalls anything, so a build failure leaves the existing installation intact.
- It runs `make uninstall` from the source tree of the installed version, then `make install`, `make install-contrib` and `ldconfig` from the new version. `/opt/slurm/etc` is not touched, so your Slurm configuration is preserved.

```bash
#!/bin/bash
#
# Core step of a Slurm upgrade on an AWS ParallelCluster node: build the new release and swap it into
# /opt/slurm. It does not stop or start any daemon, and it does not stop the compute or login nodes.
#
# Run it as root, only after you have stopped the compute fleet and the Slurm daemons,
# and taken your backups. See the wiki page for the surrounding steps.

set -euo pipefail

SLURM_VERSION_NEW="${SLURM_VERSION_NEW:-slurm-25-11-8-1}"

readonly SOURCE_URL="${SLURM_SOURCE_URL:-https://github.com/SchedMD/slurm/archive/${SLURM_VERSION_NEW}.tar.gz}"

readonly PREFIX="/opt/slurm"
readonly CACHE_DIR="/etc/chef/local-mode-cache/cache"
readonly SOURCE_DIR="${CACHE_DIR}/slurm-${SLURM_VERSION_NEW}"
log() { printf '%s %s\n' "$(date -u +%Y-%m-%dT%H:%M:%SZ)" "$*"; }
fail() { log "ERROR: $*" >&2; exit 1; }

[[ ${EUID} -eq 0 ]] || fail "Run this script as root"
[[ -d "${CACHE_DIR}" ]] || fail "The Chef cache directory ${CACHE_DIR} does not exist"
systemctl is-active --quiet slurmctld.service &&
    fail "slurmctld is still running. Stop the Slurm daemons before running this script."
systemctl is-active --quiet slurmdbd.service &&
    fail "slurmdbd is still running. Stop the Slurm daemons before running this script."

# The slurmdbd binary is installed whether or not accounting is enabled on this cluster, so it is a dependable place to read the installed version from.
current_version=""                                                                                                                                                                                                                                          
for binary in "${PREFIX}/sbin/slurmctld" "${PREFIX}/sbin/slurmdbd"; do                                                                                                                                                                                      
    [[ -x "${binary}" ]] || continue                                                                                                                                                                                                                        
    current_version="$("${binary}" -V 2>/dev/null |                                                                                                                                                                                                         
        awk 'match($0, /[0-9]+\.[0-9]+\.[0-9]+/) { print substr($0, RSTART, RLENGTH); exit }' || true)"                                                                                                                                                     
    if [[ -n "${current_version}" ]]; then                                                                                                                                                                                                                  
        break                                                                                                                                                                                                                                               
    fi                                                                                                                                                                                                                                                      
done
current_version="$("${PREFIX}/sbin/slurmdbd" -V |
    awk 'match($0, /[0-9]+\.[0-9]+\.[0-9]+/) { print substr($0, RSTART, RLENGTH); exit }')"
[[ -n "${current_version}" ]] || fail "Unable to determine the installed Slurm version"
log "Installed Slurm version: ${current_version}"

# The Chef cache holds the source tree the running version was built from, and its Makefile is what can uninstall that version cleanly.
current_source_dirs=()
while IFS= read -r line; do current_source_dirs+=("${line}"); done < <(
    find "${CACHE_DIR}" -mindepth 1 -maxdepth 1 -type d -name "slurm-slurm-${current_version//./-}-*"
)
((${#current_source_dirs[@]} == 1)) ||
    fail "Expected one source directory for Slurm ${current_version} under ${CACHE_DIR}, found ${#current_source_dirs[@]}"
current_source_dir="${current_source_dirs[0]}"
[[ -f "${current_source_dir}/Makefile" ]] || fail "${current_source_dir}/Makefile is missing"

# Build before uninstalling anything: a build failure then leaves the existing installation intact.
log "Downloading and building Slurm ${SLURM_VERSION_NEW}"
rm -rf "${SOURCE_DIR}"
curl --fail --location --silent --show-error --retry 3 \
    --output "${CACHE_DIR}/${SLURM_VERSION_NEW}.tar.gz" "${SOURCE_URL}"
gzip --test "${CACHE_DIR}/${SLURM_VERSION_NEW}.tar.gz" || fail "The downloaded archive is not a valid gzip archive"
tar -xf "${CACHE_DIR}/${SLURM_VERSION_NEW}.tar.gz" -C "${CACHE_DIR}"
[[ -d "${SOURCE_DIR}" ]] || fail "Expected the extracted source directory ${SOURCE_DIR}"

# The build toolchain ParallelCluster used for the shipped build lives in the cookbook virtual environment.
activate_paths=()
while IFS= read -r line; do activate_paths+=("${line}"); done < <(
    find /opt/parallelcluster/pyenv -type f -path '*/cookbook_virtualenv/bin/activate'
)
((${#activate_paths[@]} == 1)) || fail "Expected exactly one cookbook virtual environment"
# shellcheck disable=SC1090
source "${activate_paths[0]}"

(
    cd "${SOURCE_DIR}"
    # These are the same flags ParallelCluster builds the shipped Slurm with. Dropping any of them silently
    # removes a feature the cluster depends on, for example PMIx support or slurmrestd.
    ./configure --prefix="${PREFIX}" --with-pmix=/opt/pmix --with-jwt=/opt/libjwt --enable-slurmrestd
    make -j "$(getconf _NPROCESSORS_ONLN)"
)

log "Uninstalling Slurm ${current_version} and installing ${SLURM_VERSION_NEW}"
# make uninstall and make install do not touch ${PREFIX}/etc, so the cluster configuration is preserved.
make -C "${current_source_dir}" uninstall
(
    cd "${SOURCE_DIR}"
    make install
    make install-contrib
)
command -v deactivate >/dev/null 2>&1 && deactivate
ldconfig

log "Installed Slurm version is now $("${PREFIX}/sbin/slurmdbd" -V)"
log "Start the Slurm daemons as described in the wiki, slurmdbd first."
```

## Step 5. Start the daemons on Head node

If accounting is enabled on the head node, start `slurmdbd` first, in the foreground, as `SlurmUser`. Slurm requires it to be at the same major version as `slurmctld` or higher, and it answers no requests while it converts the database.

```bash
sudo -u slurm /opt/slurm/sbin/slurmdbd -D
```

> [**WARNING**] On the first start after a major upgrade, `slurmdbd` converts the accounting database. This can take tens of minutes on a large job table and must not be interrupted. Running it in the foreground prevents a systemd start timeout from killing it. Do not interrupt it because it appears stuck. Watch `/var/log/slurmdbd.log` and wait.

Wait for `slurmdbd version <new version> started`, stop the foreground process with `Ctrl+C`, then start the daemons, restarting exactly the ParallelCluster daemons that were running in [Step 2](#step-2-stop-the-daemons-on-the-head-node).

```bash
SUPERVISORCTL=$(ls /opt/parallelcluster/pyenv/versions/*/envs/cookbook_virtualenv/bin/supervisorctl)
sudo systemctl start slurmdbd        # only if accounting is enabled on the head node
sudo systemctl start slurmctld
sudo systemctl start slurmrestd      # only if present
sudo $SUPERVISORCTL start clusterstatusmgtd
sudo $SUPERVISORCTL start clustermgtd
```

## Step 6. Start the compute fleet

Execute this step on a machine with `pcluster` installed.

```bash
pcluster update-compute-fleet --cluster-name <cluster_name> --status START_REQUESTED
```

If you scaled the login pools down, restore them by reverting that change, see [Appendix E](#appendix-e-stop-the-login-nodes-optional):

```bash
pcluster update-cluster --cluster-name <cluster_name> --cluster-configuration cluster-config.yaml
```

## Step 7. Verify the cluster on Head Node

The checks below cover the integration points between Slurm and ParallelCluster.

1. **The new version is running, and the controller answers.**

   ```bash
   sinfo -V
   scontrol ping
   sudo grep "slurmctld version" /var/log/slurmctld.log | tail -n 1
   ```
2. **The new `slurmctld` accepted the existing configuration.**

   ```bash
   sudo grep -iE 'defunct|obsolete|ignoring|no longer supported|fatal' /var/log/slurmctld.log | tail -n 20
   ```
3. **The ParallelCluster daemons are running and report no error.**

   ```bash
   sudo $SUPERVISORCTL status
   sudo tail -n 50 /var/log/parallelcluster/clustermgtd
   ```
4. **Compute nodes are scaled up and down.**

   ```bash
   sinfo                                       # every partition up
   sbatch --wrap "srun hostname" -N 1
   squeue                                      # the job is CF, then R, then gone
   sudo tail -n 50 /var/log/parallelcluster/slurm_resume.log
   ```

   Then confirm that the idle node is terminated after `ScaledownIdletime`, in `/var/log/parallelcluster/slurm_suspend.log` and with `pcluster describe-cluster-instances`.
5. **Accounting records the new jobs**, if accounting is enabled. `sacct` returning job history is what shows the database conversion completed, not merely that `slurmdbd` started.

   ```bash
   sacctmgr -n show clusters
   sacct -X --starttime now-7days | head
   ```
6. **The login nodes and your workloads work**. Run `sinfo` from a login node, and one job of each kind your users submit, in particular an MPI job.

## Appendix A. Clusters with an external Slurmdbd instance

Complete this appendix if your cluster configuration contains `Scheduling/SlurmSettings/ExternalSlurmdbd`, after [Step 1](#step-1-stop-the-compute-fleet) and before [Step 2](#step-2-stop-the-daemons-on-the-head-node). Slurm requires `slurmdbd` to be at the same major version as `slurmctld` or higher, so the external instance should be upgraded first.

ParallelCluster publishes an [example template](https://github.com/aws/aws-parallelcluster/tree/develop/cloudformation/external-slurmdbd) for an external Slurmdbd instance. An instance created from it has the same layout as a head node, so the script in [Step 4](#step-4-install-the-new-slurm-version-on-head-node) applies. If your setup differs, build Slurm the way that instance was built originally.

1. **Record what you are about to change:** the version it runs (`sudo /opt/slurm/sbin/slurmdbd -V`) and the clusters registered against it (`sacctmgr show clusters`).
2. **Stop every cluster that shares the instance**, as in [Step 1](#step-1-stop-the-compute-fleet) and [Step 2](#step-2-stop-the-daemons-on-the-head-node).
3. **Stop `slurmdbd`** with `sacctmgr shutdown` or `sudo systemctl stop slurmdbd`.
4. **Back up the accounting database**, as in [Step 3](#step-3-back-up).
5. **Install the new Slurm version** on the instance, as in [Step 4](#step-4-install-the-new-slurm-version-on-head-node).
6. **Start `slurmdbd`**, as in [Step 5](#step-5-start-the-daemons-on-head-node). The warning about the database conversion applies here.
7. **Confirm the result** before you continue with the head node: `systemctl is-active slurmdbd` returns `active`, `/var/log/slurmdbd.log` shows the new version started, and the daemon listens on its `DbdPort`, `6819` by default.

   ```bash
   sudo ss -ltnp 'sport = :6819'
   ```

If the instance is managed by an Auto Scaling group, as it is in the example template, a replacement instance comes back with the Slurm version from its AMI, not the one you installed. Rebuild that AMI if the new version has to survive an instance replacement.

## Appendix B. Plugins and libraries built against Slurm

Complete this appendix if you are upgrading to a new Slurm major version.

### B.1 Plugins and libraries you added

`libslurm` changes with every major version, so SPANK plugins, job submit plugins and MPI libraries built against Slurm must be recompiled. Building them is your responsibility.

A plugin listed as `required` in `plugstack.conf` prevents `slurmd` from accepting jobs if it fails to load, so plan the rebuild before upgrading Slurm.

Where the plugin is installed determines what to do:

- **A plugin in `/opt/slurm`** is on the shared directory, so rebuilding it once on the head node, right after [Step 4](#step-4-install-the-new-slurm-version-on-head-node), covers every node.
- **A plugin on the node root volumes**, such as pyxis at `/usr/local/lib/slurm/spank_pyxis.so`, is not shared, so every compute and login node needs its own copy. Either rebuild it at boot from a `CustomActions/OnNodeConfigured` script, or bake it into a custom AMI with `pcluster build-image`. An image build takes around two hours.

### B.2 Pyxis

ParallelCluster AMIs include the [Pyxis](https://github.com/NVIDIA/pyxis) SPANK plugin, which runs containerized jobs together with Enroot. It is built at AMI build time, and installed as `/usr/local/lib/slurm/spank_pyxis.so` on each node's root volume. If your cluster does not enable Pyxis, skip this section.

To rebuild Pyxis

```bash
$ ls /opt/parallelcluster/sources/pyxis-*.tar.gz
/opt/parallelcluster/sources/pyxis-0.24.0.tar.gz
$ mkdir -p ~/pyxis-rebuild
$ tar -xf /opt/parallelcluster/sources/pyxis-<version>.tar.gz -C ~/pyxis-rebuild --strip-components=1
$ CPPFLAGS="-I/opt/slurm/include" make -C ~/pyxis-rebuild
$ sudo install -m 755 ~/pyxis-rebuild/spank_pyxis.so /usr/local/lib/slurm/spank_pyxis.so
```

Verify it with a containerized job once the compute fleet is back, in [Step 7](#step-7-verify-the-cluster-on-head-node):

```bash
$ srun --container-image docker://ubuntu:22.04 hostname
```

## Appendix C. How Slurm is installed on a ParallelCluster cluster

The directories that the procedure and the script rely on:

|  |  |
| --- | --- |
| Install directory | `/opt/slurm`, shared by the head node, the compute nodes and the login nodes |
| Configuration | `/opt/slurm/etc`, generated by ParallelCluster. `make uninstall` and `make install` do not touch it |
| Source tree | `/etc/chef/local-mode-cache/cache/slurm-slurm-<version>-*`, kept from the AMI build, and what `make uninstall` needs |
| Build toolchain | The cookbook virtual environment under `/opt/parallelcluster/pyenv` |
| Accounting | `slurmdbd` on the head node, or a separate external Slurmdbd instance shared by several clusters |

## Appendix D. Roll back the upgrade

Complete this appendix if the new version does not work and you want the cluster back on the version it ran before.

Rolling back is a restore from backups, not an uninstall. Everything it needs is already on the head node written by you in [Step 3](#step-3-back-up):

| Backup |
| --- |
| `/opt/slurm_backup_<timestamp>.tar.gz` |
| `/opt/slurm_state_backup_<timestamp>.tar.gz` |
| The accounting database backup |

Execute the steps below on the head node, with the compute fleet still stopped.

1. **Make sure the compute fleet and daemons are stopped**, as in [Step 1](#step-1-stop-the-compute-fleet) and [Step 2](#step-2-stop-the-daemons-on-the-head-node). 
2. **Restore** `/opt/slurm`** on the head node**.

   ```bash
   sudo mv /opt/slurm /opt/slurm_rollback_aside
   sudo tar -xzf /opt/slurm_backup_<timestamp>.tar.gz -C /opt
   sudo ldconfig
   /opt/slurm/sbin/slurmdbd -V                  # the version you started from
   ```


3. **Restore the controller state on the head node.**

   ```bash
   sudo mv /var/spool/slurm.state /var/spool/slurm.state_rollback_aside
   sudo tar -xzf /opt/slurm_state_backup_<timestamp>.tar.gz -C /var/spool
   ```
4. **Restore the accounting database** from the backup, only if you upgraded to a new major version and accounting is enabled.
5. **Revert the plugins** you rebuilt for the new version, if any.
6. **Start the daemons** as in [Step 5](#step-5-start-the-daemons-on-head-node), start the compute fleet as in Step 6, then **verify the cluster** as in [Step 7](#step-7-verify-the-cluster-on-head-node).

## Appendix E. Stop the login nodes (optional)

Complete this appendix if you want to block access to the cluster for the whole duration of the procedure. Skip it if your cluster configuration has no `LoginNodes` section.

Login nodes run no Slurm daemon, only Munge, and they mount `/opt/slurm`, so they need no restart and no separate installation. What stopping them achieves is keeping users out: an interactive session or an in-flight Slurm command holds binaries that [Step 4](#step-4-install-the-new-slurm-version-on-head-node) replaces.

Execute this step on a machine with `pcluster` installed.

Set `Count` to `0` for every login pool and apply the configuration:

```yaml
LoginNodes:
  Pools:
    - Name: pool1
      InstanceType: c5.xlarge
      Count: 0                 # was 2
      GracetimePeriod: 3       # was 10, the default
      Networking:
        SubnetIds:
          - subnet-abcdef01234567890
```

```bash
pcluster update-cluster --cluster-name <cluster_name> --cluster-configuration cluster-config.yaml
```

A login node is not terminated immediately. It waits for the pool's `GracetimePeriod`, which is 10 minutes by default. Setting `GracetimePeriod: 3` in the same update shortens the wait.

## Troubleshooting

| Message | What it means |
| --- | --- |
| `Expected one source directory for Slurm <version>` | The source tree of the installed version is not in the Chef cache, so it cannot be uninstalled cleanly. Download that exact tag into `/etc/chef/local-mode-cache/cache`, build it there and run the script again. Do not delete source trees under that directory: they are what makes a clean uninstall possible. |
| `slurmctld is still running` | The script does not replace binaries under a live daemon. Complete [Step 2](#step-2-stop-the-daemons-on-the-head-node). |
| `slurmdbd` exits during its first start | Almost always the database. Read `/var/log/slurmdbd.log`, confirm that the database is reachable and `innodb_buffer_pool_size` is large enough, restore the database backup ([Appendix D](#appendix-d-roll-back-the-upgrade)) and try again. |
| `slurmctld` does not start, and `slurmctld.log` reports `Invalid parameter` or `fatal` | A configuration parameter that the new version no longer accepts. The log names it. Correct it in your cluster configuration. |
| Nodes are `down` or `drained` after the upgrade | They came back before `slurmctld` was healthy. Run `scontrol update NodeName=<node> State=RESUME` once `scontrol ping` answers. |
| `sbatch: error: ... Requested partition configuration not available now` | The partitions are still `inact`. Wait until `sinfo` shows every partition `up`. |
| `sacct` reports `Slurm accounting storage is disabled` | `slurmctld` started before `slurmdbd` was ready. Wait for `slurmdbd version ... started` in `/var/log/slurmdbd.log`, then restart `slurmctld`. |