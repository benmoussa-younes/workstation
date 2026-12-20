# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 0.9.x | yes |
| older | no |

Only the current `0.9.x` release is supported; a later release replaces it.
Debian 13 (trixie) and Debian 14 (forky) amd64 are the supported bases; the
site declares which suite each machine runs in `identity_debian_suite`, and the
play refuses a machine whose release marker names another suite.

Security fixes are considered on a **best-effort** basis for the current 0.9.x
tree. There is no long-term support branch, support contract, response-time
guarantee or warranty, express or implied. The product is distributed under
**AGPL-3.0-or-later**, the documentation under **CC-BY-SA-4.0** and the
branding visuals and Plymouth theme under **GPL-2.0-or-later**, without
warranty, as stated in
[`LICENSE`](LICENSE), `LICENSES/` and `NOTICE`.

## Reporting a vulnerability

Issues and discussions are disabled on this repository: a vulnerability is never
reported in public. Report it privately to:

**younes.benmoussa@bit-crafts.com**

Include:

- the product version (`cat VERSION`);
- the role and task, or the file and line;
- the affected Debian release;
- a reproduction, if it is safe to share;
- the impact you believe it has.

Reports are read on a best-effort basis; there is no response-time guarantee.
When a fix is agreed, the disclosure date is agreed with the reporter. If you
need an encrypted channel, ask for one in the first message.

## Scope

In scope:

- the roles in `roles/`, the playbooks, the collection archive and the
  repository tooling;
- the declared firewall, SSH, account-group and cryptographic policy;
- the vault and secret-handling paths;
- a defect that makes a correct machine fail or a converge unsafe.

Out of scope:

- the services a site adds;
- the site's network, hardware, DNS, NTP or Debian mirror;
- a host that is not Debian 13 (trixie) or Debian 14 (forky) amd64;
- a site inventory or vault that was edited outside the documented workflow.

## What the product does not do

- It does not create the human account or an SSH key, and it grants no sudo
  command; its `/etc/sudoers.d/10-workstation` drop-in only sets
  `Defaults timestamp_timeout=5`.
- It does not send telemetry.
- It does not reboot a machine silently: a reboot happens only when the site
  sets `workstation_reboot_after: true`, declares `network_boot_address` and
  the link change waits for a boot (`network_effective_apply` is `boot` or
  `boot_pending`).
- It does not store a secret outside the site vault and the root-only files the
  roles create.
- It does not install a Flatpak by default.
- It does not relay mail: Exim is configured for local delivery only on
  loopback, with reports addressed to local root or the validated local alias.

## Hardening baseline

The product declares:

- `nftables` input default-deny, with SSH restricted to the declared sources;
- sshd hardened, with a declared password and lockout policy;
- sysctl, module, auditd and resource-limit hardening;
- NetworkManager owning the link, with the Wi-Fi keyfile root-only;
- local-only Exim mail, fail2ban over the product firewall, and a scoped AIDE
  integrity check with local-root change and error mail;
- pinned default released apps installed only from their GitHub release assets
  with `SHA256SUMS` verification;
- a Wayland-only session, with Greetings as the login manager in
  `/etc/benmoussa/greetings/config.json`.

The exact values are in `roles/*/defaults/main.yml`, each role's
`meta/argument_specs.yml` and `roles/README.md`.
