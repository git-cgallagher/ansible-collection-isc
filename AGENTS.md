# AGENTS.md — ansible-collection-isc

Ansible collection **`git_cgallagher.isc`** (MIT) for ISC network services. It
holds the Kea roles `kea_dhcp` and `kea_dhcp_msdns`, the BIND role `bind9`, and
the Stork roles `stork_server`, `stork_agent` and `stork_repository`. Public repo `git-cgallagher/ansible-collection-isc`,
published to Galaxy as `git_cgallagher.isc`.

It **replaces** the standalone role `git-cgallagher.kea_dhcp` (repo
`ansible-role-kea-dhcp`, deleted 2026-10-31), whose full git history is merged in under
`roles/kea_dhcp`. Work on branches and PRs; `main` is protected.

⚠️ Other sessions may use `~/Code/ansible-collection-isc` at the same time:
`git checkout -b` there carries their uncommitted work onto your branch. Do
your work in a separate `git worktree` instead.

## Layout

```
roles/kea_dhcp/          Kea DHCP (packages or Kubernetes); its README is the user guide
roles/bind9/             BIND 9 authoritative server from distro packages (Kea's DDNS target)
roles/stork_*            Stork server, agent, package repository
docker/                  Stork image Dockerfiles (ISC publishes none)
examples/                ready-to-adapt playbook + inventory pairs (kea_dhcp/, stork_server/); examples/README.md lists them
roles/kea_dhcp/molecule/default/    Kea package installs on 7 platforms (no init: configs validated, services not started)
roles/kea_dhcp/molecule/ha3/        Kea 3-node HA (primary + standby + backup): starts Kea, checks states + failover
roles/kea_dhcp/molecule/container/  Kea container mode: systemd + Docker in the node, Kea 3.0 and 2.6 + ctrl-agent
roles/kea_dhcp/molecule/dns/        Kea DDNS end to end: MIT KDC + BIND 9, bind9-gss-tsig and rfc2136
roles/kea_dhcp_msdns/molecule/default/  kea_dhcp_msdns on Samba AD + Kea ms-dns: kinit and GSS-TSIG key exchange
roles/kea_dhcp_msdns/molecule/windows/  real Windows Server 2022 DC + Microsoft DNS (KVM; manual windows-dc workflow)
roles/bind9/molecule/default/           BIND on 5 distros (9.16/9.18/9.20): named started in verify, TSIG update lands, unsigned refused
roles/stork_server/molecule/default/    Stork server + agents next to Kea 3.0 (no auth) and 3.2 (basic auth)
roles/stork_agent/molecule/container/   Stork on AL2023: server from packages, agent in a container next to containerised Kea
tests/kea_dhcp/          render 8 Kea deployment shapes + `kea -t` in ISC 2.6/3.0/3.2 images
docs/                    stork-research, stork-kubernetes, testing, kea_dhcp-changelog-standalone
```

## Checks (all must pass before a change is done)

Easiest: run them in the same image CI uses, through the wrapper (needs Docker). It has every
tool, the Molecule driver and the third-party collections, so nothing to install:

```bash
export RUNTIME_IMAGE=$(sed -n 's/^ *RUNTIME_IMAGE: //p' .github/workflows/ansible-test.yml)
.github/ci/runtime.sh ansible-lint
.github/ci/runtime.sh tests/kea_dhcp/run.sh
(cd roles/kea_dhcp && ../../.github/ci/runtime.sh molecule test -s default --platform-name kea-debian12)
```

Or install the tools yourself:

```bash
# The tools at CI's versions (the image's constraints.txt), plus the Molecule driver and its
# collection (one tag for both):
export RUNTIME_IMAGE=$(sed -n 's/^ *RUNTIME_IMAGE: //p' .github/workflows/ansible-test.yml)
docker run --rm "$RUNTIME_IMAGE" cat /usr/share/ansible-runtime/constraints.txt > /tmp/constraints.txt
pip install -c /tmp/constraints.txt ansible-core ansible-lint yamllint molecule \
  "molecule-git-cgallagher[windows] @ git+https://github.com/git-cgallagher/ansible-collection-molecule@v0.5.1"
ansible-galaxy collection install git+https://github.com/git-cgallagher/ansible-collection-molecule.git,v0.5.1
ansible-galaxy collection install -r requirements.yml -p ./collections
mkdir -p .molecule-collections/ansible_collections/git_cgallagher && ln -sfn ../../.. .molecule-collections/ansible_collections/git_cgallagher/isc
ansible-lint && yamllint .          # production profile, must stay at 0
tests/kea_dhcp/run.sh               # Kea render + kea -t (Docker; amd64 images)
tests/argument_specs/run.sh         # every role: spec matches defaults, ansible-doc loads, bad input rejected
.github/ci/ci-green-test.sh         # the release gate, offline: a fake gh, no network or token (needs jq)
# Molecule runs from the role directory (scenarios live in roles/<role>/molecule/):
(cd roles/kea_dhcp && molecule test -s default)    # per platform in CI: --platform-name <name>
(cd roles/kea_dhcp && molecule test -s ha3)        # 3-node HA states + failover
(cd roles/kea_dhcp && molecule test -s dns)        # DDNS: GSS-TSIG + TSIG updates land in BIND
(cd roles/kea_dhcp && molecule test -s container)  # container mode (native-arch nodes; dockerd crashes under QEMU)
(cd roles/kea_dhcp_msdns && molecule test -s default)  # AD side (Samba) + Kea Kerberos/TKEY
(cd roles/kea_dhcp_msdns && molecule test -s windows)  # real Windows DC + Microsoft DNS (Linux+KVM only; CI: manual windows-dc workflow)
(cd roles/bind9 && molecule test -s default)       # per platform in CI: --platform-name <name>
(cd roles/stork_server && molecule test -s default)
(cd roles/stork_agent && molecule test -s container)
```

