# AGENTS.md — Workstation

Ansible roles that turn a freshly installed Debian 13 (trixie) or Debian 14
(forky) amd64 machine into a GNOME desktop on Wayland, shipped as the collection
`benmoussa.workstation`. A change is accepted when it keeps that promise, keeps
the role contracts true and passes the gate.

Gate profile: ansible. The `gate` skill names the profile's mandatory checks.

## Build and test

```sh
ansible-lint playbooks roles
yamllint -c .yamllint roles playbooks inventories
reuse lint
scripts check tools/scripts/binaries/gate.scs
scripts run tools/scripts/binaries/gate.scs      # one VERDICT line, exit 0/1
```

The gate takes `all` (default), one of the contract's check names, or `self`;
`--list` prints the check names and `--help` the usage. It writes the PASS and
FAIL lines to `$TMPDIR/opencode/workstation/logs/gate.log` (`--log <path>`
overrides it) and prints one verdict line. `self` proves that every mandatory
check ran and that the executed count matches the contract.

The gate is the repository's single local entry point: the tree, the secret
shapes, the playbook and inventory syntax, `ansible-lint` with its pinned
floor, `yamllint`, the role contracts (the SSH askpass packages, the agent
cache, the kept client drop-ins, the audit handler order, the GRUB title, the
Git role, the play wiring), the galaxy archive with the release version and
identity, `reuse` with the licence texts, and shellcheck when the tree ships a
shell file. It does not change tracked files. CI adds `ansible-test sanity
--python 3.13` and a whole-repository `ansible-lint`; a red check blocks the
merge.

## Layout

- `galaxy.yml` and `meta/runtime.yml` are the collection metadata;
- `roles/` holds one role per concern, each with its `defaults/`, `tasks/`,
  `handlers/`, `templates/` and `meta/argument_specs.yml`;
- `playbooks/site.yml` is the entry point; its host is `{{ target }}` so a
  consumer's inventory is never run by accident;
- `inventories/example/` documents the site variables with TEST-NET-1 values;
- `assets/` holds the visuals, `tools/` the gate and the release scripts.

## Conventions

- Only `ansible.builtin` is used; `requirements.yml` declares no collection.
- The roles and playbooks carry no prose comments: the task names, the variable
  names and `meta/argument_specs.yml` describe the behaviour, and the measured
  why lives in the commit body and the role catalog. The only comments left are
  linter directives (`# noqa`) and the comments in a generated file, whether a
  `content:` block or a `roles/*/templates/*.j2` header: they are shipped
  configuration, not repository prose.
- A role keeps its `meta/argument_specs.yml` contract and its idempotence.
- A role reads its own change back: writing a file is not proof.
- No site data in a role: an address, a host name, an SSID, a secret or a
  customer name belongs in the site inventory and its vault.
- The graphical layer is proved at the console: GDM, GRUB and Plymouth are not
  proved by `--check`.

## Repository facts

- The collection is `benmoussa.workstation`, version `0.6.0`.
- The product code is `AGPL-3.0-or-later`; the documentation is
  `CC-BY-SA-4.0`; the Plymouth theme is `GPL-2.0-or-later`.
- A release is a signed tag `v<version>` and three assets: the collection
  tarball, the source tarball and `SHA256SUMS` (a local `--sign` run also writes
  `SHA256SUMS.asc`).
- `roles/README.md` is the role catalog; the README is the product's face.
- Issues and discussions are disabled: the pull request is the review surface,
  and the task board lives outside the repository.

## Commits and releases

- One branch per task, `work/<slug>`; one concern per commit; English,
  imperative subject; the body says why.
- Commits and tags are GPG-signed. CI runs the gate on every pull request; a red
  gate blocks the merge. A release is the maintainer's decision.

## Security

- No secret in a tracked file, a command line or a log; the site owns its
  inventory and vault.
- A vulnerability report is private: follow `SECURITY.md`, never a public issue.

## Maintenance

- Keep `VERSION`, `galaxy.yml`, `roles/identity/defaults/main.yml`,
  `README.md` and `CHANGELOG.md` on the same version.
- A change that touches the link, GDM, GRUB, Plymouth or the account groups
  names what was measured, on which machine, and keeps a console path.
