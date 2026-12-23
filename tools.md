# How to install and update tools on Usegalaxy.it

- [Overview](#overview)
- [Repository and requirements](#repository-and-requirements)
- [Which tools usegalaxy.it does not install, or hides](#which-tools-usegalaxyit-does-not-install-or-hides)
- [Monthly alignment with usegalaxy.eu](#monthly-alignment-with-usegalaxyeu)
- [Install the tools](#install-the-tools)
- [Uninstall excluded revisions](#uninstall-excluded-revisions)
- [Add or pin a single tool](#add-or-pin-a-single-tool)
- [Reports](#reports)
- [See also](#see-also)
- [Author Information](#author-information)

## Overview

The tools of usegalaxy.it follow the tools of usegalaxy.eu, with three differences:

1. revisions that cannot run on usegalaxy.it, and revisions that usegalaxy.eu hides, are **not installed**
   (`excluded_revisions.yaml`);
2. a few tools are **installed but hidden** from the tool panel: GPU tools, and revisions hidden by usegalaxy.eu that are
   used by IWC workflows (toolbox filter in infrastructure-playbook);
3. when a new file is imported from usegalaxy.eu, its lockfile is trimmed to the **3 most recent revisions** of each
   tool, so that the first installation does not install every old revision. Afterwards the lockfile is not trimmed
   again: the updates add the new revisions to it.

The tools files live in [usegalaxy-it-tools](https://github.com/usegalaxy-it/usegalaxy-it-tools); the EU tools files are
a git submodule of it. The [README](https://github.com/usegalaxy-it/usegalaxy-it-tools/blob/main/README.md) of the
repository documents every script and option; this page is the procedure.

## Repository and requirements

| Path | Content |
| --- | --- |
| `files/` | `*.yaml` (tool lists) and `*.yaml.lock` (pinned revisions): what usegalaxy.it installs |
| `usegalaxy-eu-tools/` | Submodule: [usegalaxy-eu-tools](https://github.com/usegalaxy-eu/usegalaxy-eu-tools) |
| `excluded_revisions.yaml` | Revisions that must not be installed, each with its reason |
| `scripts/import_from_eu.py` | Compares the EU yaml files with `files/` and imports the differences (interactive) |
| `scripts/sync_all.sh` | Fixes and updates the lockfiles, then removes the excluded revisions again |
| `scripts/lint_all.sh` | Validates the yaml files; fails if an excluded revision is still in `files/` |
| `scripts/install_all.sh` | Installs the lockfiles of `files/` with `shed-tools` |
| `scripts/uninstall_excluded.py` | Uninstalls from Galaxy the excluded revisions that are installed |
| `trim-revisions/trim_revisions.py` | Keeps the 3 most recent revisions of each tool: used on the lockfile of a new file |

```bash
git clone --recurse-submodules git@github.com:usegalaxy-it/usegalaxy-it-tools.git
cd usegalaxy-it-tools
pip install -r requirements.txt        # bioblend, ephemeris, pykwalify, PyYAML
```

Installing and uninstalling need an **admin** API key of usegalaxy.it in `GALAXY_API_KEY`. Never commit it.

## Which tools usegalaxy.it does not install, or hides

| Case | Where | Effect |
| --- | --- | --- |
| Cannot run: no Conda environment can be built and there is no container | `excluded_revisions.yaml`, reason `cannot run` | Not installed |
| Hidden on usegalaxy.eu | `excluded_revisions.yaml`, reason `Hidden on usegalaxy.eu` | Not installed |
| Hidden on usegalaxy.eu, but used by an IWC workflow | `inventories/prod/hidden_tools.yml` (infrastructure-playbook), exact tool id and version | Installed, hidden from the panel |
| Hidden on usegalaxy.eu, in a revision that also has tools usegalaxy.eu shows | `hidden_tools.yml`, exact tool id and version | Installed, hidden from the panel (a revision cannot be uninstalled in part) |
| GPU tools (usegalaxy.it has no GPU nodes) | `hidden_tools.yml`, regular expressions | Installed, hidden from the panel, every version |

Notes:

- A hidden tool still runs when it is called by id, so workflows that use it keep working. It is not in the tool panel
  and not in the search of the UI.
- `excluded_revisions.yaml` lists **revisions**, not tools. When usegalaxy.eu publishes a newer revision of a tool,
  the import proposes it like any other. If the new revision is hidden on usegalaxy.eu too, add it to the list (see the
  checks in step 2 below).
- Tools hidden by exact id and version in `hidden_tools.yml` must be updated by hand when a newer version is installed;
  GPU tools are matched by regular expression and stay hidden in every version.
- To allow a revision again, remove it from `excluded_revisions.yaml`; to show a tool again, remove it from
  `hidden_tools.yml`.

## Monthly alignment with usegalaxy.eu

Work on a branch and open a pull request to `main`.

### 0. Branch and submodule

```bash
git checkout main && git pull
git checkout -b eu-sync-$(date +%Y%m)
git submodule update --remote usegalaxy-eu-tools
git add usegalaxy-eu-tools
```

### 1. See what changed in usegalaxy.eu (writes nothing)

```bash
scripts/import_from_eu.py -n -v > /tmp/eu_diff.txt
```

The output starts with one row per EU file: `NEW (not in files/)`, `identical` or `differs: +added -removed ~changed`.
Repositories whose revisions are all excluded are printed as `excluded (excluded_revisions.yaml), not proposed`.

### 2. Checks before accepting anything

On the tools that are new or changed in usegalaxy.eu:

- **Hidden on usegalaxy.eu**: add the revision to `excluded_revisions.yaml` with reason `Hidden on usegalaxy.eu`.
  If the tool is used by an IWC workflow, do not exclude it: add it to `hidden_tools.yml` instead.
- **New GPU tools**: add a pattern to `hidden_tools.yml`.
- **New versions of tools hidden by exact id** in `hidden_tools.yml`: add the new version there.
- **Tools only in `files/`** (removed from usegalaxy.eu, or specific to usegalaxy.it): do not remove them without
  checking.

### 3. Import

```bash
scripts/import_from_eu.py                 # interactive; -f <file> for one file
```

For a **new** file, trim its EU lockfile into `files/` and check the `warning` column of the report:

```bash
python3 trim-revisions/trim_revisions.py usegalaxy-eu-tools/<name>.yaml.lock \
    --output files/<name>.yaml.lock --keep 3 \
    --report trim-revisions/reports/trim_report.<name>.tsv
```

### 4. Update the lockfiles

```bash
scripts/sync_all.sh
```

It runs `fix-lockfile.py` and `update-tool.py` of the EU submodule on every file of `files/`, then
`apply_exclusions.py`, which removes the excluded revisions that the update may have added back. The lockfiles of
files already in `files/` are not trimmed: the new revisions are added to the ones already there.

### 5. Validate and review

```bash
scripts/lint_all.sh
git diff --stat files/ && git diff files/
```

### 6. Pull request

Commit `files/`, `excluded_revisions.yaml`, the trim reports and the submodule, and open a pull request to `main`.
If step 2 changed `hidden_tools.yml`, open a pull request on infrastructure-playbook too and deploy it **before**
installing, so that the tools are already hidden when they appear.

### 7. Install, uninstall, check

After the merge:

1. [install the tools](#install-the-tools);
2. if step 2 added exclusions, [uninstall them](#uninstall-excluded-revisions);
3. check that the Conda environments of the new tools resolve. Conda comes first; if a tool cannot run with Conda and
   has no container, exclude it (reason `cannot run`) and uninstall it; if it needs a container, it needs a TPV rule;
4. after the next Galaxy deploy, check that the hidden tools are not in the tool panel.

## Install the tools

```bash
DRY_RUN=1 GALAXY_API_KEY=... scripts/install_all.sh                    # print the commands only
GALAXY_SERVER=https://usegalaxy.it GALAXY_API_KEY=... scripts/install_all.sh
GALAXY_SERVER=https://usegalaxy.it GALAXY_API_KEY=... scripts/install_all.sh files/tools_iuc.yaml.lock   # one file
```

`install_all.sh` runs `shed-tools install` on every lockfile of `files/` (or on the ones given as arguments) and appends
the output to `report.log`. At the end it lists the lockfiles that failed. `shed-tools` installs what is listed and
**never removes anything**: revisions removed from a lockfile stay installed until they are uninstalled.

## Uninstall excluded revisions

```bash
GALAXY_API_KEY=... scripts/uninstall_excluded.py --galaxy https://usegalaxy.it                      # dry run
GALAXY_API_KEY=... scripts/uninstall_excluded.py --galaxy https://usegalaxy.it --apply --limit 20   # 20 revisions
```

- The dry run lists the installed revisions that are in `excluded_revisions.yaml`, with the reason and the tools each
  one contains. Review the tools before applying.
- Every uninstall makes Galaxy reload its toolbox: go in batches with `--limit` and run the same command again to go
  on. Revisions already uninstalled are skipped.
- A failed uninstall is reported and the script goes on; the summary lists the failures (exit code 1).
- Everything is also written to `uninstall_excluded-<date>.log`.
- Uninstalling removes the tool from disk: workflows of users that use it no longer open, and old jobs cannot be
  rerun. If a tool is still used, hide it instead (`hidden_tools.yml`).

## Add or pin a single tool

- **A tool that is not in usegalaxy.eu**: add it to the right `files/*.yaml`, run `scripts/sync_all.sh`, then lint,
  pull request and install.
- **A specific revision** (for example a version required by an IWC workflow): add the changeset revision to the
  `revisions` list of the tool in its `files/*.yaml.lock`, run `scripts/lint_all.sh`, then pull request and install
  (`scripts/install_all.sh files/<name>.yaml.lock`). If the revision is in `excluded_revisions.yaml`, remove it from
  there first, or lint fails.

## Reports

`install_all.sh` appends the `shed-tools` output to `report.log` in the repository root. A Markdown report can be made
from it with:

```bash
cat report.log | python usegalaxy-eu-tools/scripts/generate-report.py > <path/to/file.md>
```

The reports of the Jenkins builds are in the `reports/` directory of usegalaxy-it-tools.

## See also

- [usegalaxy-it-tools README](https://github.com/usegalaxy-it/usegalaxy-it-tools/blob/main/README.md): every script
  and option
- [TPV](./tpv.md): where tools run, Conda or Singularity
- [CI/CD and Jenkins in Usegalaxy.it](./jenkins.md)

## Author Information

[Marco Tangaro](https://github.com/mtangaro/)

[Polina Khmelevskaia](https://github.com/po-khmel)