CI's sanity matrix covers the released `stable-2.18`…`stable-2.21` branches only. ansible-core
`devel` is no longer tested (owner decision, 2026-11-01); add each new stable branch to the matrix
instead.

Sanity needs an `ansible_collections/git_cgallagher/isc` checkout:
`ansible-test sanity --venv`. The tests reach the roles as `git_cgallagher.isc.*`
through a collections path created at run time. Never commit a directory
symlink: ansible-test's `symlinks` check rejects it, and the old
`tests/render/roles/kea_dhcp -> ../../..` link made ansible-lint recurse.

**Argument specs.** Every role has `meta/argument_specs.yml`, and ansible-core
validates it when the role starts. A new or renamed variable in
`defaults/main.yml` needs a matching option there, with a type and
description; a secret needs `no_log: true`. Never put `no_log` on a whole
`dict` or `list`: ansible-core 2.22 then masks every string and number inside
it (see Gotchas). Mark only the secret sub-option under `options:`, as
`bind9_tsig_keys.secret` does. For a free-form dict, keep the secret out of the
output of the task that uses it, as `kea_dhcp`'s config tasks do. The
`argument-specs` workflow (`tests/argument_specs/check.py`) fails a PR that
breaks either rule, sub-options included. Variables starting with `_` or
containing `__` are internal and exempt.

## Releasing (automated: every merge to main is released)

1. In the PR, bump `version` in `galaxy.yml` (semver) and add a
   `## <version>` entry to `CHANGELOG.md`. The **`version-bump`** check in
   `ansible-test.yml` fails any PR that changes shipped files (anything not
   in `build_ignore`, `tests/` or `roles/*/molecule/`) without both. PRs that only
   touch CI, tests or `AGENTS.md` need no bump.
   **Docs ship too.** The job's `ignore` regex (the source of truth) skips only
   `.github/`, `roles/*/molecule/`, `tests/`, `AGENTS.md`, `.ansible-lint`,
   `.ansible-lint-ignore`, `.yamllint` and `.gitignore`. Everything else counts
   as shipped: `README.md`, `CHANGELOG.md`, `docs/`, role READMEs. So even a
   typo fix there needs a version bump and publishes a new Galaxy release.
2. Merge. When `ansible-test` goes green on `main`, **`release.yml`**:
   - checks that the merge commit passed CI on `main`, `argument-specs`
     included (the release gate, below);
   - builds the collection;
   - publishes it to Galaxy if that version isn't there (secret
     `GALAXY_API_KEY` in the `galaxy` environment, which only `main` can
     deploy to);
   - creates the `v<version>` tag and GitHub release (tarball plus the
     CHANGELOG section) if they're missing.
3. `release.yml` is idempotent. It also runs **weekly** (Tue 14:00 UTC) and
   on demand (`gh workflow run release.yml`), so a failed or skipped publish
   heals itself. Those runs publish `main`'s head, once the gate has checked it.

**Only a commit that passed CI on main is published** (release gate,
2026-12-04). Every `release.yml` run, whatever its trigger, starts with the
`gate` job, which runs `.github/ci/ci-green.sh` before the release job checks
anything out:

1. It fixes one commit: the CI run's `head_sha` after `ansible-test`, or
   main's head, resolved once, for the weekly and manual runs. Those take no
   SHA, so no caller picks the commit.
2. It requires that commit on main (`compare/<sha>...main` is `identical` or
   `ahead`).
3. Every check main's rulesets require must be a job in that commit's
   **push** runs on main in this repository. They are 23, in two workflows:
   21 in `ansible-test`, plus `argument specs (stable-2.18)` and
   `argument specs (stable-2.21)` in `argument-specs`. Each such job must be
   success, or skipped (`version-bump` runs on pull requests only), and both
   runs must have concluded success. `release.yml` starts after
   `ansible-test` only, so the gate waits for `argument-specs` if it is still
   running; a weekly or manual run that finds main's CI still running waits
   for all of it. Either waits up to 30 minutes (`--wait 1800`), then fails.

Any error, missing run or red run fails the job with the reason as an
`::error::`, and nothing is published. The `release` job then checks out,
publishes and tags exactly the commit the gate printed, and checks the
checkout against it. The gate job has no environment or secret. Its token is
`contents: read` plus `actions: read` (to list the runs); the release job's is
unchanged. The gate script comes from the same commit as the running workflow
file (`github.sha`), never from the CI run's `head_sha` once main has moved
on. After a merge, and on every weekly or manual run from main, that is
main's head, which is also the commit the gate judges.

