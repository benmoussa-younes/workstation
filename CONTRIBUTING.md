# Contributing

Workstation Edition is a set of Ansible roles that turn a Debian 13 (trixie)
or Debian 14 (forky) amd64 machine into a GNOME desktop on Wayland. A change is accepted when it
keeps that promise and passes the gate.

## Before you write

- Read `roles/README.md`: one role per concern, one catalog entry per role.
- Keep the invariants: no account creation, NetworkManager owns the link,
  Wayland only, no site data, idempotence. `AGENTS.md` states the conventions;
  `roles/README.md` the contracts.
- The human account is the site's. The product adds its desktop groups, its
  locale and the declared applications.

## External contributions

External contributions are **not accepted at this time**. Workstation Edition is
maintained by the owner; unsolicited pull requests and patches may be closed
without review. Issues and discussions are disabled on the repository, so there
is no public defect tracker. This policy does not limit the rights the licences
grant you: the source is free software, and you may fork it and modify it under
the licence terms.

## Support and warranty

No support, service level or warranty is provided, express or implied. The
product is distributed under **AGPL-3.0-or-later**, the documentation under
**CC-BY-SA-4.0**, the default visuals, Plymouth images included, under
**LicenseRef-Proprietary** and the Plymouth theme script and manifest under
**GPL-2.0-or-later**, without warranty, as stated in
[`LICENSE`](LICENSE), `LICENSES/` and `NOTICE`. You are responsible for your
deployment and for complying with the licences when you redistribute or modify
the code.

## What a change must carry

1. **A reason that survives a reboot.** A value is declared because the
   machine must have it, not because a blog post did. A measurement names the
   date and the command.
2. **A read-back.** A role that writes a value asserts the running system took
   it. Writing a file is not proof.
3. **No site data.** No address, host name, domain, SSID, secret or customer
   name. The example inventory carries documentation values only.
4. **A second run that changes nothing.** Idempotence is a gate, not a goal.
5. **A console proof for the graphical layer.** GDM, GRUB and Plymouth are not
   proved by `--check`.

## Build and test

Run from the repository root; a change is not done until it passes:

```sh
ansible-lint
yamllint -c .yamllint roles playbooks inventories
reuse lint
ansible-playbook -i localhost, -c local playbooks/site.yml --syntax-check
scripts check --deny-warnings tools/scripts/binaries/gate.scs
scripts format --check tools/scripts/binaries/gate.scs
mkdir -p dist
ansible-galaxy collection build --output-path dist
scripts run tools/scripts/binaries/gate.scs self
```

The CI additionally runs `ansible-test sanity` with the collection path and the
same `scripts check`/`format` on all three binaries and every module.

The gate takes `all` (default), one of the contract's check names, or `self`;
`--list` prints the check names and `--help` the usage. It writes the PASS and
FAIL lines to `$TMPDIR/opencode/workstation/logs/gate.log` (`--log <path>`
overrides it) and prints one verdict line. `self` proves that every mandatory
check ran and that the executed count matches the contract.

The CI's ansible-lint floor is 26.11.0, the version it pins:
`meta/runtime.yml` declares `requires_ansible: >=2.19.0,<2.23.0`, the range CI
tests (2.19–2.22); older linters report an unknown version as
`meta-runtime[unsupported-version]`, so the whole-repository `ansible-lint` is
the check.

The gate's `archive` check inspects the shell-built `dist/` tarball: the
required files, the forbidden paths and the version and identity strings. The CI
builds the tarball before the gate and refuses one that still carries
`roles/coding_agents/`. The playbook syntax, `ansible-lint`, `yamllint`,
`reuse lint`, `ansible-test sanity` and the `scripts check`/`format` routes run
in the CI shell; scripts 0.7.1 refuses a Python shebang target, so the gate
itself runs only binaries and `.scs` programs.

A change that touches the link, GDM, GRUB, Plymouth or the account groups is
**not** proven by `--check`. Say what was measured, on which machine, and keep a
console path.

## Commits

- One branch per task, `work/<slug>`.
- English, imperative subject; the body says **why**, not what the diff shows.
- One concern per commit.
- Do not commit an artifact (`dist/`, `artifacts/`), a vault or a site
  inventory.

## Licence of a contribution

The product is `AGPL-3.0-or-later`; the documentation is `CC-BY-SA-4.0`; the
default visuals, Plymouth images included, are `LicenseRef-Proprietary`; the
Plymouth theme script and manifest are `GPL-2.0-or-later`. By sending a change
you agree that it is distributed under those terms.

## Reporting a vulnerability

Do not open a public issue. Follow `SECURITY.md`.
