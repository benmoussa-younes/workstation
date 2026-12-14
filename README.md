# Workstation Edition

[![Release](https://img.shields.io/badge/release-0.8.0-blue)](https://github.com/benmoussa-younes/workstation/releases/tag/v0.8.0)
[![Licence](https://img.shields.io/badge/licence-AGPL--3.0--or--later-blue)](LICENSE)
[![CI](https://github.com/benmoussa-younes/workstation/actions/workflows/ci.yml/badge.svg)](https://github.com/benmoussa-younes/workstation/actions/workflows/ci.yml)
[![CIS Debian 13 L1](https://img.shields.io/badge/CIS_Debian_13_L1-99.99%25-brightgreen)](#compliance)
[![ANSSI-BP-028 enhanced](https://img.shields.io/badge/ANSSI--BP--028_enhanced-100%25-brightgreen)](#compliance)
[![OpenSCAP true positives](https://img.shields.io/badge/OpenSCAP_true_positives-0-brightgreen)](#compliance)
[![debsecan pending CVEs](https://img.shields.io/badge/debsecan_pending_CVEs-0-brightgreen)](#compliance)
[![Lynis score](https://img.shields.io/badge/Lynis-80%E2%80%9385%2F100-yellowgreen)](#compliance)
[![auditd and AppArmor](https://img.shields.io/badge/auditd_AppArmor-immutable_active-brightgreen)](#compliance)

Ansible roles that turn a **Debian 13 (trixie) or Debian 14 (forky) amd64**
machine into a GNOME desktop on Wayland — the session, the link, the identity,
the boot splash and the declared applications — shipped as the collection
`benmoussa.workstation`.

![The Workstation Edition desktop](assets/screenshots/desktop.png)

`Workstation Edition` is the desktop counterpart of `benmoussa.server`. The
product owns the desktop machine; it does **not** create the human account: the
installer or the site creates it, and the product adds its desktop groups and its
locale. GNOME on Wayland is the only desktop it ships.

## The project

Workstation Edition is for the operator who already runs Debian and Ansible
and wants the desktop machine owned by a declared collection instead of a
hand-built one: the human account stays the site's, and the product adds the
session, the link, the identity, the boot experience, the applications and a
measured security baseline.

What makes it different:

- **Debian 13 (trixie) or Debian 14 (forky) only**, amd64, GNOME on Wayland —
  the only desktop it ships.
- **One role per concern**, each with a machine-readable contract
  (`meta/argument_specs.yml`) and a single entry in
  [`roles/README.md`](roles/README.md).
- **Provable by construction**: every role reads its own change back, and a
  second converge must print `changed=0`.
- **A measured baseline**: the CIS Debian 13 L1 / ANSSI-BP-028 figures in
  [Compliance](#compliance) come from a read-only audit of the production
  machines running this product, not from the roles' own assertions.
- **A layered licence**: the code is `AGPL-3.0-or-later`, the documentation
  `CC-BY-SA-4.0`, the default visuals `LicenseRef-Proprietary`, the Plymouth
  theme script and manifest `GPL-2.0-or-later` (see [Licence](#licence)).

The full product presentation is in [`PRESENTATION.md`](PRESENTATION.md).

## What it does

- **A GNOME desktop on Wayland**, from Debian's own packages: the shell, GDM,
  PipeWire, the fonts and the declared applications. One desktop, no edition to
  choose.
- **One owner for the link**: NetworkManager carries the wired or Wi-Fi link,
  with a static address you declare, a resolver that always has an upstream, and
  a Wi-Fi key stored derived from the passphrase, never in clear.
- **An identity and a boot experience**: the product's name in os-release and on
  the login banner, the Verdant Signal wallpaper, GDM's logo, the GRUB menu — with its
  product title (`hardening_grub_title`) — and a Plymouth theme that also asks
  for the LUKS passphrase.
- **A declared application set**: Ptyxis, Firefox from Mozilla, LibreOffice,
  Evolution, GIMP, Inkscape, Secrets, Seahorse (Passwords and Keys), GNOME
  Music, VLC as the default media handler, EOG as the image viewer, Foliate and
  GNOME Logs — plus six folders in the application grid.
- **No tray, no extension, by decision**: GNOME Shell has no
  StatusNotifier/AppIndicator host of its own, so the product ships no extension,
  no extension switcher and no Tweaks; apt pins the switcher and Tweaks
  uninstallable. An application must work without a tray: closing it quits.
- **Developer tools on demand**: the `scripts` interpreter from its public
  release, the .NET 10 SDK through `developer_dotnet_enabled`, VSCodium and the
  rest through `developer_tools`. A coding agent is the user's: install the
  OpenCode CLI and desktop yourself.
- **A security baseline**: nftables input default-deny with SSH restricted to
  your sources, a hardened sshd (no compression) and SSH client — with the GCR
  session agent and its unlock dialog, an opt-in bounded agent cache and
  the site's own client drop-ins kept — a password and lockout policy, kernel
  and audit hardening. Avahi runs only for the mDNS printer discovery; the
  location service's GPS-over-mDNS source stays off. Unprivileged user namespaces stay
  enabled for containers, Flatpak-based applications and other programs that
  rely on them; the image viewer does not need them. A site closes them with
  `hardening_unprivileged_userns_clone: 0`, except `gaming_enabled: true`, which
  keeps them at 1 for Steam.
- **No hibernation by default**: a hibernation image is the whole memory written
  to swap, and the product does not encrypt the swap. `power` masks the
  hibernation, hybrid-sleep and suspend-then-hibernate targets and proves logind
  refuses the verb; a site that accepts the risk sets `power_hibernation:
  enabled` with `power_resume_device` and declares `resume=` in
  `hardening_kernel_cmdline`.
- **Provable by construction**: every role reads its own change back, a second
  converge must print `changed=0`, and a declared address is proved by the boot
  that uses it.

## Screenshots

| The application grid | The system panel |
|---|---|
| ![Applications grouped into folders](assets/screenshots/app-grid.png) | ![The About panel: Workstation Edition, GNOME 48, Wayland](assets/screenshots/about.png) |
| **The workspace switcher** | **A GNOME desktop, not a skin** |
| ![Workspaces over the emerald wallpaper](assets/screenshots/workspaces.png) | ![The desktop with the product wallpaper](assets/screenshots/desktop.png) |

## Requirements

- a target running **Debian 13 (trixie, the `stable` suite) or Debian 14
  (forky, the `testing` suite) amd64**; the play resolves `/etc/debian_version`
  and refuses a machine whose suite is not the one the site declares in
  `identity_debian_suite`;
- `ansible-core` **2.19 or later, before 2.23** on the controller, with SSH
  access to the target; a forky target runs Python 3.14 and needs **2.20 or
  later** (`2.19` targets Python 3.8 to 3.13);
- an existing human account, named by `workstation_user`;
- a privilege-escalation password the controller can use
  (`--ask-become-pass`); no account created by the product holds `NOPASSWD`;
- the target's host key in the controller's `known_hosts`;
- the human account's public key already in its `authorized_keys`. The
  product's SSH client drop-in is key-only, so `ssh-copy-id` offers no password
  and ends in `Permission denied (publickey,password)`: append the key at the
  console, or pass `-o PreferredAuthentications=password -o
  PasswordAuthentication=yes` for that one copy;
- network access to `packages.mozilla.org`; `packages.microsoft.com` when
  `developer_dotnet_enabled` is true on Debian 13; `dot.net` and
  `builds.dotnet.microsoft.com` when it is true on Debian 14, which Microsoft
  publishes no repository for; `download.vscodium.com` and `gitlab.com` when
  `developer_tools` selects `vscodium`; `github.com` and `api.github.com` when
  it selects `scripts`.

Only `ansible.builtin` is used. `requirements.yml` declares no external
collection.

## Install

From the release tarball:

```sh
ansible-galaxy collection install benmoussa-workstation-0.8.0.tar.gz -p ./collections
```

The release also carries `workstation-0.8.0-src.tar.gz` (the source tree with the
example inventory and the repository tooling) and `SHA256SUMS`:

```sh
sha256sum -c SHA256SUMS
```

The collection carries the roles, the playbooks, `meta/`, `assets/` and the
licence texts. It carries no inventory: the site owns its inventory and its
vault. The source archive carries `inventories/example/`, which documents the
site-facing variables with documentation values: TEST-NET-1 addresses and a
public NTP pool.

## Quickstart

Create the site inventory from the source archive's `inventories/example/`, or
write a minimal one:

```yaml
all:
  hosts:
    workstation:
      ansible_host: 192.0.2.10
      ansible_user: operator
      ansible_connection: ssh
      workstation_user: operator
  vars:
    identity_product: workstation-gnome
    identity_debian_suite: stable
    workstation_desktop_groups: [audio, video, render, input, netdev, bluetooth, cdrom, plugdev, systemd-journal, lpadmin]
    workstation_locale: fr_FR.UTF-8
    workstation_locale_language: fr_FR:fr
    developer_tools: [build, debug, clang, lint, ansible, python, shell]
    developer_dotnet_enabled: false
    gaming_enabled: false
    keyboard_layout: fr
    time_timezone: Etc/UTC
    security_ssh_sources: [192.0.2.0/24]
```

A site playbook imports the collection:

```yaml
- import_playbook: benmoussa.workstation.site
```

Run it, then run it again:

```sh
ansible-playbook -i inventories/acme/hosts.yml benmoussa.workstation.site \
  --ask-become-pass
# A second real converge must print changed=0.
ansible-playbook -i inventories/acme/hosts.yml benmoussa.workstation.site \
  --ask-become-pass
```

The first converge restarts GDM; run it over SSH, never from the session it may
restart, and keep the console within reach.

## Usage

A site may also address the collection playbook directly:

```sh
ansible-playbook -i inventories/acme/hosts.yml benmoussa.workstation.site \
  --check --diff --ask-become-pass
ansible-playbook -i inventories/acme/hosts.yml benmoussa.workstation.site \
  --ask-become-pass
```

`--check --diff` is a forecast, not proof. A change that touches GDM, GRUB or
Plymouth is not proved by `--check`: the visual proof is a console check.

## Configuration

The site owns its inventory and its vault; the collection carries none. The
source archive's `inventories/example/` documents the site-facing variables with
TEST-NET-1 values only. The main knobs are `workstation_user`,
`workstation_desktop_groups`, `workstation_locale`, `developer_tools`,
`gaming_enabled`, `security_ssh_sources`, the `network_*` link and the
`hardening_*` policy; each role's `meta/argument_specs.yml` is its contract.

### Your own branding

The product ships its default visual set under `LicenseRef-Proprietary`: a
dark-scheme wallpaper, a light-scheme wallpaper, a GDM mark, a GRUB image and
the Plymouth theme's images; the Plymouth theme script and manifest are
`GPL-2.0-or-later`. The displayed name is
`Workstation Edition`; a site overrides `identity_name`. A fork or a site that
wants its own marks does not patch a role: every visual is a variable. GNOME
draws the light-scheme wallpaper through `picture-uri` and the dark-scheme
wallpaper through `picture-uri-dark`; both keys are declared and locked by
`dconf`.

| What | Variable |
|---|---|
| The displayed OS name | `identity_name` (or `identity_names[identity_product]`) |
| The dark-scheme wallpaper | `branding_wallpaper_source` |
| The light-scheme wallpaper | `branding_wallpaper_light_source` |
| GDM's logo | `branding_logo_source` |
| The GRUB menu's image | `branding_grub_image_source` |
| The boot splash | `plymouth_theme_name`, `plymouth_theme_source`, `plymouth_theme_dir` |

The installed paths are variables too (`branding_wallpaper`,
`branding_wallpaper_light`, `branding_gdm_logo`, `branding_grub_image`), and the
roles that consume them read them: `dconf`
selects the wallpaper, `display` points the greeter at the logo and `hardening`
owns `/etc/default/grub`.

Declare them in the site's inventory, never in the roles:

```yaml
identity_name: ACME Workstation
branding_wallpaper_source: "{{ playbook_dir }}/../files/acme-wallpaper-dark.png"
branding_wallpaper_light_source: "{{ playbook_dir }}/../files/acme-wallpaper-light.png"
branding_logo_source: "{{ playbook_dir }}/../files/acme-logo-64.png"
branding_grub_image_source: "{{ playbook_dir }}/../files/acme-grub.png"
plymouth_theme_name: acme
plymouth_theme_source: "{{ playbook_dir }}/../files/theme/acme"
plymouth_theme_dir: /usr/share/plymouth/themes/acme
```

A theme is a directory named like its manifest, and the manifest names the script
and the image directory by their installed paths. Copy the product's theme as
the skeleton and keep the `ImageDir`, `ScriptFile` and `ImageFile` lines of the
`[script]` section consistent with `plymouth_theme_dir`:

```sh
cp -r assets/branding/theme/workstation files/theme/acme
cd files/theme/acme
mv workstation.plymouth acme.plymouth
mv workstation.script acme.script
sed -i 's|/usr/share/plymouth/themes/workstation|/usr/share/plymouth/themes/acme|g; s|workstation.script|acme.script|g' acme.plymouth
```

The images the script loads are yours. The Workstation script and manifest
derive from Debian's `softwaves` and are `GPL-2.0-or-later`, so a fork that
starts from them keeps that licence; the Verdant Signal images are new work
under `LicenseRef-Proprietary`.

## Architecture

Every behaviour is one role, and every role carries its `meta/argument_specs.yml`
contract. `playbooks/site.yml` runs them in order;
[`roles/README.md`](roles/README.md) is the catalog: each role's full contract
and its status.

## Verify a run

- `--check --diff` is a forecast, not proof.
- A real converge is proved by a second real converge at `changed=0`.
- A declared address is proved by the boot that uses it: with
  `network_boot_address` declared and `workstation_reboot_after: true`, the
  playbook reboots when it is handing the link over, reconnects at the declared
  address and fails if the link comes back on a DHCP lease. Without the
  variable, nothing reboots.
- The visual proof is a console check: the GDM screen, the wallpaper, the boot
  splash and the boot menu are not proved by `--check`.
- After login, the session proof covers the Wayland session, NetworkManager,
  PipeWire, the dconf values, the fonts and the declared applications.

## Compliance

The production infrastructure was audited on **2026-12-14** with four
complementary, read-only and replayable measurements: Lynis, `debsecan`,
OpenSCAP/OVAL and effective-state inspection (sysctl, `sshd -T`,
`systemd-analyze cat-config`, `auditctl -l`, PAM, units and timers).

- **Scope**: two Debian 13 (trixie) servers and the trixie desktop were
  evaluated with OpenSCAP/OVAL against the CIS Debian 13 level 1 and the
  ANSSI-BP-028 enhanced profiles (SSG datastream 0.1.82). The Debian 14
  (forky) laptop has no SSG datastream and no CIS Debian 14 profile, so it is
  covered by Lynis, `debsecan` and effective-state inspection instead.
- **CIS Debian 13 L1: 99.99 %** on both servers and the desktop (305, 303 and
  307 passing rules). **ANSSI-BP-028 enhanced: 100 %** on the same three hosts
  (198, 197 and 185 passing rules).
- **0 OpenSCAP true positives** on every evaluated host. The remaining
  non-passing rules are each classified with a justification (false positive,
  accepted deviation, audit limit, not applicable, false negative); two rules
  are `notchecked` by SSG 0.1.82 itself — `pam_pwquality` is confirmed active
  (`minlen = 14`) and `debsecan` is the source of truth for patch state,
  reporting **0 pending fixed CVEs** on all four hosts.
- **Lynis: 85/100** on each server, **82/100** on the desktop, **80/100** on
  the forky laptop.
- **Effective state**: no runtime or persistent sysctl drift; **auditd**
  active and immutable (49 loaded rules on each server, 20 on the desktop, 55
  on the laptop); **AppArmor** active on all four hosts.

Caveats recorded at audit time: the two servers carry the full ANSSI kernel
command line in their GRUB configuration, but their running kernel had not
yet booted with it (a reboot was pending); the desktop had not yet received
the 0.8.0 hardening convergence, although its OpenSCAP result already showed
0 true positives.

## Project status

Maintained by Younes BENMOUSSA; the current release is `0.8.0` (Debian 13
trixie or Debian 14 forky amd64; GNOME 48 on trixie and 51 on forky, Wayland).
Known limits:

- GNOME's About panel reports "Disk capacity: unknown" on an NVMe host whose
  `UDisksDrive` size is 0 while the block device carries it; `lsblk` and `df -h`
  show the truth (upstream GNOME/udisks).
- `power_hibernation: enabled` is implemented and reviewed, but its only proof
  is a real hibernate and resume at the console; the default `disabled` is
  proved on the laptop.
- The end-of-play assertions (user namespaces, the Avahi/mDNS pair) are not
  tagged: a `--tags` converge skips them.

## Contributing

Issues and discussions are disabled on this repository. A change is made as a
pull request, against a board the maintainer keeps outside the repository.
External contributions are not accepted at this time; unsolicited pull requests
and patches may be closed without review. This policy does not limit the rights
the licences grant you.

The contribution terms are in
[`CONTRIBUTING.md`](CONTRIBUTING.md);
the gate and the release process are described in
[`AGENTS.md`](AGENTS.md).
No support, service level or warranty is provided beyond the licences. A fork is
welcome and is yours to maintain.

## Licence

The product code is `AGPL-3.0-or-later`; the documentation is `CC-BY-SA-4.0`;
the default visuals, including the Plymouth images, are
`LicenseRef-Proprietary`; the Plymouth theme script and manifest are
`GPL-2.0-or-later` and are never relicensed. `LICENSE` is the AGPL text,
`LICENSES/` holds every licence text,
`NOTICE` states the layers and `REUSE.toml` maps every path. `reuse lint` proves
the map.

## Security

A security report is private: follow
[`SECURITY.md`](SECURITY.md),
never a public issue. The product declares the firewall, SSH, account-group and
cryptographic policy; the exact values are in `roles/*/defaults/main.yml`.

## Changelog

[`CHANGELOG.md`](CHANGELOG.md) records every release and the upgrade notes; the current line is `0.8.0`.
