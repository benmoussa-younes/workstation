# Workstation Edition

Ansible roles that turn a Debian 13 (trixie) or Debian 14 (forky) amd64 machine into a GNOME desktop on Wayland.

## Why

- A GNOME desktop on Wayland from Debian's own packages: the shell, Greetings as the login manager, PipeWire, the fonts and the declared applications, including LibreOffice's GTK backends and workstation language pack.
- Default released apps installed from their pinned GitHub release assets with `SHA256SUMS` verification: scripts, identity, vpn-manager, mailbell, diagnostics and greetings.
- NetworkManager owns the wired or Wi-Fi link, with a static address you declare, a resolver with an upstream, and a Wi-Fi key derived from the passphrase.
- An identity and boot experience: the product name in os-release and on the login banner, the clean wave wallpapers, Greetings' login branding, the GRUB menu and a Plymouth theme with the centred product mark that also asks for the LUKS passphrase.
- Developer tools on demand: the .NET 10 SDK via `developer_dotnet_enabled`, VSCodium and the rest via `developer_tools`.
- A security baseline: nftables input default-deny with SSH restricted to your sources, hardened sshd and SSH client, a password and lockout policy, kernel and audit hardening, fail2ban, local-only Exim mail, a scoped AIDE integrity check, and hibernation disabled by default.
- No tray and no shell extension by decision: an application must work without a tray.
- One role per concern, each with its `meta/argument_specs.yml` contract; shipped as the collection `benmoussa.workstation`.

## Get started

Prerequisites:

- A Debian 13 (trixie, `stable`) or Debian 14 (forky, `testing`) amd64 target with SSH access.
- `ansible-core` 2.19 or later, before 2.23; a forky target needs 2.20 or later.
- An existing human account named by `workstation_user`; the product does not create it.
- A privilege-escalation password (`--ask-become-pass`); the human account's public key already in `authorized_keys`.
- Network access to `packages.mozilla.org`, GitHub release downloads for the default apps, plus the vendor hosts for the selected developer tools.

Verify the checksums and install the collection tarball:

```sh
sha256sum -c SHA256SUMS
ansible-galaxy collection install benmoussa-workstation-*.tar.gz -p ./collections
```

Create the site inventory from the source archive's `inventories/example/`, or write a minimal inventory setting `ansible_host`, `ansible_user`, `workstation_user`, `identity_product`, `identity_debian_suite`, `workstation_desktop_groups`, `workstation_locale`, `developer_tools`, `keyboard_layout`, `time_timezone` and `security_ssh_sources`. Then run the playbook twice:

```sh
ansible-playbook -i inventories/acme/hosts.yml benmoussa.workstation.site \
  --limit workstation --ask-become-pass
ansible-playbook -i inventories/acme/hosts.yml benmoussa.workstation.site \
  --limit workstation --ask-become-pass
```

The site may also import `benmoussa.workstation.site` from its own playbook. The play's host is `{{ target | default('all') }}`, so pass `--limit` or `-e target=<pattern>`. The first converge retires GDM and starts Greetings; run it over SSH, never from the session it may replace, and keep the console within reach. `--check --diff` is a forecast, not proof.

## Help

- Security policy: [SECURITY.md](SECURITY.md)
- Licence: [LICENSE](LICENSE) (`AGPL-3.0-or-later`; documentation `CC-BY-SA-4.0`; visuals and Plymouth theme `GPL-2.0-or-later`)
- Changes: [CHANGELOG.md](CHANGELOG.md)

## Contributing

- Fork-only: external contributions are not accepted; unsolicited pull requests and patches may be closed without review. Forks are welcome under the licence.
- Workflow: [CONTRIBUTING.md](CONTRIBUTING.md).
- Security reports: [SECURITY.md](SECURITY.md), never a public issue.

## Maintainers

- Younes BENMOUSSA; maintained as is by one author with no support contract, service level or warranty beyond the licence.
