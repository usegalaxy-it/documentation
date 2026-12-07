# HTCondor Cluster Configuration Documentation

- [HTCondor Cluster Configuration Documentation](#htcondor-cluster-configuration-documentation)
  - [Introduction](#introduction)
  - [Architecture](#architecture)
  - [Requirements](#requirements)
  - [Shared filesystem](#shared-filesystem)
  - [Ansible playbooks and variables](#ansible-playbooks-and-variables)
    - [Playbooks](#playbooks)
    - [Inventory groups](#inventory-groups)
    - [Variables](#variables)
    - [Executor host variables](#executor-host-variables)
  - [What gets configured](#what-gets-configured)
    - [Files written on every node](#files-written-on-every-node)
    - [Central Manager](#central-manager)
    - [Submit node (Galaxy VM)](#submit-node-galaxy-vm)
    - [Executors](#executors)
    - [Authentication and tokens](#authentication-and-tokens)
  - [Galaxy integration](#galaxy-integration)
    - [Job runners](#job-runners)
    - [TPV destinations and HTCondor requirements](#tpv-destinations-and-htcondor-requirements)
    - [Job policies and limits](#job-policies-and-limits)
  - [Operations](#operations)
    - [Deploy or update the pool](#deploy-or-update-the-pool)
    - [Add an executor](#add-an-executor)
    - [Check the pool](#check-the-pool)
  - [Manual installation (reference)](#manual-installation-reference)
  - [Useful HTCondor CLI commands](#useful-htcondor-cli-commands)
  - [References](#references)
  - [Author Information](#author-information)

## Introduction

HTCondor is a high-throughput computing (HTC) system that schedules and runs jobs on a pool of machines. UseGalaxy.it
submits most of its tool jobs to a local HTCondor pool. Galaxy is the only user of the pool: it submits the jobs, and
[Total Perspective Vortex (TPV)](./tpv.md) decides the resources (cores, memory) and the HTCondor requirements of each
job.

The pool is installed and configured with Ansible from the
[`usegalaxy-it/infrastructure-playbook`](https://github.com/usegalaxy-it/infrastructure-playbook) repository. The
production configuration is on the `cnr-deploy` branch, which is the reference for this page.

> The pool used to run on Virtual Galaxy Compute Nodes (VGCN) built from VGGP images and managed with Terraform and
> Jenkins (see [References](#references)). This setup is no longer used: the executors are now plain VMs configured
> by the same playbook as the Central Manager.

## Architecture

The pool has three roles:

| Role                   | Host                    | Daemons (`DAEMON_LIST`)                  | What it does                                                                                     |
| ---------------------- | ----------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Central Manager (CM)   | HTCondor CM VM          | `COLLECTOR, MASTER, NEGOTIATOR, SCHEDD`  | Keeps the pool state (collector) and matches idle jobs to free slots (negotiator).              |
| Submit (Access Point)  | Galaxy VM               | `MASTER, NEGOTIATOR, SCHEDD`             | Holds the Galaxy job queue (schedd). Galaxy submits, monitors and removes jobs here.            |
| Executor (Execute Point) | Worker node VMs       | `MASTER, SCHEDD, STARTD`                 | Runs the jobs (startd). Each node advertises one partitionable slot with all its CPUs and memory. |

The daemons listed are the ones configured today in the inventory (`htcondor_daemons`) and in the templates.

Galaxy jobs read their inputs and write their outputs on a shared filesystem mounted on the Galaxy VM and on all the
executors at the same path, so HTCondor does not transfer files: every machine uses the same `FILESYSTEM_DOMAIN` and
`UID_DOMAIN` (`usegalaxy.it`) and jobs run as the `galaxy` user (UID/GID 1000 on all the hosts).

Two environments use the same playbooks with different inventories:

| Environment | Hosted at                | Inventory          | Notes                                                        |
| ----------- | ------------------------ | ------------------ | ------------------------------------------------------------ |
| Production  | CNR                      | `inventories/prod` | Production pool, deployed from the `cnr-deploy` branch.      |
| Development | CINECA (Gaia Cloud)      | `inventories/dev`  | Development pool, uses `htcondor_dev.yml` and autofs mounts. |

## Requirements

- Ansible (the same control VM and virtual environment used for the rest of the infrastructure, see the
  [infrastructure-playbook README](https://github.com/usegalaxy-it/infrastructure-playbook#readme)).
- The roles in `requirements.yaml`, installed with `ansible-galaxy install -r requirements.yaml`. The HTCondor
  installation is done by
  [`usegalaxy-eu.ansible-htcondor-grycap`](https://github.com/usegalaxy-eu/ansible-htcondor-grycap), pinned to a commit
  in `requirements.yaml`.
- The vault password, to read `secret_group_vars/htcondor.yml` (pool password) and the inventories.
- VMs running an Enterprise Linux 9 distribution (AlmaLinux 9 on the executors: the playbook installs packages from
  EPEL and CRB).
- HTCondor **24.x** (`htcondor_version: 24.x`). The HTCondor Python bindings installed in the Galaxy virtual
  environment must match the version of the schedd on the Galaxy VM (see [Job runners](#job-runners)).
- Network: TCP port 9618 open between all the nodes of the pool (the playbook opens it with firewalld on the CM and
  the executors). All the nodes must be in the private network `htcondor_ip_range`.

## Shared filesystem

The Galaxy VM and the executors must mount the same shared paths:

| Path          | Content                                                                    |
| ------------- | -------------------------------------------------------------------------- |
| `/data/share` | Galaxy datasets, job working directories, Singularity cache, staging areas |
| `/opt/galaxy` | Galaxy code, virtual environment and tool dependencies (synced to NFS)     |

In addition, the executors mount CVMFS (`galaxyproject.cvmfs` role, client mode) for reference data, the Galaxy
configuration repository and Singularity images.

How the shares are mounted depends on the environment:

- **Development (CINECA):** `htcondor_dev.yml` mounts them with autofs (`usegalaxy-eu.autofs` role, mount points
  defined in `group_vars/mountpoints.yml`).
- **Production (CNR):** the shares are already mounted on the VMs and the playbooks do not manage them
  (`htcondor.yml` has no autofs role and `mount.yml` is not used).

Example autofs configuration (`/etc/auto.master.d/data.autofs`, `/etc/auto.data`, `/etc/auto.usrlocal`):

```
/data           /etc/auto.data          nfsvers=3
/-              /etc/auto.usrlocal      nfsvers=3
```
```
share  -rw,hard,intr,nosuid,quota  <nfs_server_ip>:/data/share
```
```
/opt/galaxy        -rw,hard,nosuid         <nfs_server_ip>:/opt/galaxy
```

The NFS server exports both paths with `rw,sync,no_root_squash`.

## Ansible playbooks and variables

### Playbooks

| Playbook                | Targets                     | What it does                                                                                       |
| ----------------------- | --------------------------- | -------------------------------------------------------------------------------------------------- |
| `htcondor.yml`          | `htcondor_exec` (production), `htcondor_cm` when edited | OS setup, firewall, HTCondor installation and configuration of the executors or of the CM, CVMFS client. |
| `htcondor_dev.yml`      | `htcondor_exec` (development) | Same as `htcondor.yml` for the development pool, plus autofs mounts.                              |
| `usegalaxy_it_prod.yml` | `usegalaxy_it` (Galaxy VM)  | Deploys Galaxy. It also installs HTCondor on the Galaxy VM and configures it as submit node.      |
| `usegalaxy_it_dev.yml`  | Galaxy dev VM               | Same as above, for development.                                                                   |
| `htcondor_submit.yml`   | `usegalaxy_it_dev`          | Old standalone submit configuration for the development pool. Not used in production.            |

`htcondor.yml` and `htcondor_dev.yml` run on `hosts: htcondor_exec`. They contain the tasks for both roles: the CM
configuration is written only on the hosts of the `htcondor_cm` group, the executor configuration only on the hosts of
the `htcondor_exec` group. To configure the Central Manager, change `hosts: htcondor_exec` to `hosts: htcondor_cm` in
the playbook before running it (see [Deploy or update the pool](#deploy-or-update-the-pool)).

### Inventory groups

| Group           | Hosts                    | Group variables                                 |
| --------------- | ------------------------ | ----------------------------------------------- |
| `htcondor_cm`   | Central Manager          | `inventories/<env>/group_vars/htcondor_cm.yml`  |
| `htcondor_exec` | Executors                | `inventories/<env>/group_vars/htcondor_exec.yml` |
| `usegalaxy_it`  | Galaxy VM (submit node)  | `inventories/<env>/group_vars/usegalaxy_it.yml` |
| all             | every host               | `inventories/<env>/group_vars/all/vars.yml`     |

The inventories are encrypted with Ansible Vault.

### Variables

| Variable                             | Where                         | Description                                                                                                   |
| ------------------------------------ | ----------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `htcondor_version`                   | `htcondor_*.yml`, `usegalaxy_it.yml` | HTCondor repository version used by the grycap role (`24.x`).                                         |
| `htcondor_daemons`                   | `htcondor_*.yml`, `usegalaxy_it.yml` | Daemons started on the node, rendered into `DAEMON_LIST` (CM and submit templates).                   |
| `htcondor_domain`                    | `htcondor_*.yml`, `usegalaxy_it.yml` | `FILESYSTEM_DOMAIN` and `UID_DOMAIN` (`usegalaxy.it`).                                                 |
| `htcondor_role_manager` / `htcondor_role_submit` | `htcondor_*.yml`, `usegalaxy_it.yml` | Which configuration the grycap role writes in `/etc/condor/config.d/` (see [below](#files-written-on-every-node)). |
| `htcondor_server`                    | `htcondor_*.yml`, `usegalaxy_it.yml` | First host of `htcondor_cm`, used by the grycap role for `CONDOR_HOST` and the token identity.          |
| `htcondor_ip_range`                  | `all/vars.yml`                | Private network of the pool (CIDR). Used by the token auto-approval cron job.                                 |
| `htcondor_network_interface`         | `all/vars.yml`                | `NETWORK_INTERFACE` of the CM.                                                                                |
| `htcondor_submit_network_interface`  | `all/vars.yml`                | `NETWORK_INTERFACE` of the Galaxy VM (it has more than one interface).                                        |
| `htcondor_firewall_condor` / `htcondor_firewall_nfs` | `htcondor_*.yml`      | Firewall handling of the grycap role. Set to `false`: `htcondor.yml` opens port 9618 itself.                   |
| `htcondor_prod.password` / `htcondor_dev.password` | `secret_group_vars/htcondor.yml` | Pool password, copied into `htcondor_password` by the playbooks. Vault-encrypted.                     |

### Executor host variables

Each executor needs these host variables in the inventory. They are rendered as ClassAd attributes of the node and are
used by the Galaxy job requirements (see [Galaxy integration](#galaxy-integration)):

| Host variable | Attribute         | Values                                                     | Description                                                                                                 |
| ------------- | ----------------- | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `group`       | `GalaxyGroup`     | `compute`, `upload`, or the name of a training role        | Kind of jobs the node runs. Tool jobs require `compute` (or a training group of the user).                 |
| `training`    | `GalaxyTraining`  | `true` / `false`                                           | Marks nodes reserved to a training event. Upload jobs never run on them.                                    |
| `bigmem`      | `GalaxyBigMem`    | `true` / `false` (default `false`)                         | Big-memory node: reserved for the jobs that require it, used by other jobs only when the other nodes are full. |

Example (inventory host entry):

```YAML
htcondor_exec:
  hosts:
    <exec_node_name>:
      ansible_host: <exec_node_private_ip>
      group: compute
      training: false
      bigmem: false
```

## What gets configured

### Files written on every node

The `usegalaxy-eu.ansible-htcondor-grycap` role:

1. installs HTCondor from the official repository (`htcondor_version`);
2. writes `/etc/condor/config.d/01-central-manager.config` when `htcondor_role_manager` is true, and
   `/etc/condor/config.d/01-submit.config` when `htcondor_role_submit` is true. Each file sets `CONDOR_HOST` and
   includes the matching `get_htcondor` role (`use role:get_htcondor_central_manager`, `use role:get_htcondor_submit`);
3. writes `/etc/condor/config.d/02-domain.config` (`FILESYSTEM_DOMAIN`, `UID_DOMAIN`, `TRUST_UID_DOMAIN`,
   `SOFT_UID_DOMAIN`) when `htcondor_role_submit` or `htcondor_role_execute` is true;
4. stores the pool password (`/etc/condor/passwords.d/POOL`) and creates a token for `condor@<htcondor_server>` in
   `/etc/condor/tokens.d/`;
5. starts and enables the `condor` service.

With the current group variables this gives:

| Node            | Role flags                     | Files in `/etc/condor/config.d/`              |
| --------------- | ------------------------------ | --------------------------------------------- |
| Central Manager | `htcondor_role_manager: true`  | `01-central-manager.config`                   |
| Galaxy VM       | `htcondor_role_submit: true`   | `01-submit.config`, `02-domain.config`        |
| Executors       | `htcondor_role_manager: true`  | `01-central-manager.config`                   |

On the executors the execute role, the domains and the daemons come from `condor_config.local` (see
[Executors](#executors)).

The playbooks then write `/etc/condor/condor_config.local` from a template of the infrastructure-playbook:

| Node            | Template                                               | Written by              |
| --------------- | ------------------------------------------------------ | ----------------------- |
| Central Manager | `templates/htcondor/condor_config.local.j2`            | `htcondor.yml`          |
| Galaxy VM       | `templates/htcondor/condor_config_galaxy_submit.local.j2` | `usegalaxy_it_prod.yml` |
| Executors       | `templates/htcondor/condor_config_exec.local.j2`       | `htcondor.yml`          |

Values in `condor_config.local` and in `config.d/` can override each other. To see the value in use and the file that
sets it, run `condor_config_val -verbose <PARAMETER>` on the node.

### Central Manager

`condor_config.local` on the CM sets:

- networking: `CONDOR_HOST` (private IP of the CM), `NETWORK_INTERFACE` (`htcondor_network_interface`),
  `USE_SHARED_PORT = FALSE`;
- host-based security (`ALLOW_*`) and, because `htcondor_role_manager` is true, `ALLOW_DAEMON` and
  `ALLOW_ADVERTISE_STARTD` limited to `condor@usegalaxy.it`;
- `DAEMON_LIST` from `htcondor_daemons`;
- the shared filesystem and UID domains;
- periodic hold and remove expressions (see [Job policies and limits](#job-policies-and-limits)).

The play also installs a cron job on the CM that runs `condor_token_request_auto_approve` every hour (see
[Authentication and tokens](#authentication-and-tokens)).

### Submit node (Galaxy VM)

HTCondor is installed on the Galaxy VM by `usegalaxy_it_prod.yml` (role `usegalaxy-eu.ansible-htcondor-grycap`, with
`htcondor_role_submit: true`). The play first writes `condor_config.local` from
`condor_config_galaxy_submit.local.j2`, which is the same as the CM template except for:

- `NETWORK_INTERFACE = {{ htcondor_submit_network_interface }}` and `USE_SHARED_PORT = TRUE`;
- the wallclock limit of the periodic hold (20 days instead of 30).

A change to the template reloads HTCondor on the Galaxy VM (`Reload HTCondor` handler).

### Executors

`condor_config_exec.local.j2` sets:

- `CONDOR_HOST` and `COLLECTOR_HOST` to the private IP of the CM;
- host-based security (`ALLOW_*`) and `DAEMON_LIST = MASTER, SCHEDD, STARTD` (fixed in the template);
- the shared filesystem and UID domains (`usegalaxy.it`);
- memory enforcement with cgroups: `BASE_CGROUP = htcondor`, `CGROUP_MEMORY_LIMIT_POLICY = hard`. A job that uses more
  memory than it requested is killed and put on hold; Galaxy then resubmits it with more memory (see
  [Job policies and limits](#job-policies-and-limits));
- `RESERVED_MEMORY = 2048`: 2 GB of each node are kept for the operating system and are not given to jobs;
- one partitionable slot with all the resources of the node:

  ```
  CLAIM_PARTITIONABLE_LEFTOVERS = True
  NUM_SLOTS = 1
  NUM_SLOTS_TYPE_1 = 1
  SLOT_TYPE_1 = 100%
  SLOT_TYPE_1_PARTITIONABLE = True
  ALLOW_PSLOT_PREEMPTION = False
  STARTD.PROPORTIONAL_SWAP_ASSIGNMENT = True
  ```

- the Galaxy attributes of the node, from the [host variables](#executor-host-variables):

  ```
  GalaxyTraining = {{ training }}
  GalaxyGroup = "{{ group }}"
  GalaxyBigMem = {{ bigmem | default(false) | bool | string }}
  STARTD_ATTRS = GalaxyTraining, GalaxyGroup, GalaxyBigMem
  Rank = StringListMember(MY.GalaxyGroup, TARGET.Group)
  ```

  `Rank` makes a training node prefer the jobs of users who have the matching training role (see below).

A change to the template reloads HTCondor on the executor.

### Authentication and tokens

HTCondor 24 authenticates daemons with IDTOKENS signed by the pool key. The pool password (`htcondor_password`) is the
same on all the nodes and is stored as `/etc/condor/passwords.d/POOL` by the grycap role.

The CM runs this cron job (installed by `htcondor.yml`):

```bash
0 * * * * /usr/bin/condor_token_request_auto_approve -netblock <htcondor_ip_range> -lifetime 3600
```

Token requests coming from `htcondor_ip_range` are approved automatically, so a new executor can join the pool without
manual approval. To approve requests by hand instead, run `condor_token_request_list` and
`condor_token_request_approve -reqid <id>` on the CM.

## Galaxy integration

### Job runners

The Galaxy job configuration (`templates/galaxy/config/job_conf.yml`) loads two HTCondor runners:

| Runner id  | Plugin                                       | Notes                                                                                                                   |
| ---------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `htcondor` | `galaxy.jobs.runners.htcondor:HTCondorJobRunner` | Uses the HTCondor Python bindings. Reports memory holds and jobs killed by SIGKILL as `memory_limit_reached`, needed for the OOM resubmission. **Used in production.** |
| `condor`   | `galaxy.jobs.runners.condor:CondorJobRunner` | Legacy runner based on the `condor_*` command line tools. Kept for the old static destination `condor`.                   |

The runner of the TPV destinations is chosen per environment with `tpv_condor_default_runner` (tool jobs) and
`tpv_condor_upload_runner` (upload jobs) in `inventories/<env>/group_vars/usegalaxy_it.yml`. Both are `htcondor`.

The `htcondor` runner needs the HTCondor Python bindings in the Galaxy virtual environment. They are listed in
`pip_install_dependencies` (installed in the Galaxy virtual environment) in `usegalaxy_it.yml` and pinned to the series of the schedd (`htcondor~=24.12.0` for an
HTCondor 24.12 schedd). When HTCondor is upgraded on the Galaxy VM, update this pin too.

### TPV destinations and HTCondor requirements

TPV sends the jobs to two HTCondor destinations (`files/galaxy/tpv/destinations.yml.j2`):

| Destination     | Jobs                                   | Limits                     | HTCondor parameters                                                                                       |
| --------------- | -------------------------------------- | -------------------------- | --------------------------------------------------------------------------------------------------------- |
| `condor_tpv`    | All the tool jobs (Conda or Singularity) | up to 64 cores, 1000 GB    | `rank: ifThenElse(GalaxyBigMem =?= True, 0, 1)`: prefer the nodes that are not big-memory.               |
| `condor_upload` | Upload jobs (tag `upload`)             | up to 20 cores, 10 GB      | `requirements: GalaxyTraining == false`, `rank: GalaxyGroup == "upload"`: prefer the upload nodes.       |

TPV sets these parameters on every job (`files/galaxy/tpv/tool_defaults.yml`):

| Parameter               | Value                                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------------- |
| `request_cpus`          | cores chosen by TPV                                                                      |
| `request_memory`        | memory chosen by TPV, in GiB (`{mem}G`)                                                  |
| `requirements`          | `(GalaxyGroup == "compute")`, plus `|| (GalaxyGroup == "<role>")` for every training role of the user |
| `+Group`                | the training roles of the user (matched by the node `Rank`)                              |
| `accounting_group_user` | the Galaxy user id, so the HTCondor fair-share is computed per Galaxy user               |
| `tmp_dir`               | a temporary directory in the node local scratch (`$_CONDOR_SCRATCH_DIR`)                 |

Some tools add their own requirements. For example, metaSPAdes jobs of users with the Galaxy role
`metaspades-large-mem` require `(GalaxyGroup == "compute") && (GalaxyBigMem =?= True)` and run only on the big-memory
node (`files/galaxy/tpv/tools.yml`).

To route the jobs of a training event to dedicated nodes:

1. create a Galaxy role whose name contains `training` (e.g. `training-<event>`) and add the participants;
2. set `group: training-<event>` and `training: true` on the dedicated executors and run `htcondor.yml`.

The jobs of the participants can run on those nodes or on the `compute` nodes, and the training nodes prefer them.

### Job policies and limits

The periodic policies are evaluated by the schedd that holds the job. Galaxy submits to the schedd of the Galaxy VM, so
the values of `condor_config_galaxy_submit.local.j2` are the ones that apply to Galaxy jobs:

| Expression               | Value                                                                      |
| ------------------------ | -------------------------------------------------------------------------- |
| `SYSTEM_PERIODIC_HOLD`   | idle or running jobs started more than 20 days ago are put on hold (`Maximum wallclock time exceeded`) |
| `SYSTEM_PERIODIC_REMOVE` | jobs on hold for more than 7 days are removed                              |

Galaxy enforces its own limits too (`job_conf.yml`): 148 hours of walltime, 300 GB of output, 30 concurrent jobs for a
registered user and 10 concurrent upload jobs.

When a job exceeds its memory request, the executor kills it and HTCondor puts it on hold. The `htcondor` runner reports
it as `memory_limit_reached` and TPV resubmits it (`files/galaxy/tpv/resubmission.yml`) up to 3 times, doubling the
memory each time, up to 500 GiB. The cap must stay below the memory advertised by the largest slot, otherwise the
resubmitted job never matches and stays idle.

## Operations

### Deploy or update the pool

The order is: Central Manager first, then the executors, then the Galaxy VM.

1. **Central Manager.** Set `hosts: htcondor_cm` in `htcondor.yml`, then run it:

   ```bash
   # Dry run first, check the diff
   ansible-playbook -i inventories/prod --vault-password-file <vault_pass_file> htcondor.yml --check --diff
   ansible-playbook -i inventories/prod --vault-password-file <vault_pass_file> htcondor.yml
   ```

2. **Executors.** Set `hosts: htcondor_exec` back in `htcondor.yml` and run the same commands.
3. **Galaxy VM (submit node).** Normally run by Jenkins:

   ```bash
   ansible-playbook -i inventories/prod --vault-password-file <vault_pass_file> usegalaxy_it_prod.yml
   ```

For the development pool, use `-i inventories/dev` and `htcondor_dev.yml`.

A template change reloads HTCondor (`systemctl reload condor`): running jobs are not killed. Some settings, such as
the network ones, are read only at startup and need a restart (`systemctl restart condor`); on an executor a restart
kills the running jobs, so drain the node first (`condor_drain -graceful <node>`).

### Add an executor

1. Create the VM in the private network of the pool, with the shared filesystem mounted (see
   [Shared filesystem](#shared-filesystem)).
2. Add it to the `htcondor_exec` group of the inventory with its host variables (`group`, `training`, `bigmem`).
3. Run the play on the new node only:

   ```bash
   ansible-playbook -i inventories/prod --vault-password-file <vault_pass_file> htcondor.yml --limit <exec_node_name>
   ```

4. Check that the node is in the pool and advertises the expected attributes:

   ```bash
   condor_status -af Name GalaxyGroup GalaxyTraining GalaxyBigMem Cpus Memory
   ```

To remove an executor, drain it (`condor_drain -graceful <node>`), wait for its jobs to finish, stop HTCondor and
remove it from the inventory.

### Check the pool

```bash
condor_status -negotiator        # negotiators of the pool
condor_status -schedd            # schedds and their queues
condor_status -compact           # executors, CPUs and memory in use
condor_q -hold -af ClusterId HoldReasonCode HoldReason   # jobs on hold and why
condor_userprio -all             # fair-share usage per accounting group/user
```

## Manual installation (reference)

The Ansible roles are the supported way to set up the pool. To try HTCondor by hand on a test machine, use the
official installation script, starting with the Central Manager, then the submit node and the executors:

```bash
# Central Manager
curl -fsSL https://get.htcondor.org | sudo GET_HTCONDOR_PASSWORD="<htcondor_password>" /bin/bash -s -- --no-dry-run --central-manager <central_manager_name_or_IP>
# Submit node
curl -fsSL https://get.htcondor.org | sudo GET_HTCONDOR_PASSWORD="<htcondor_password>" /bin/bash -s -- --no-dry-run --submit <central_manager_name_or_IP>
# Executor
curl -fsSL https://get.htcondor.org | sudo GET_HTCONDOR_PASSWORD="<htcondor_password>" /bin/bash -s -- --no-dry-run --execute <central_manager_name_or_IP>
```

Then add the local settings described in [What gets configured](#what-gets-configured) to
`/etc/condor/condor_config.local` and restart HTCondor (`systemctl restart condor`). Use the same password on all the
nodes.

## Useful HTCondor CLI commands

| Command                                              | Description                                                                                         |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `condor_version`                                     | Version of the installed HTCondor.                                                                  |
| `condor_status`                                      | Slots of the pool and their state.                                                                  |
| `condor_status -af Name SlotType Cpus Memory Disk`   | Name, slot type, CPUs, memory and disk of each slot.                                                |
| `condor_status -negotiator` / `-schedd` / `-collector` | Daemons of the given type known to the collector.                                                 |
| `condor_q`                                           | Jobs in the queue of the local schedd (run it on the Galaxy VM for Galaxy jobs).                    |
| `condor_q -better-analyze <job_id>`                  | Why a job does or does not match the slots of the pool.                                             |
| `condor_q -run`                                      | Running jobs and the node they run on.                                                              |
| `condor_q -hold`                                     | Jobs on hold and their hold reason.                                                                 |
| `condor_history`                                     | Completed and removed jobs.                                                                         |
| `condor_tail <job_id>`                               | Output of a running job.                                                                            |
| `condor_ssh_to_job <job_id>`                         | Shell in the execution environment of a running job.                                                |
| `condor_rm <job_id>`                                 | Remove a job from the queue.                                                                        |
| `condor_release <job_id>`                            | Release a job on hold.                                                                              |
| `condor_drain <node>`                                | Stop a node from accepting new jobs (for maintenance).                                              |
| `condor_userprio -all`                               | Fair-share usage and priority of the users/accounting groups.                                       |
| `condor_config_val -verbose <PARAMETER>`             | Value of a configuration parameter and the file that sets it.                                       |
| `condor_token_list`                                  | Tokens installed on the node.                                                                       |
| `condor_token_request_list` / `condor_token_request_approve` | Pending token requests on the CM and their manual approval.                                  |
| `condor_token_request_auto_approve`                  | Automatically approve token requests from a network for a period of time.                           |

## References

- [HTCondor documentation](https://htcondor.readthedocs.io/en/latest/)
- [HTCondor 24 configuration templates (`get_htcondor` roles)](https://htcondor.readthedocs.io/en/lts/admin-manual/configuration-templates.html)
- [usegalaxy-it/infrastructure-playbook](https://github.com/usegalaxy-it/infrastructure-playbook) (branch `cnr-deploy`)
- [usegalaxy-eu/ansible-htcondor-grycap](https://github.com/usegalaxy-eu/ansible-htcondor-grycap)
- [Galaxy cluster configuration (HTCondor)](https://docs.galaxyproject.org/en/master/admin/cluster.html)
- [Total Perspective Vortex](./tpv.md)

Legacy (no longer used in production):

- [HTCondor Cluster Deployment](https://github.com/usegalaxy-it/htcondor-deployment) with Terraform and Ansible
- [VGCN Infrastructure Management](https://github.com/usegalaxy-it/vgcn-infrastructure), Jenkins setup for the
  Virtual Galaxy Compute Nodes
- [Pre-built VGGP images](https://usegalaxy.eu/static/vgcn/)

## Author Information

[Polina Khmelevskaia](https://github.com/po-khmel) (first version, 2023)  
Updated for HTCondor 24 and the `cnr-deploy` configuration by the UseGalaxy.it team (2026).
