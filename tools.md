# How to install and update tools on Usegalaxy.it

- [Overview](#overview)
- [Repository and requirements](#repository-and-requirements)
- [Which tools usegalaxy.it does not install, or hides](#which-tools-usegalaxyit-does-not-install-or-hides)
- [Monthly update (step by step)](#monthly-update-step-by-step)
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
  the import proposes it like any other. If the new revision is hidden on usegalaxy.eu too, add it to the list (see step 3 of the monthly update).
- Tools hidden by exact id and version in `hidden_tools.yml` must be updated by hand when a newer version is installed;
  GPU tools are matched by regular expression and stay hidden in every version.
- To allow a revision again, remove it from `excluded_revisions.yaml`; to show a tool again, remove it from
  `hidden_tools.yml`.

## Monthly update (step by step)

The tools are updated **by hand, once a month**. The whole update is one branch and one pull request on
usegalaxy-it-tools, then the installation from Jenkins. Plan about half a day; the installation itself can take
hours.

Checklist (details in the steps below):

- [ ] 1. Branch and EU submodule updated
- [ ] 2. Differences with usegalaxy.eu saved to a file
- [ ] 3. New and changed tools checked (hidden on EU, GPU, IWC, only in usegalaxy.it)
- [ ] 4. Differences imported into `files/`
- [ ] 5. Lockfiles updated with `sync_all.sh`
- [ ] 6. Lint passed and diff reviewed
- [ ] 7. Pull request merged (and the infrastructure-playbook one, if `hidden_tools.yml` changed)
- [ ] 8. Installation: dry run, then real
- [ ] 9. Excluded revisions uninstalled (only if step 3 added exclusions)
- [ ] 10. Final checks

### 1. Branch and EU submodule

```bash
cd usegalaxy-it-tools
git checkout main && git pull
git submodule update --init usegalaxy-eu-tools            # first time only
git checkout -b eu-sync-$(date +%Y%m)
git submodule update --remote usegalaxy-eu-tools
git -C usegalaxy-eu-tools log --oneline -1                 # the EU commit you are aligning to
git add usegalaxy-eu-tools
```

### 2. See what changed in usegalaxy.eu

```bash
scripts/import_from_eu.py -n -v > eu_diff_$(date +%Y%m).txt
head -60 eu_diff_$(date +%Y%m).txt
```

Nothing is written to `files/`. The file starts with one row per EU file:

| Status | Meaning | What to do |
| --- | --- | --- |
| `identical` | nothing to do | |
| `differs: +N -N ~N` | tools added, removed or changed in EU | check them in step 3, import in step 4 |
| `NEW (not in files/)` | a tool file that usegalaxy.it does not have | decide whether to import it |

Lines `excluded (excluded_revisions.yaml), not proposed` are repositories that stay out: nothing to do.

Keep the file: it is the record of what you decided. Do not commit it.

### 3. Check the new and changed tools

For every tool in the `+` (new) and `~` (changed) lists of step 2:

1. **Is it hidden on usegalaxy.eu?** Look for it in the tool panel of usegalaxy.eu: if it is installed there but not
   in the panel, it is hidden.
   - Not used by any IWC workflow: add the new revisions to `excluded_revisions.yaml`, with
     `reason: "Hidden on usegalaxy.eu: <tool id> <version>"`.
   - Used by an IWC workflow: keep it, and add its tool id and version to `usegalaxy_it_hidden_tool_ids` in
     `inventories/prod/hidden_tools.yml` (infrastructure-playbook).
2. **Is it a GPU tool?** If no pattern in `usegalaxy_it_hidden_tool_patterns` (`hidden_tools.yml`) matches it, add one.
3. **Is it a new version of a tool hidden by exact id** in `usegalaxy_it_hidden_tool_ids`? Add the new version.

For every tool in the `-` (only in usegalaxy.it) list: it was removed from usegalaxy.eu, or it is specific to
usegalaxy.it. **Do not remove it** unless you know why.

### 4. Import

```bash
scripts/import_from_eu.py                 # every file, interactive
scripts/import_from_eu.py -f tools_iuc    # or one file at a time
```

For each file and each list the script asks: `y` all, `n` none (default), `i` one by one, `l` list, `q` quit.
Answer according to step 3. The script checks every edit before writing it.

**Only for a file that was `NEW`**: trim its EU lockfile to the 3 most recent revisions of each tool, so that the first
installation does not install every old revision, then check the `warning` column of the report:

```bash
python3 trim-revisions/trim_revisions.py usegalaxy-eu-tools/<name>.yaml.lock \
    --output files/<name>.yaml.lock --keep 3 \
    --report trim-revisions/reports/trim_report.<name>.tsv
```

The lockfiles of the files already in `files/` are **not** trimmed.

### 5. Update the lockfiles

```bash
scripts/sync_all.sh
```

For every file of `files/` it runs `fix-lockfile.py` (adds the tools missing from the lockfile) and `update-tool.py`
(adds the newest revision of every tool), then `apply_exclusions.py`, which removes again the excluded revisions that
the update may have added. It queries the Tool Shed and can take a while.

### 6. Lint and review

```bash
scripts/lint_all.sh                       # must end without errors
git status
git diff --stat files/
git diff files/
```

`lint_all.sh` fails if a yaml file is not valid or if an excluded revision is still in `files/`.
In the diff, expect: new revisions added to the lockfiles, the tools imported in step 4. Look for anything you did not
decide (a tool removed, a section changed).

### 7. Pull request

```bash
git add files/ excluded_revisions.yaml trim-revisions/reports/ usegalaxy-eu-tools
git commit -m "Align with usegalaxy-eu-tools $(git -C usegalaxy-eu-tools log -1 --format=%h)"
git push -u origin eu-sync-$(date +%Y%m)
```

Open the pull request to `main` and merge it.

If step 3 changed `hidden_tools.yml`: open the pull request on infrastructure-playbook too, merge it and wait for the
Galaxy deploy **before** step 8, so that the new tools are already hidden when they are installed.

### 8. Install

From Jenkins (job `usegalaxy.it-tools`, **Build with Parameters**):

1. first build with `DRY_RUN` checked: the console prints the `shed-tools` commands; check that the lint stage passed;
2. second build with `DRY_RUN` unchecked: installs, writes the report in `reports/` and archives `report.log`.

Or from the command line:

```bash
DRY_RUN=1 GALAXY_API_KEY=... scripts/install_all.sh
GALAXY_SERVER=https://usegalaxy.it GALAXY_API_KEY=... scripts/install_all.sh
```

At the end the script lists the lockfiles that failed. Look for the errors in `report.log` and install a single
lockfile again with `scripts/install_all.sh files/<name>.yaml.lock`. See [Install the tools](#install-the-tools).

### 9. Uninstall excluded revisions

Only if step 3 added revisions to `excluded_revisions.yaml` and they were already installed:

```bash
GALAXY_API_KEY=... scripts/uninstall_excluded.py --galaxy https://usegalaxy.it                      # dry run
GALAXY_API_KEY=... scripts/uninstall_excluded.py --galaxy https://usegalaxy.it --apply --limit 20   # repeat until 0 left
```

Read the list of tools in the dry run before applying. See
[Uninstall excluded revisions](#uninstall-excluded-revisions).

### 10. Final checks

- **Failed installs**: none left in the summary of step 8.
- **Conda environments** of the new tools: open a few new tools and run them on test data, or look at the job errors of
  the following days. Conda comes first: a tool that cannot run with Conda and has no container is excluded
  (`reason: cannot run`, then step 9); a tool that needs a container needs a TPV rule ([TPV](./tpv.md)).
- **Tool panel** after the next Galaxy deploy: the tools hidden in step 3 are not in the panel or in the search.
- **IWC workflows**: the tools they use are still there (a hidden tool still runs by id).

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
