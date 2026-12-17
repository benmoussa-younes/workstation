# AGENTS.md — Workstation

Ansible roles that turn a freshly installed Debian 13 (trixie) or Debian 14
(forky) amd64 machine into a GNOME desktop on Wayland, shipped as the collection
`benmoussa.workstation`. A change is accepted when it keeps that promise, keeps
the role contracts true and passes the gate.

Gate profile: workstation (tree, secrets, roles, archive, reuse, shellcheck, self).
The profile is this project's own: Scripts 0.7.1 parses a Python shebang target
as a `.scs` program and fails, so the `scripts` profile's check/format/tests
routes and the ansible checks run in the CI shell, not the gate.

## Build and test

```sh
ansible-lint
yamllint -c .yamllint roles playbooks inventories
reuse lint
ansible-playbook -i localhost, -c local playbooks/site.yml --syntax-check
scripts check --deny-warnings tools/scripts/binaries/gate.scs
scripts format --check tools/scripts/binaries/gate.scs
mkdir -p dist
ansible-galaxy collection build --output-path dist
scripts run tools/scripts/binaries/gate.scs self      # one VERDICT line, exit 0/1
```

The CI additionally runs `ansible-test sanity` with the collection path and the
same `scripts check`/`format` on all three binaries and every module.

The gate takes `all` (default), one of the contract's check names, or `self`;
`--list` prints the check names and `--help` the usage. It writes the PASS and
FAIL lines to `${TMPDIR:-/tmp}/opencode/workstation/logs/gate.log`
(`--log <path>` overrides it) and prints one verdict line. `self` proves that
every mandatory check ran and that the executed count matches the contract.

The gate runs the `.scs` set: the tree, the secret shapes, the role contracts
(the SSH keyring and the askpass removal, the agent cache, the kept client
drop-ins, the audit handler order, the GRUB title, the Git role, the play
wiring), the version and identity strings, the archive content and exclusion
lists over the shell-built tarball, the licence texts and shellcheck when the
tree ships a shell file. It does not change tracked files. Scripts 0.7.1
parses a Python shebang target as `.scs` and fails, so the playbook and
inventory syntax, `ansible-lint`, `yamllint`, `reuse lint`, `ansible-test
sanity` and the collection build are CI shell steps; a red check blocks the
merge. The archive is built with `ansible-galaxy collection build` in the
shell, never by a `.scs` program.

The `scripts` profile's `check`, `format` and `tests` routes and the ansible
checks are CI steps; the owner accepted that 0.7.1 cut. `gate self` proves the
contract named in `contract.scs` and the exact `Gate profile:` line above.

## Layout

- `galaxy.yml` and `meta/runtime.yml` are the collection metadata;
- `roles/` holds one role per concern, each with its `defaults/`, `tasks/` and
  `meta/argument_specs.yml`, plus `handlers/` and `templates/` where the role
  needs them;
- `playbooks/site.yml` is the entry point; its host is
  `{{ target | default('all') }}`, so a site passes `--limit` or `-e target=...`
  to narrow the run;
- `inventories/example/` documents the site variables with documentation values
  (TEST-NET-1 addresses and a public NTP pool);
- `PRESENTATION.md` is the product presentation;
- `assets/` holds the visuals, `tools/` the gate and the release scripts;
- `tests/` holds the `ansible-test sanity` ignore lists;
- `.github/` holds the CI and release workflows.

## Conventions

- Only `ansible.builtin` is used; `requirements.yml` declares no collection.
- Role task files, defaults and playbooks carry no explanatory comment: the
  task names, the variable names and `meta/argument_specs.yml` describe the
  behaviour, and the measured why lives in the commit body and the role catalog.
  A template or a generated `content:` file may carry its `Managed by Ansible`
  and SPDX header plus the rationale and measurement that belong to the rendered
  file; a linter exception is an inline `# noqa`; the rendered file is not
  tracked.
- A role keeps its `meta/argument_specs.yml` contract and its idempotence.
- A role reads its own change back: writing a file is not proof.
- No site data in a role: an address, a host name, an SSID, a secret or a
  customer name belongs in the site inventory and its vault.
- The graphical layer is proved at the console: GDM, GRUB and Plymouth are not
  proved by `--check`.

## Repository facts

- The collection is `benmoussa.workstation`, version `0.8.2`.
- The product code is `AGPL-3.0-or-later`; the documentation is
  `CC-BY-SA-4.0`; the branding visuals and the Plymouth theme are
  `GPL-2.0-or-later`.
- A release is a signed tag `v<version>` and three assets: the collection
  tarball, the source tarball and `SHA256SUMS` (a local `--sign` run also writes
  `SHA256SUMS.asc`). Build the collection into `dist/` with
  `ansible-galaxy collection build --output-path dist` before `release.scs`;
  the script never launches the Python tool.
- `roles/README.md` is the role catalog; the README is the product's face.
- Issues and discussions are disabled: the pull request is the review surface,
  and the task board lives outside the repository.

## Commits and releases

- One branch per task, `work/<slug>`; one concern per commit; English,
  imperative subject; the body says why.
- Delegated under the skill gates: branch push, auto-merge after a fresh review bound to the head sha with all checks green, signed-tag release and pending-deployment approval per `OWNER.md`; any missing precondition stops for the owner.
- Commits and tags are GPG-signed. CI runs the gate on every pull request; a red
  gate blocks the merge. A release is the maintainer's decision: pushing a
  signed `v<version>` tag triggers the release workflow.

## Security

- No secret in a tracked file, a command line or a log; the site owns its
  inventory and vault.
- A vulnerability report is private: follow `SECURITY.md`, never a public issue.

## Maintenance

- Keep `VERSION`, `galaxy.yml`, `roles/identity/defaults/main.yml`,
  `SECURITY.md` and `CHANGELOG.md` on the same version; `README.md` carries no
  release version.
- A change that touches the link, GDM, GRUB, Plymouth or the account groups
  names what was measured, on which machine, and keeps a console path.