`.github/ci/ci-green.sh` and `.github/ci/ci-green-test.sh` are byte-for-byte
copies of git-cgallagher/ansible-collection-aws's, where the gate started
(its PR #12); keep every copy identical. `ci-green-test.sh` tests the gate
offline, including the command line `release.yml`'s gate step passes on each
trigger (`step_args` in the suite), and CI's `lint` job runs it. `step_args`
passes aws's `--wait 1200`, not this repository's 1800: any wait longer than
the suite's one-second polls takes the same path. Change `step_args`, in every
copy, whenever the gate step's flags change.

```bash
# offline, with a fake gh (needs jq)
.github/ci/ci-green-test.sh
# live and read-only, with your gh login: prints the commit a weekly or manual
# run would publish, or fails with the reason
.github/ci/ci-green.sh --repo git-cgallagher/ansible-collection-isc --ref refs/heads/main --event schedule
# what the run after CI does for a given commit
.github/ci/ci-green.sh --repo git-cgallagher/ansible-collection-isc --ref refs/heads/main \
  --event workflow_run --sha <40-character sha> --run-event push --run-head-branch main \
  --run-head-repo git-cgallagher/ansible-collection-isc --run-conclusion success
```

**A Galaxy version can't be replaced**, only deprecated, so every fix ships
as a new version. Never push shipped-file changes straight to `main`
without a bump: the release job would see the version already published and
skip it, leaving Galaxy behind `main`.

`GALAXY_API_KEY` is an environment secret (Settings → Environments → `galaxy`)
that Chris sets. Agents never read or set it.

The manual fallback, from a clean checkout of the tag, uses
`~/.ansible/galaxy_token`:

```bash
ansible-galaxy collection build --force && ansible-galaxy collection publish git_cgallagher-isc-<version>.tar.gz
```

git_cgallagher.isc 1.0.0 was published this way on 2026-10-27.

## Conventions

- **Every CI job sets `timeout-minutes`** (2026-11-01): GitHub's default is 6 hours, and a
  stalled install or image pull would hold the runner that long. 15 minutes for the quick jobs and
  30 for each `molecule-*` job, several times their slowest green run (7.9 min); `windows-dc`
  keeps 120 with step limits. A new job needs one too. `release.yml`'s `gate` job has 40: it
  takes seconds, but may wait up to 30 minutes for main's CI (Releasing).
- Role variables are prefixed with the role name (`kea_dhcp_`, `bind9_`,
  `stork_server_`, `stork_agent_`, `stork_repository_`). Internal names:
  `kea_dhcp__*`, `bind9__*` and `_stork_<role>_*`.
- New roles name their deployment mode `<role>_deployment` (as `kea_dhcp` and
  `bind9` do), not `<role>_deploy_mode` (the Stork roles' older name, kept for
  compatibility).
- Roles reference each other by FQCN (`git_cgallagher.isc.<role>`).
- Booleans are read with `| bool`.
- READMEs follow Ansible conventions:
  - the collection README uses the collection-template sections;
  - each role README uses the `ansible-galaxy role init` sections.
- Never commit a real secret (workspace rule). Fixtures use obvious
  placeholders, and `tests/kea_dhcp/render/tls.json` (generated test PKI) is
  gitignored.

### kea_dhcp

- Every variable is prefixed `kea_dhcp_` (public) or `kea_dhcp__` (internal); loop vars too.
- Never assume the network: no default interfaces or subnets — assert instead.
- Kea keys are passed through hyphenated, never renamed into role variables.
- Jinja `set` inside a `for` loop does not escape the loop — accumulate with `namespace()`.
- k8s templates rely on `trim_blocks`; keep a blank line before every `---` that follows a
  `{% endif %}` or the YAML documents run together.

## ⚠️ Gotchas (each one was hit during development)

### kea_dhcp

- Kea 3.x **and 2.6.3+** reject unix sockets outside `/var/run/kea` — the literal string
  `/run/kea` fails `kea-ctrl-agent -t` even though it is the same directory.
- ISC images: binaries are `kea:kea 0754`, the container runs as root → dropping ALL caps
  breaks exec. Keep `DAC_OVERRIDE`. Images are linux/amd64 only.
- apk trusts a repo key only if the file name matches the signer
  (`kea-3-0@isc-F10F3BFBD3D43C83.rsa.pub`). New series → add its ID to
  `kea_dhcp_isc_repo_alpine_key_ids` (read it from the repo's `setup.alpine.sh`).
- `deb822_repository` needs `python3-debian` on the target; the role uses `apt_repository`
  with an armored `.asc` keyring instead.
- HA in Kubernetes service mode: Kea needs IPs in peer URLs and binds its own URL, so a peer
  renders itself as `0.0.0.0` and its partner as the partner's ClusterIP (verified live in
  Docker: both peers reach HOT-STANDBY).

- Molecule scenarios live **with their role**, in `roles/<role>/molecule/<scenario>` (owner's
  choice, 2026-10-31; 1.3.1–1.6.1 used the collection-level `extensions/molecule/`). Run them from
  the role directory. `MOLECULE_PROJECT_DIRECTORY` is then the role, so each `molecule.yml` reaches
  the repo root as `${MOLECULE_PROJECT_DIRECTORY}/../..` (collections path, `requirements.yml`,
  `docker/`). A scenario that exercises several roles lives under the role it mainly tests
  (`kea_dhcp_msdns/molecule/default` also deploys `kea_dhcp`). `galaxy.yml` `build_ignore` has
  `roles/*/molecule`, so scenarios never ship to Galaxy; CI job names are unchanged, so the
  ruleset's required checks didn't change.
- ansible-lint treats `register:` names in `roles/<role>/molecule/` playbooks as role variables
  (`var-naming[no-role-prefix]`). `.ansible-lint-ignore` skips that one rule per scenario file; a new
  scenario file that registers variables needs a line there. The rule still applies to role code.
- **Every scenario runs on one driver, `molecule-git-cgallagher`** (2.0.1; repo
  `git-cgallagher/ansible-collection-molecule`). `.config/molecule/config.yml` holds what they share
  (driver, galaxy dependency, collections path, verifier, test sequence), and Molecule merges it under
  each scenario from the role directory, so a `molecule.yml` is only platforms, inventory and any
  different `test_sequence`. Platforms pick a `kind`: `docker` (the default; molecule-plugins'
  key names) or `windows_vm` (the Windows DC). A key the kind doesn't know fails the run, so check
  new keys against the driver's README. Molecule loads every scenario in a role's `molecule/` dir,
  which is why a single driver matters: the old mixed drivers made `windows-dc` install
  molecule-plugins for a scenario it never ran.
- **lint, the Kea render and every Molecule job run in the ansible-runtime image** (2026-11-01),
  `ghcr.io/git-cgallagher/ansible-runtime:<X.Y.Z>-ci@sha256:…` in `ansible-test.yml`'s
  `RUNTIME_IMAGE`, through `.github/ci/runtime.sh`. The image pins ansible-core, the tools, the
  Molecule driver and the third-party collections (its repo's `DEPENDENCIES.md` lists them); these
  jobs install nothing. Bump the tag and digest together, to an ansible-runtime release whose
  `consumers` job passed against isc. The `-ci` image has no `git_cgallagher.isc`, so CI tests the
  checkout.
  - **`docker run`, not a `container:` job.** The wrapper mounts the checkout at the same path and
    uses the runner's network. `tests/kea_dhcp/validate.py` bind-mounts rendered files into
    `docker run`, and the Stork scenarios reach published ports on `127.0.0.1`: both break in a
    `container:` job (checkout at `/__w`, its own network). It also puts `TMPDIR` under the
    checkout (`.cache/tmp`), since files mounted into test containers must be on a path the host
    daemon sees, and marks the checkout `safe.directory` (the image runs as root).
  - **Still on `setup-molecule`:** `windows-dc.yml`, because its Windows VM needs KVM and QEMU on
    the runner itself. Since setup-molecule v0.5.0 (2026-11-02) its collections are copied out of
    the `RUNTIME_IMAGE` image (`collections-image`), never downloaded from Galaxy, and
    `requirements.yml` is only checked against them offline. A collection or version the image
    lacks fails the step: pin it in ansible-runtime first. Since v0.5.1 (2026-11-06) it takes
    QEMU's `.deb`s from the actions cache when it can, and an update or download too slow for its
    limit gets one more try without the first Ubuntu mirror (10 minutes of apt at most): westus2's
    Azure mirror sent them at 40 kB/s on 2026-11-05.
- **Some runners come up short of disk, and `/mnt` is no disk of its own.** On `ubuntu-latest`
  (2026-11), `/mnt` is a directory on the root filesystem: usually `/dev/root`, 145 GB with about
  85 GB free, but some runners come up with a 72 GB `/dev/mapper/cow-root` and 15.7 GB free
  (actions/runner-images#15238). There the driver refuses to create the DC ("/mnt/kea-lab has
  15.7 GB free; this run needs 20.0 GB") before it boots: the windows collection's `domain-lab`
  lost random jobs to it (git-cgallagher/ansible-collection-windows#62). `windows-dc.yml`'s first
  step, "Make room for the lab", is the same step as windows' `domain-lab.yml` (its PR #63) and the
  driver repo's `windows-lab.yml`: it measures `/mnt` and, under 30 GB, deletes preinstalled
  toolchains the lab never uses and moves the lab to `$HOME/kea-lab` through `$GITHUB_ENV`. Later
  steps read the path from `${{ env.MOLECULE_LAB_DIR }}` (or `$MOLECULE_LAB_DIR`), so never write
  `/mnt/kea-lab` into a step. "Show the lab's disk use" prints what the lab holds at the end: the
  5.6 GB box plus dc01's 1-2 GB disk. Measured 2026-11-05 (runner image 20261101.360.1): a
  `workflow_dispatch` run that first left the runner 15.7 GB free (run 42095388903) freed 25.2 GB
  in 91 s (Android SDK 11.0, .NET 5.7, GHCup 3.7, Swift 3.5, CodeQL 1.3; `/opt/ghc` is gone),
  moved the lab to `/home/runner/kea-lab` and passed, ending at 6.6 GB with 33 GB left. A normal
  run (42095295980) had 85.8 GB free, kept `/mnt/kea-lab` and ended at 7.6 GB. A real `cow-root`
  runner is provisioned differently (copy-on-write, going by the device name; unconfirmed), so
  read the step's log the first time a run lands on one.
- **Merge one PR at a time and wait for its release.** `release.yml` runs after the merge's CI, then
  tags and publishes that merge commit. If another PR merges first, GITHUB_TOKEN can't tag the older
  commit (its workflows differ from main's): `gh release create` fails with HTTP 403 "Resource not
  accessible by integration". Galaxy still gets the version, but the GitHub release is lost (1.3.1,
  2026-10-28). Wait for the release run to go green before the next merge.
- **The release gate counts only push runs on main.** A pull request's CI doesn't count. A PR head
  that came in by merge commit is on main, but its only runs are pull_request runs, so the gate
  refuses it; the merge commit's own push run is what counts (PR #34's head `31c0448` came in as
  `f28ffd7`). Manual runs publish main's head only, and a manual run started on any other branch
  fails at the gate. The Tuesday 13:00 UTC scheduled `ansible-test` run doesn't count either way:
  the gate's `if:` skips the release run it starts, and a red scheduled run blocks nothing. When a
  run finds a workflow holding a required check still running, the gate waits up to 30 minutes,
  then fails. A later release run publishes the commit: the one `ansible-test` starts when it ends
  green, or, when only `argument-specs` was late, the weekly or a manual one (next gotcha).
- **A red `argument-specs` on main blocks the release, and re-running it starts none.**
  `release.yml` starts only after `ansible-test`, so when `argument-specs` failed on a merge, that
  release run fails at the gate and nothing is published. For `f28ffd7` the gate says "required
  check 'argument specs (stable-2.21)' concluded failure" (its release run went ahead before the
  gate; 2.2.3 was already on Galaxy, so it published nothing). Re-running `argument-specs` green
  triggers no release run: the weekly run (Tue 14:00 UTC) or a manual one publishes main's head.
- **A new required check must run on push to main**, or every release fails at the gate with "is
  not a job in any push run". So no PR-only or manual-only workflow (`windows-dc.yml`) and no
  `paths:` filter for a workflow that holds a required check (`argument-specs.yml` says so too). A
  job that is skipped on push, as `version-bump` is, is fine. The gate reads today's rules, so add
  a check to the ruleset only once main's latest push run has that job; until the next merge,
  weekly and manual runs fail otherwise. A required check in a new workflow needs no change to
  `release.yml`: the gate finds the workflows through the commit's push runs.
- **Main's push runs are deleted after 90 days.** Since 2026-10-01 GitHub's Actions retention
  covers workflow runs and checks too, and 90 days is the most a public repository can keep (this
  one is set to 90). So about 90 days after the last merge, the weekly run's gate fails every week
  with "no push run on main" until something merges. Nothing is published, which is correct, but
  the run is red. Any merge to main gives the gate fresh runs.
- **A required check whose job was skipped on the push run counts as passing.** That is GitHub's
  own rule for required checks: a job skipped by its `if:` reports success. `version-bump` is
  skipped on push by design. So a merged change that skips required jobs on push passes the gate
  too. Like any merged change that weakens CI, catching it is code review's job, not the gate's.
- **While the gate waits, a third release trigger cancels the pending run.** A release run holds
  the `galaxy-release` concurrency group from start to finish, and the gate's wait (up to 30
  minutes, `--wait 1800`) makes that window longer. GitHub keeps one pending run per group (the
  default `queue: single`), so a third trigger in that window cancels the pending run and takes
  its place. Nothing wrong is published, and the next run heals it: the run that took its place,
  or the weekly one, publishes main's head.
- **CI-only PRs don't touch `README.md` or `CHANGELOG.md`.** Both ship in the tarball, so
  `version-bump` would demand a release for them (Releasing, step 1). The release gate went in that
  way: `.github/` and `AGENTS.md` only, no release.
- **Every tool version comes from `RUNTIME_IMAGE`** (ansible-runtime's shared dependency model,
  ansible-runtime#8, 2026-11-01). Jobs in the image use it directly; `windows-dc`, `argument-specs`
  (all but the ansible-core it varies) and `release.yml` read the image's
  `/usr/share/ansible-runtime/constraints.txt` from that line; the first two also copy the
  third-party collections out of the image, never from Galaxy (whose outage in 2026-12 failed
  `argument-specs`). No file here pins a version:
  `.github/ci/requirements.txt` and its Dependabot pip entry are gone. A
  new dependency is pinned in ansible-runtime first (its `consumers` job fails until then).
- **History: every CI `pip install` used `.github/ci/requirements.txt` as constraints** (2026-10-31,
  removed 2026-11-01 for the image's pins). It
  caps ansible-core to the sanity matrix's range (`>=2.18,<2.22`) and pins the tools. Before it,
  only the two Stork Molecule jobs carried the cap (inherited from the first Stork commit), so the
  other jobs would have moved to 2.22 the day it shipped. When a new minor ships, raise the cap and
  extend the sanity and argument-specs matrices in one PR; Dependabot bumps the tool pins monthly
  but ignores ansible-core. `release.yml` and `argument-specs.yml` install their own ansible-core.
- **ansible-core 2.22 masks every `no_log` value a role's spec validates, for the rest of the run**
  (learned 2026-12-03, fixed in 2.2.5). `ArgumentSpecValidator.validate()` registers each one as a
  secret (ansible/ansible#87457), and a role runs it when it starts. Masking (`$REDACTED$`) has no
  minimum length or word boundary, and it reaches task names, messages and the PLAY RECAP. 2.2.4's
  whole-dict `no_log` options made 2.22 hide host names, `memfile`, and every `20` (in `2026` too).
  2.21 and older masked nothing from the spec. Hence the argument-spec rule above. It's also why a
  secret's default should be empty: `stork_server_admin_bootstrap_password` defaults to `admin`, so
  2.22 still masks `admin` in every `stork_server` run (isc issue #40).
- **To hide a task's diff only sometimes, template `diff` to `false` or `omit`:**
  `diff: "{{ false if <secret> else omit }}"`. A keyword that templates to `omit` inherits the run's
  setting (`--diff` or a play's `diff: true`), per loop item, on 2.18 to 2.22. `diff: true` would
  force a diff without `--diff`, and `ansible_diff_mode` only reflects the command line. `no_log`
  would also hide the `kea -t` error in `validate:`.
- **GSS-TSIG / AD (learned 2026-10-28):**
  - The AD account's **UPN must equal Kea's client principal**: AD only issues TGTs to UPNs. `ktpass -mapuser` does it on Windows; Samba needs `ldbmodify` (`ldb-tools`). The symptom is `GSS_TSIG_NEW_KEY_SETUP_FAILED ... bad client credentials`, and `kinit -k -t <keytab> <principal>` gives a one-line diagnosis.
  - `client-keytab` alone is enough; no credentials cache is needed.
  - Samba's internal DNS rejects Kea's signed updates (`gssapi_check_packet ... NT_STATUS_ACCESS_DENIED`), and its response TSIG fails even for `nsupdate -g`. Samba with BIND9_DLZ couldn't decrypt AES-256 tickets (exportkeytab omits AES-256 for the DNS principal). So signed updates are tested against MIT KDC + BIND (`kea_dhcp_dns`), and AD/Kerberos against Samba (`kea_dhcp_msdns`).
  - **Microsoft DNS (real Windows Server 2022, learned 2026-10-28):**
    - Kea can't verify the GSS-TSIG signature on Microsoft DNS's error responses (`GSS_TSIG_VERIFY_FAILED ... Packet was replayed in wrong direction`, then `..._RESP_CORRUPT`). A first update for a new name works; one whose prerequisite fails doesn't. So the `ms-dns` preset uses `no-check-with-dhcid` (no prerequisites).
    - `win_powershell` reports `changed` unless the script sets `$Ansible.Changed = $false`, and in check mode it skips a script that doesn't declare `SupportsShouldProcess` (reporting `changed`). Since 2.2.0 only `ktpass` is a script: the account is `microsoft.ad.user` (`update_password: on_create` is mandatory, the default `always` would reset the password every run, bump the key version and invalidate Kea's keytab) and the zones are `ansible.windows.win_dns_zone` (lower-case `dynamic_update` and `replication`; the argument spec keeps `Secure`/`NonsecureAndSecure`/`Domain`). `microsoft.ad.user` needs `identity` or it only looks at `CN=<name>` under `path` (2.2.1). `win_dns_zone` sets `replication` on every existing AD zone: it converts a zone in another scope and fails on a file-backed one, hence `kea_dhcp_msdns_zone_replication`.
    - **A freshly promoted DC's domain zone reads `ReplicationScope: Legacy` for a minute or two** before it settles to `Domain`. In that window `Set-DnsServerPrimaryZone -ReplicationScope`, which `win_dns_zone` runs on every existing primary zone, fails with `Failed to reset the directory partition for zone` (WIN32 9901; dsccommunity/DnsServerDsc#51). The Windows scenario's `ad_forest_ready_test` waits for it; the first windows-dc run of 2.2.0 failed on exactly this.
    - `no_log` also censors the error. The ktpass task registers with `failed_when: false` and fails in a following assert that shows the PowerShell error with the password masked. The modules no_log the password themselves and fail normally.
    - The domain's password complexity rejects a password containing the account name (`kea`).
    - `kea_dhcp_msdns/molecule/windows` runs only on Linux with `/dev/kvm` (the GitHub runner), not on a Mac. It reaches the DC through QEMU user-mode port forwards on 127.0.0.1 (5985, 15353→53, 18088→88), so Kea's config uses `servers[].port` and `kdcs: ['127.0.0.1:18088']`.
  - Keytabs are binary: in Kubernetes they go through `slurp` into the Secret's `data`, never `stringData` or text lookups.
  - Presets live in `vars/dns/<integration>.yml` as one internal dict, `kea_dhcp__dns_preset`, so it never outranks `kea_dhcp_dns`.
- Test nodes: `debian:12` has no `pgrep` (install `procps`); AL2023 has no `setsid` (use Ansible async); `dig` segfaults under QEMU (query from a native node).
- Container mode validates configs with `<runtime> run --network host`: `kea -t` checks that the
  configured interfaces exist, so `--network none` fails ("interface 'eth0' doesn't exist").
- Never wrap a Jinja `{% for %}` that emits text across lines inside a YAML folded scalar (`>-`):
  more-indented lines keep their newline, which split the generated `docker run` command
  ("invalid reference format"). Build such strings with filters (zip/join/map), and avoid
  `regex_replace` backreferences there too (`\\1` lost its backslash).
- Container mode tests need a NATIVE-arch test node: dockerd (Go) crashes under QEMU, so the
  `kea_dhcp_container` node is built from its Dockerfile for the host's own architecture, and the
  amd64 Kea images run inside it through binfmt (`kea_dhcp_container_platform: linux/amd64`).
- **Amazon Linux 2023 on x86-64 is the owner's primary platform (2026-10-28).** Test it first and keep its
  Molecule jobs (`kea-al2023`, `kea-al2023-min`, `kea_dhcp_ha3`, `kea_dhcp_container`, from 1.5.0 `kea_dhcp_dns`, `kea_dhcp_msdns`, and from 2.1.0 `molecule bind9 (bind9-al2023)`) required in
  the `main protection` ruleset. EL packages name the Kea user `kea` (Debian: `_kea`).
- Amazon Linux 2023: ISC's `amzn/2023` repos exist but are EMPTY (168-byte primary index), and AL2023
  ships no kea/log4cplus. The role maps AL2023 to ISC's `el/9` repo plus an EPEL 9 repo restricted to
  `log4cplus*` (`epel-release` needs `redhat-release`, which AL2023 lacks). AL2023 minimal's `dnf` is
  `microdnf`: the bootstrap runs `microdnf swap microdnf-dnf dnf` first.
- ISC EL RPMs need `log4cplus` from EPEL — without it dnf depsolve fails (caught by Molecule
  on Rocky 9). The role installs `epel-release` unless `kea_dhcp_epel_manage: false`.
- A peer's partner URL must be an IP. A `--limit` run once rendered `http://th2:8001/` because
  the partner wasn't in the play; addresses now resolve centrally
  (`templates/config/ha_peer_addresses.json.j2`) and the build asserts they are IPs.
- Kea 3.2 rejects an HTTP API with neither TLS nor auth, and a clear-text `user` — always use
  `user-file` + `password-file` (fine on 2.6/3.0/3.2). `-t` catches this; the role asserts first.
- Non-MT HA: server `multi-threading` must also be off (else HA sticks in WAITING), and peers
  need `basic-auth-*` when the API has auth (else `Unauthorized`). Both verified live on 2.6.5.
- 2.6 in k8s: shared `/var/run/kea` emptyDir survives container restarts → stale "PID 1" file →
  `DHCP4_ALREADY_RUNNING`. Pods set `KEA_PIDFILE_DIR=/tmp`.
- Docker Desktop on Apple silicon can silently lose its amd64 emulator (every amd64 image then
  fails with `exec format error`, which makes all `kea -t` checks fail at once). Re-register it
  with `docker run --privileged --rm tonistiigi/binfmt --install amd64` (resets on Docker restart).
- Molecule on Apple silicon: a locally cached arm64 tag (e.g. `alpine:3.22`) blocks creating the
  amd64 container — `docker pull --platform linux/amd64 <image>` first.

- Galaxy's role importer takes `galaxy_info.namespace` **verbatim** as the legacy namespace
  (`overriding namespace name via metadata`). It must be exactly `git-cgallagher`; `cgallagher`
  and `git_cgallagher` fail with "legacy namespace … does not exist". Lint accepts the hyphen.

### bind9

- The distros put BIND in different places, and AppArmor (Debian/Ubuntu) or SELinux (EL) only lets
  `named` write in some of them. Zones that take updates live in `/var/lib/bind`,
  `/var/named/dynamic` or `/var/bind/dyn` (`vars/os/<family>.yml`, each path checked in a container,
  2026-11-01). Containers have no AppArmor or SELinux, so Molecule can't catch a dynamic zone placed
  elsewhere; on a real host its journal writes would be denied.
- The role writes primary zone files only when missing (`force: false`): once BIND has journalled
  dynamic updates, rewriting the file would lose them or clash with the journal.
- EL's `named.service` sets `KRB5_KTNAME=/etc/named.keytab`, so the role uses that path for the
  GSS-TSIG keytab there.
- Alpine's init script is in `bind-openrc`, not `bind`; it reads `/etc/bind/named.conf` and the
  pid file from the config.
- Docker Desktop on the dev Mac quit while five amd64 containers were installing BIND in parallel
  under emulation (2026-11-01; the cause isn't confirmed). Run local Molecule platforms one at a time.

### Stork roles

- **RPM PostgreSQL: allow `::1` as well as `127.0.0.1`.** The server's Go
  resolver dials `localhost` as `::1` when `/etc/hosts` has that entry, and
  the stock `pg_hba.conf` answers `::1` with `ident`. Only `127.0.0.1` was
  allowed until 1.4.1, so the server never started on AL2023 (seen there; EL
  hosts have the same `::1 localhost` entry, unconfirmed).
  The Molecule server ran on Ubuntu and hid it; `stork_container` puts it on
  AL2023.
- **Amazon Linux 2023 has no podman**, only Docker (`dnf install docker`).
  Neither role installs a runtime. `runtime: auto` picks Docker there.
- **The agent runs next to Kea and identifies it by running `kea-dhcp4 -v`
  from its own filesystem.** In container and Kubernetes modes its image must
  bundle Kea's binaries; `docker/Dockerfile.stork-agent` does, with file caps
  stripped. With Kea in a container, a packaged agent on the host can't see
  Kea's binary.
- **Never put `STORK_AGENT_SERVER_URL` in agent.env.** The agent re-registers
  on every start and dies on a wildcard host. Registration is explicit;
  `/var/lib/stork-agent/root-cert.pem` is the idempotency marker.
- **Stork reads Kea API credentials from Kea's config**, preferring a
  `stork…` user. `user-file` + `password-file` work (verified with Kea 3.2.1).
  The agent needs Kea's group to read them.
- **The agent opens EVERY client's credential files**, not just the
  `stork…` client's. One missing file (for example `ha.user` absent from the
  sidecar) means "Failed to detect Kea daemon(s) … cannot read client
  credentials". That's why `kea_dhcp_k8s_extra_containers_mount_config`
  copies all of Kea's config mounts into sidecars.
- **Stork keys machines on (address, port).**
  - Re-registering at the same address reuses the entry, even with fresh
    agent state.
  - A new address (`$(POD_IP)` after a pod restart) leaves a stale entry
    that Stork keeps polling.
  - Use a stable address: the `<instance>-ha` Service in service mode; host
    mode is already stable.
- **Slow registration produces duplicate-key 500s.** When the server answers
  slowly (seen while it was still timing out against dead pods), `register`
  retries, and the retries collide with the row the first request created:
  `Cannot store machine … duplicate key`. The sidecar exits and the kubelet
  restarts it. Diagnose it from the server log; the line must not be cut at
  400 characters, because the DB error comes after the struct dump.
- **`stork_server` has secure defaults since 2.0.0** (PR #15): it fails
  at the input check unless `stork_server_admin_password` is set (and differs
  from the bootstrap `admin`), and Kubernetes mode also needs
  `stork_server_k8s_api_url` so the rotation can't be skipped silently. The
  k8s password change verifies the API's certificate
  (`stork_server_k8s_api_validate_certs`, `stork_server_k8s_api_ca_path`).
  Every scenario, example and live test that deploys the server must set a
  password; `stork_server_allow_bootstrap_admin: true` is the explicit opt-out
  (manual rotation or OIDC), not a test shortcut.
- **Stork's admin password policy** (2.6 default): 12+ characters, upper and
  lower case, a digit and a special character or space. `stork_server`
  reports Stork's message when it refuses one. Never reuse a test password
  that doesn't meet it.
- **ISC's Kea images are amd64-only**, and `kea_dhcp` pins pods to
  `kubernetes.io/arch: amd64`. On an arm64 test node, set
  `kea_dhcp_k8s_node_selector: {}` and install binfmt emulation first.
- **Login is `POST /api/sessions`**, not `/api/users/login`.
- **RPM versions are `2.6.0.<build>`**, so pin with globs.
- **Never pin Stork below 2.6.1 (2.4.3 on the 2.4 line)**: CVE-2026-112196 leaks data without a
  login. The pin is repeated in the examples, READMEs, Dockerfile comments and both Stork Molecule
  scenarios; grep for the old version when you bump it.
- **AL2023:** use the EL9 repo, and install `shadow-utils` in an earlier
  transaction.
- **Alpine:** name each apk key `<repo>@isc-<KEYID>.rsa.pub`.
- **Podman prints "Writing manifest" even when nothing changed**, so compare
  image IDs to detect a real pull.
- Dynamic `include_tasks` don't inherit block keywords such as
  `delegate_to`; pass them with `apply:`.

## TODO / follow-ups

- Re-run the manual `windows-dc` workflow after changes to `kea_dhcp_msdns`, the `ms-dns` preset or the DDNS templates; `gh run list --workflow windows-dc.yml --repo git-cgallagher/ansible-collection-isc` shows when it last passed. It's untested on Windows Server 2025 and on a real multi-DC domain.
- Automate the Stork sidecar live test, which was done by hand in 1.4.0 (see
  `docs/testing.md`). It needs a k3s or kind job with amd64 Kea images, so an
  amd64 CI runner.
- Test the sidecar with Kea in host network mode and with Kea 3.2.
- Stable agent address for service mode **without** HA: there is no per-peer
  Service to reuse.
- Run the Stork agent's container mode under podman (`stork_container` covers
  Docker on AL2023). Nested podman
  can't exec on the dev Mac.
- Publish the Stork images (GHCR) so container and Kubernetes users don't have
  to build them.
- `kea-admin` schema management is untested against a live MySQL/PostgreSQL.
- Molecule cannot start services (no init in containers): `kea_dhcp_ha3` starts kea-dhcp4 directly, but starting Kea through systemd/OpenRC is still untested in CI.
- `bind9`: replace the hand-written BIND setup in `roles/kea_dhcp/molecule/dns/prepare.yml` with the
  role, so its GSS-TSIG keytab path is tested end to end (today only TSIG updates are).
- `bind9`: Stork monitoring. Check how the Stork agent finds BIND (process, rndc key, statistics
  channel) before adding anything for it.
- `bind9`: not yet supported: DNSSEC signing, catalog zones, views, ISC's own packages, container and
  Kubernetes modes. Starting `named` through systemd/OpenRC is untested in CI (as for Kea).
- Possible addition: reuse `stork_repository` for Kea's Cloudsmith repos.
