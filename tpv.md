# Total Perspective Vortex

- [Total Perspective Vortex](#total-perspective-vortex)
  - [Introduction](#introduction)
  - [Where the configuration lives](#where-the-configuration-lives)
    - [Deployment and linting](#deployment-and-linting)
  - [Galaxy job configuration](#galaxy-job-configuration)
  - [Configuration files](#configuration-files)
  - [Entities, rules and scheduling tags](#entities-rules-and-scheduling-tags)
  - [Defaults for every tool](#defaults-for-every-tool)
    - [Default rules](#default-rules)
  - [Anonymous users: browse only, no jobs](#anonymous-users-browse-only-no-jobs)
  - [Destinations](#destinations)
  - [Conda or Singularity](#conda-or-singularity)
    - [When a job runs in Singularity](#when-a-job-runs-in-singularity)
    - [singularity_tools.yml](#singularity_toolsyml)
    - [conda_legacy_tools.yml](#conda_legacy_toolsyml)
    - [Where the containers come from](#where-the-containers-come-from)
    - [CVMFS client cache on the compute nodes](#cvmfs-client-cache-on-the-compute-nodes)
    - [Move a tool to Singularity](#move-a-tool-to-singularity)
  - [Remote Pulsar nodes](#remote-pulsar-nodes)
  - [Users and roles](#users-and-roles)
  - [OOM resubmission](#oom-resubmission)
  - [How to change the configuration](#how-to-change-the-configuration)
  - [References](#references)
  - [Author Information](#author-information)

## Introduction

UseGalaxy.it runs the tool jobs on the local [HTCondor pool](./htcondor.md) and, for users who ask for it, on remote
Pulsar nodes. [Total Perspective Vortex (TPV)](https://total-perspective-vortex.readthedocs.io/en/latest/index.html)
decides, for each job, where it runs and with which resources (cores, memory, GPUs, environment, HTCondor parameters,
container or Conda). TPV reads a set of YAML files that describe tools, users, roles and destinations, and evaluates
their rules when the job is submitted.

## Where the configuration lives

The TPV files are in [`files/galaxy/tpv`](https://github.com/usegalaxy-it/infrastructure-playbook/tree/cnr-deploy/files/galaxy/tpv)
of the [`usegalaxy-it/infrastructure-playbook`](https://github.com/usegalaxy-it/infrastructure-playbook) repository.
The production configuration is on the `cnr-deploy` branch, which is the reference for this page.

### Deployment and linting

The Galaxy playbook (`usegalaxy_it_prod.yml`) deploys the files listed in `galaxy_config_files` and
`galaxy_config_templates` of `inventories/prod/group_vars/usegalaxy_it.yml`:

1. the files are copied to `tpv_mutable_dir` (`<galaxy_mutable_data_dir>/total_perspective_vortex`).
   `destinations.yml.j2` is a Jinja2 template, rendered into `destinations.yml`;
2. the [`usegalaxy_eu.tpv_auto_lint`](https://github.com/usegalaxy-eu/ansible-tpv-lint) role (version 0.4.8, from
   `requirements.yaml`) lints all the files together and, only if the lint passes, copies them to `tpv_config_dir`
   (`<galaxy_config_dir>/total_perspective_vortex`), the directory Galaxy reads. If the lint fails, the playbook stops
   and Galaxy keeps the previous configuration.

Galaxy reloads the TPV files when they change: no restart is needed.

When you add a TPV file, add it in three places: `galaxy_config_files` (or `galaxy_config_templates`),
`tpv_config_files` in the job configuration (see below), and the repository.

## Galaxy job configuration

The job configuration is defined in `templates/galaxy/config/job_conf.yml` (a file of variables, `galaxy_jobconf`) and
rendered by `templates/galaxy/config/job_conf.yml.j2`. Every job goes to the `tpv_dispatcher` destination, which calls
TPV:

```YAML
galaxy_jobconf:
  ...
  default_destination: tpv_dispatcher
  destinations:
    - id: tpv_dispatcher
      runner: dynamic
      type: python
      function: map_tool_to_destination
      rules_module: tpv.rules
      tpv_config_files:
        # Shared database first, then our defaults: later files win
        - "https://raw.githubusercontent.com/galaxyproject/tpv-shared-database/main/tools.yml"
        - "{{ tpv_config_dir }}/tool_defaults.yml"
        - "{{ tpv_config_dir }}/destinations.yml"
        - "{{ tpv_config_dir }}/tools.yml"
        - "{{ tpv_config_dir }}/singularity_tools.yml"
        - "{{ tpv_config_dir }}/conda_legacy_tools.yml"
        - "{{ tpv_config_dir }}/users.yml"
        - "{{ tpv_config_dir }}/roles.yml"
        - "{{ tpv_config_dir }}/resubmission.yml"   # keep last
```

**The order matters.** TPV merges the files in this order, and an entry in a later file overrides the same entry in an
earlier one. For this reason:

- the shared database comes first, so our `tool_defaults.yml` (`mem: cores * 2`) and `tools.yml` override its values;
- `conda_legacy_tools.yml` comes after `tools.yml` and `singularity_tools.yml`, so the tools listed there stay on Conda;
- `resubmission.yml` is last, so it scales the memory after every other rule has set it.

The runners used by the destinations are loaded in the same file (`plugins`): `htcondor` (and the legacy `condor`),
`local`, `pulsar_embedded` and one Pulsar runner per remote node.

## Configuration files

| File                                                     | Content                                                                                                                  |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| [TPV shared database](https://github.com/galaxyproject/tpv-shared-database/blob/main/tools.yml) | Community resource requirements (cores, memory, sometimes container tags) for the most used tools. Read from GitHub at runtime. |
| `tool_defaults.yml`                                      | The `default` tool, inherited by every tool: resources, environment, HTCondor parameters and the default rules.          |
| `destinations.yml.j2`                                    | The destinations (HTCondor and Pulsar), their limits and scheduling tags.                                                |
| `tools.yml`                                              | Per-tool resources and rules (cores, memory by input size, environment, special requirements).                           |
| `singularity_tools.yml`                                  | Temporary list of the tools that must run in a Singularity container while Conda is the default. Only the `singularity` tag (see [singularity_tools.yml](#singularity_toolsyml)). |
| `conda_legacy_tools.yml`                                 | Tools that must keep running with Conda, also after the switch to Singularity as default.                                |
| `users.yml`                                              | Per-user settings.                                                                                                       |
| `roles.yml`                                              | Per-role settings (e.g. the object store of a role).                                                                     |
| `resubmission.yml`                                       | Automatic resubmission with more memory after an out-of-memory (OOM) failure.                                            |

## Entities, rules and scheduling tags

TPV works with entities: tools, users, roles and destinations. All of them have the same properties (`cores`, `mem`,
`gpus`, `env`, `params`, `scheduling`, `rules`, `context`). For each job, TPV combines the matching tool, user and roles
entities, evaluates their rules in order, and picks the first destination that accepts the resulting entity.

Tool ids are regular expressions (e.g. `toolshed.g2.bx.psu.edu/repos/iuc/kraken2/kraken2/.*` matches all the versions).
An entity can `inherits` from another one; `abstract: true` entities are only used as parents. In UseGalaxy.it every
tool inherits from `default` (`global.default_inherits` in `tool_defaults.yml`).

A rule has an `if` (a Python expression) and, when it is true, changes the entity (`cores`, `mem`, `params`, ...), runs
Python code (`execute`) or stops the job with an error message (`fail`). In the expressions you can use `user`, `tool`,
`job`, `input_size` (GB), `entity` and the `context` variables.

Scheduling tags decide which destinations can run a job. Tags must use dashes (`-`), not underscores.

| Tag type  | Description                                                                                                                                                |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `require` | The destination must have the tag (as `require`, `prefer` or `accept`). E.g. a job with `require: [upload]` can only go to `condor_upload`.              |
| `prefer`  | Destinations with the tag are ranked before the ones that only accept it.                                                                                  |
| `accept`  | The entity can match an entity with the tag, but does not need it.                                                                                         |
| `reject`  | Destinations with the tag are excluded. Every tool rejects `offline`, so a destination tagged `offline` receives no jobs.                                 |

A job with no tags can go to any destination that does not require a tag.

## Defaults for every tool

The `default` tool in `tool_defaults.yml` sets:

| Setting                     | Value                                                                                                          |
| --------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `cores`, `mem`, `gpus`      | 1 core, `cores * 2` GB, no GPU                                                                                 |
| `context`                   | `conda_legacy: false`, `singularity_default: false` (see [Conda or Singularity](#conda-or-singularity))         |
| `env`                       | `GALAXY_MEMORY_MB`, `LC_ALL`, `_JAVA_OPTIONS` (heap sized on the job memory), `HDF5_USE_FILE_LOCKING=FALSE`, and the `SINGULARITYENV_*` copies for containers |
| `params.tmp_dir`            | a temporary directory in the local scratch of the HTCondor node (`$_CONDOR_SCRATCH_DIR`), not on NFS          |
| `params.request_cpus` / `request_memory` / `submit_request_gpus` | the resources chosen by TPV, passed to HTCondor                          |
| `params.description`        | the short tool id, shown as the HTCondor job description                                                       |
| `params.metadata_strategy`  | `extended`                                                                                                     |
| `scheduling.reject`         | `offline`                                                                                                      |

### Default rules

The rules of `default` run for every job, in this order:

| Rule id                            | What it does                                                                                                                       |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `requires_login`                   | Fails the job of a user who is not logged in (see [Anonymous users](#anonymous-users-browse-only-no-jobs)).                       |
| `jobs_cluster_group_compute`       | HTCondor `requirements = (GalaxyGroup == "compute")`: the job runs on the compute nodes.                                           |
| `jobs_user_accounting_and_training`| Adds the nodes of the user's training roles to the requirements, sets `+Group` and `accounting_group_user` (fair-share per user).  |
| `remote_resources`                 | If the user chose a remote Pulsar node in the preferences, requires its tag (see [Remote Pulsar nodes](#remote-pulsar-nodes)).    |
| `container`                        | Enables Singularity for the job when needed (see [Conda or Singularity](#conda-or-singularity)).                                  |

Rules with the same `id` in a later file replace the default ones; rules with a new `id` are added.

## Anonymous users: browse only, no jobs

UseGalaxy.it lets visitors who are not logged in browse the site (home page, tool panel and tool forms, published
histories, workflows and pages), but not run anything, uploads included. This is the same setup as
[usegalaxy.be](https://usegalaxy.be).

Galaxy has no single option for this: `require_login: true` hides everything behind the login page, while
`require_login: false` also lets anonymous users upload data and run tools. So we combine two settings:

1. **Galaxy** (`inventories/prod/group_vars/all/gxconfig.yml`):

   ```YAML
   require_login: false
   ```

2. **TPV** (`files/galaxy/tpv/tool_defaults.yml`), first rule of the `default` tool:

   ```YAML
   rules:  # executed in order
     - id: requires_login
       if: not user
       fail: |
         You must be logged in to use this Galaxy instance. Please log in or register.
   ```

Every job goes through TPV, and every tool inherits `default`, so the rule catches all the jobs of anonymous users,
upload jobs (`__DATA_FETCH__`) included. The job fails immediately with the message above, which the user sees in the
history, instead of staying queued forever.

Other limits for anonymous users, kept as a second line of defence:

- `anonymous_user_concurrent_jobs: 0` in `templates/galaxy/config/job_conf.yml`;
- storage quota 0 for unregistered users;
- `galaxy_tus_require_login: true` (`inventories/prod/group_vars/usegalaxy_it.yml`): the nginx pre-create hook of tusd
  (`templates/nginx/galaxy-main.j2`) refuses tus uploads from anonymous users, so their files never reach the disk.

Things to keep in mind:

- do not remove or rename the `requires_login` rule, and keep it first, so that no other rule runs for anonymous jobs;
- a tool that does not inherit `default` (an explicit `inherits` to an entity that does not inherit `default`) would
  skip the rule: every abstract parent in `tools.yml` must keep inheriting `default`;
- after a change to `tool_defaults.yml` or to `require_login`, check from a private browser window that an upload is
  refused with the message above, and that logging in (LS Login / Keycloak) still works.

## Destinations

`destinations.yml.j2` is a template: the runner of the HTCondor destinations comes from `tpv_condor_default_runner`
and `tpv_condor_upload_runner` (`htcondor` in production).

| Destination                          | Runner                     | Limits                   | Scheduling                                 | Notes                                                                                     |
| ------------------------------------ | -------------------------- | ------------------------ | ------------------------------------------ | ----------------------------------------------------------------------------------------- |
| `condor_tpv`                         | `htcondor`                 | 64 cores, 1000 GB, no GPU | accepts `conda`, `singularity`, `condor-tpv` | All the tool jobs on the local pool. Prefers the nodes that are not big-memory (`rank`). |
| `condor_upload`                      | `htcondor`                 | 20 cores, 10 GB          | requires `upload`                          | Upload jobs. Not on training nodes, prefers the upload nodes.                            |
| `pulsar_it_tpv`, `pulsar_it02_tpv`, `pulsar_it03_tpv`, `pulsar_it04_tpv`, `pulsar_oci_tpv`, `pulsar_aws_tpv` | one Pulsar runner each | from 8 cores/16 GB to 31 cores/120 GB | each requires its own tag (`it-pulsar`, `it02-pulsar`, ...) | Remote Pulsar nodes, always with Singularity (no Conda there). |

Two abstract destinations hold the common settings:

- `basic_singularity_destination` (parent of `condor_tpv`): Singularity cache, `singularity_volumes` (job directory,
  datasets, CVMFS reference data, `/tmp` mapped to the job tmp dir), default container. `singularity_enabled` is not set
  here: the `container` rule sets it per job;
- `pulsar_default` (parent of the Pulsar destinations): Pulsar staging, transport, `singularity_enabled: true`.

For HTCondor requirements, node attributes and job policies, see [HTCondor](./htcondor.md#galaxy-integration).

## Conda or Singularity

Today Conda is the default dependency system: a job runs with the Conda environment of the tool requirements, unless
the `container` rule enables Singularity for it. The switch to Singularity as default is planned for when the local
CVMFS Stratum 1 and the site squid proxies are in production, after gradual tests; until then the rules below decide
case by case.

### When a job runs in Singularity

The `container` rule in `tool_defaults.yml` sets `singularity_enabled: true` when the tool is not a Galaxy internal tool
(`__*__`, data sources, interactive tools, tools that need Galaxy's own Python environment), is not in
`conda_legacy_tools.yml`, and one of these is true:

| Condition                                  | Why                                                                                                         |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| the tool has the `singularity` (or `docker`) scheduling tag | It is listed in `singularity_tools.yml`, or the shared database tags it.                  |
| the tool is **container-only**             | It declares a `<container>` and no `<requirement>`: there is no Conda environment to use.                    |
| the user has the `apptainer-only-users` role | To test all the tools in containers with a test account.                                                  |
| `singularity_default` is `true`            | The switch: every tool runs in Singularity (except the two exclusions above).                                 |

```YAML
      - id: container
        if: |
          tags = set(entity.tpv_tags.require or []) | set(entity.tpv_tags.prefer or [])
          internal = (...)
          apptainer_user = (...)
          # Container-only tools: a <container> and no <requirement>, so there is no Conda environment to use.
          container_only = bool(getattr(tool, "containers", None)) and not list(getattr(tool, "requirements", None) or [])
          not conda_legacy and not internal and (
              singularity_default or bool(tags & {"singularity", "docker"}) or apptainer_user or container_only
          )
        params:
          singularity_enabled: true
```

The container-only condition is generic: it also covers the container-only tools installed in the future, with no
entry to add.

### singularity_tools.yml

Each entry only adds the `singularity` scheduling tag (`{scheduling: {require: [singularity]}}`); cores, memory and
the other settings of the tool stay in `tools.yml`. The file has two parts:

1. **Tools that need a container to work**, one entry per tool with a comment on the reason (e.g. MultiQC, DeepVariant,
   RepeatModeler, Trinity 2.9.1, QIIME 2). Most entries match all the versions of the tool (`.../.*`).
2. **Tools whose Conda environment is missing or cannot be built**, while an image for their requirements is on
   `/cvmfs/singularity.galaxyproject.org`. These entries match only the exact versions found in the check
   (`.../(1\.0\+galaxy0|1\.1\+galaxy0)$`): a newer version of the same tool keeps using Conda. Left out on purpose:
   - the versions used by the IWC workflows that pass on usegalaxy.it (they are tested and must not change);
   - the tools hidden on usegalaxy.eu;
   - the GPU tools (no GPU nodes yet);
   - the tools in the Conda legacy lists of usegalaxy.eu
     ([`conda_in_container.yml.j2`](https://github.com/usegalaxy-eu/infrastructure-playbook/blob/master/files/galaxy/tpv/conda_in_container.yml.j2))
     and usegalaxy.fr (`conda_legacy_tools.yml`).

Tools whose Conda environment cannot be built and that have no container are not here: they are uninstalled and kept
out of the tools repository (`excluded_revisions.yaml` in
[usegalaxy-it-tools](https://github.com/usegalaxy-it/usegalaxy-it-tools)).

`singularity_tools.yml` must be deleted at the switch to Singularity as default (from the job configuration, from
`galaxy_config_files` and from the repository).

### conda_legacy_tools.yml

Tools that must keep running with Conda, also after the switch (`inherits: _conda_legacy`, which sets the
`conda_legacy` context flag). A tool must not be both here and in `singularity_tools.yml`: this file is loaded later
and wins.

### Where the containers come from

`templates/galaxy/config/container_resolvers_conf.yml.j2` (installed as `container_resolvers_config_file`). The
resolvers are tried in order, the first one that returns a container wins:

| Resolver                     | What it finds                                                                                                            |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `explicit`                   | The `<container>` of the tool wrapper, when its type is enabled.                                                         |
| `cached_explicit_singularity`| The `<container type="docker">` of the wrapper, pulled once into `<galaxy_data_path>/container_cache/singularity/explicit/` and reused. |
| `cached_mulled_singularity`  | The BioContainer built from the tool requirements (single package or `mulled-v2-*`), first on `/cvmfs/singularity.galaxyproject.org/all/`, then in the local cache `container_cache/singularity/mulled/`. |
| `mulled_singularity`         | Not on CVMFS nor cached: pulls the image into the local cache (`auto_install: true`).                                     |

If no resolver finds a container, the job uses `singularity_default_container_id` of the destination
(`/cvmfs/singularity.galaxyproject.org/all/centos:8.3.2011`, an empty image): the tool usually fails, so check that an
image exists before moving a tool to Singularity.

### CVMFS client cache on the compute nodes

The images on CVMFS are read on demand and kept in the CVMFS client cache of each HTCondor compute node: a 1 TB volume
mounted on `/var/lib/cvmfs`. The cache size is `cvmfs_quota_limit` in `inventories/prod/group_vars/htcondor_exec.yml`
(900000 MB; the role default is 4000 MB, too small for the images and the reference data). Only the compute nodes have
this volume: the Galaxy and Celery VMs keep the default.

Check on a node:

```bash
cvmfs_config showconfig singularity.galaxyproject.org | grep QUOTA_LIMIT
```

Until the local Stratum 1 and the squid proxies are in production, every node downloads every image from a public
Stratum 1: the first job of a tool on a node is slower.

### Move a tool to Singularity

1. Check what usegalaxy.eu and usegalaxy.fr do for the tool (their TPV `tools.yml`, the Conda legacy lists, and the
   [shared database](https://github.com/galaxyproject/tpv-shared-database)).
2. Check that an image exists: for a tool with requirements, the mulled name of its requirements in
   `/cvmfs/singularity.galaxyproject.org/all/`; for a container-only tool, the `<container>` of the wrapper.
3. Add an entry to `singularity_tools.yml` (all versions, or exact versions with `$` at the end), with a comment on why.
4. Do not add tools used by the IWC workflows that pass, unless the workflows are tested again.
5. Test with a real job (or with an account with the `apptainer-only-users` role), then open the pull request.

## Remote Pulsar nodes

Users choose where to run their jobs in **User > Preferences > Manage Information > Remote resources id**
(`files/galaxy/config/user_preferences_extra_conf.yml`). The value is the tag of a Pulsar destination (e.g.
`it03-pulsar` for GARR). The `remote_resources` rule adds it to the job as `require`, so the job can only go to that
destination.

Galaxy internal tools (`__.*__`, upload included) inherit `_basic_internal_tool` in `tools.yml`, which removes the
Pulsar tag again: uploads, metadata and the other internal jobs always run on the local pool.

To send all the jobs of a user to a Pulsar node without asking them to change the preferences, add a `require` tag for
that user in `users.yml`:

```YAML
users:
  someone@example.org:
    scheduling:
      require:
        - it03-pulsar
```

## Users and roles

| Galaxy role             | Effect                                                                                                    | Where                     |
| ----------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------- |
| `training-<event>`      | Jobs of the role members can also run on the nodes reserved to that training (`GalaxyGroup`).            | `tool_defaults.yml`       |
| `apptainer-only-users`  | All the tools of the role members run in Singularity (except the Conda legacy ones).                     | `tool_defaults.yml`       |
| `metaspades-large-mem`  | metaSPAdes jobs of the role members get 16 cores and 500 GB and run only on the big-memory node.         | `tools.yml`               |
| `dataplant*`, `storage-test*` | Datasets of the role members go to a dedicated object store (`object_store_id`).                   | `roles.yml`               |

Roles are created and assigned from the Galaxy admin interface. Their names must match the ones used in the rules.

## OOM resubmission

`resubmission.yml` resubmits a job that `condor_tpv` killed for using more memory than it requested. It works only with
the `htcondor` runner, which reports these failures as `memory_limit_reached`:

- up to 3 resubmissions, 60 seconds apart;
- the memory is doubled at each attempt (`OOM_SCALING_FACTOR: 2`) and capped at 500 GiB (`OOM_SCALING_CAP`), below the
  largest HTCondor slot, otherwise the job would never match and stay idle;
- `condor_upload` is left out on purpose.

The file must stay last in `tpv_config_files`.

## How to change the configuration

1. Before proposing a rule, check what usegalaxy.eu and usegalaxy.fr do for the same tool, and the shared database.
2. Change the files in a branch of `infrastructure-playbook` and open a pull request against `cnr-deploy`.
3. Check the files before merging. With TPV installed in a virtual environment (`pip install total-perspective-vortex`
   plus the `galaxy-app` package of the same Galaxy release, needed for dry runs):

   ```bash
   # Lint the files together, as the Ansible role does
   tpv lint <file>

   # Where would this tool go, with which resources, for this user?
   tpv dry-run --job-conf <rendered_job_conf.yml> --tool <tool_id> --user <email>
   ```

4. After the merge, run the Galaxy playbook. If the lint fails in `tpv_auto_lint`, the new files are not installed and
   Galaxy keeps the previous configuration.
5. Check a real job of the changed tool (destination, cores and memory in the job information page, or `condor_q` on
   the Galaxy VM).

## References

- [TPV documentation](https://total-perspective-vortex.readthedocs.io/en/latest/index.html)
- [TPV shared database](https://github.com/galaxyproject/tpv-shared-database)
- [UseGalaxy.it TPV configuration](https://github.com/usegalaxy-it/infrastructure-playbook/tree/cnr-deploy/files/galaxy/tpv) (branch `cnr-deploy`)
- [usegalaxy_eu.tpv_auto_lint](https://github.com/usegalaxy-eu/ansible-tpv-lint) Ansible role
- [usegalaxy.eu TPV configuration](https://github.com/usegalaxy-eu/infrastructure-playbook/tree/master/files/galaxy/tpv), source of the OOM resubmission and of several tool rules
- [Galaxy container resolvers](https://docs.galaxyproject.org/en/master/admin/container_resolvers.html)
- [HTCondor](./htcondor.md)

## Author Information

[Polina Khmelevskaia](https://github.com/po-khmel) (first version, 2023)  
Updated for the `cnr-deploy` configuration by the UseGalaxy.it team (2026).
