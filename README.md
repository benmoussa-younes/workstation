# Workstation Edition

[![Release](https://img.shields.io/badge/release-0.6.2-blue)](https://github.com/benmoussa-younes/workstation/releases/tag/v0.6.2)
[![Licence](https://img.shields.io/badge/licence-AGPL--3.0--or--later-blue)](LICENSE)
[![CI](https://github.com/benmoussa-younes/workstation/actions/workflows/ci.yml/badge.svg)](https://github.com/benmoussa-younes/workstation/actions/workflows/ci.yml)

Ansible roles that turn a **Debian 13 (trixie) or Debian 14 (forky) amd64**
machine into a GNOME
desktop on Wayland — the session, the link, the identity, the boot splash and the
declared applications — shipped as the collection `benmoussa.workstation`.

![The Workstation Edition desktop](assets/screenshots/desktop.png)

`Workstation Edition` is the desktop counterpart of `benmoussa.server`. The
product owns the desktop machine; it does **not** create the human account: the
installer or the site creates it, and the product adds its desktop groups and its
locale. GNOME on Wayland is the only desktop it ships.

## What it does

- **A GNOME desktop on Wayland**, from Debian's own packages: the shell, GDM,
  PipeWire, the fonts and the declared applications. One desktop, no edition to
  choose.
- **One owner for the link**: NetworkManager carries the wired or Wi-Fi link,
  with a static address you declare, a resolver that always has an upstream, and
  a Wi-Fi key stored derived from the passphrase, never in clear.
- **An identity and a boot experience**: the product's name in os-release and on
  the login banner, the emerald wallpaper, GDM's logo, the GRUB menu — with its
  product title (`hardening_grub_title`) — and a Plymouth theme that also asks
  for the LUKS passphrase.
- **A declared application set**: Ptyxis, Firefox from Mozilla, LibreOffice,
  Evolution, GIMP, Inkscape, Secrets, Seahorse (Passwords and Keys), GNOME
  Music, VLC as the default media handler, Foliate and GNOME Logs — plus six
  folders in the application grid.
- **No tray, no extension, by decision**: GNOME Shell 48 has no
  StatusNotifier/AppIndicator host of its own, so the product ships no extension,
  no extension switcher and no Tweaks; apt pins the switcher and Tweaks
  uninstallable. An application must work without a tray: closing it quits.
- **Developer tools on demand**: the `scripts` interpreter from its public
  release, the .NET 10 SDK, VSCodium and the rest through `developer_tools`;
  OpenCode when `coding_agents_opencode_enabled` is set, at the vendor's latest
  release. The account owns its configuration and its PATH; the role writes
  only the installer's own `~/.opencode/bin` (the binary and its shim).
- **A security baseline**: nftables input default-deny with SSH restricted to
  your sources, a hardened sshd (no compression) and SSH client — with the GCR
  session agent and its unlock dialog, an opt-in bounded agent cache and
  the site's own client drop-ins kept — a password and lockout policy, kernel
  and audit hardening. Avahi runs only for the mDNS printer discovery; the
  location
  service's GPS-over-mDNS source stays off. Unprivileged user namespaces stay
  enabled so GNOME's default applications work (Loupe's glycin loaders,
  Flatpak-based applications); a site closes them with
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
  `developer_dotnet_enabled` is true on Debian 13; `builds.dotnet.microsoft.com`
  when it is true on Debian 14, which Microsoft publishes no repository for;
  `download.vscodium.com` when `developer_tools` selects
  `vscodium`; `github.com` and `api.github.com` when it selects `scripts`;
  `opencode.ai` and `registry.npmjs.org` only when
  `coding_agents_opencode_enabled` is true.

Only `ansible.builtin` is used. `requirements.yml` declares no external
collection.

## Install

From the release tarball:

```sh
ansible-galaxy collection install benmoussa-workstation-0.6.2.tar.gz -p ./collections
```

The release also carries `workstation-0.6.2-src.tar.gz` (the source tree with the
example inventory and the repository tooling) and `SHA256SUMS`:

```sh
sha256sum -c SHA256SUMS
```

The collection carries the roles, the playbooks, `meta/`, `assets/` and the
licence texts. It carries no inventory: the site owns its inventory and its
vault. The source archive carries `inventories/example/`, which documents the
site-facing variables with TEST-NET-1 values only.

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

The product ships an emerald visual set under the AGPL: a wallpaper, a GDM mark
and a GRUB image. The Plymouth theme is separate and `GPL-2.0-or-later`. The
displayed name is `Workstation Edition`; a site overrides `identity_name`. A fork
or a site that wants its own marks does not patch a role: every visual is a
variable.

| What | Variable |
|---|---|
| The displayed OS name | `identity_name` (or `identity_names[identity_product]`) |
| The wallpaper | `branding_wallpaper_source` |
| GDM's logo | `branding_logo_source` |
| The GRUB menu's image | `branding_grub_image_source` |
| The boot splash | `plymouth_theme_name`, `plymouth_theme_source`, `plymouth_theme_dir` |

The installed paths are variables too (`branding_wallpaper`, `branding_gdm_logo`,
`branding_grub_image`), and the roles that consume them read them: `dconf`
selects the wallpaper, `display` points the greeter at the logo and `hardening`
owns `/etc/default/grub`.

Declare them in the site's inventory, never in the roles:

```yaml
identity_name: ACME Workstation
branding_wallpaper_source: "{{ playbook_dir }}/../files/acme-wallpaper.png"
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

The images the script loads are yours. The Workstation script derives from
Debian's `softwaves`; the emerald images are new work, and the whole theme is
`GPL-2.0-or-later`, so a fork that starts from it keeps that licence.

## Architecture

Every behaviour is one role, and every role carries its `meta/argument_specs.yml`
contract. `playbooks/site.yml` runs them in order; `roles/README.md` is the
catalog.

| Role | Concern |
|---|---|
| `common` | The Debian package baseline, the periodic security upgrades, the shared directories, the retired packages and the Avahi service. |
| `identity` | The product name on os-release, issue, issue.net and the login banner. |
| `journald` | The journal's size and retention. |
| `keyboard` | The console keyboard and GRUB's copy. |
| `hardening` | The kernel and system policy, `graphical.target`, `splash`, the reboot policy, unprivileged user namespaces and the boot menu title (`hardening_grub_title`). |
| `performance` | The declared VM, I/O and TCP tuning, THP, the CPU governor and the D-Bus provider. |
| `power` | Hibernation, hybrid sleep and suspend-then-hibernate disabled by default, with their read-backs. |
| `network` | NetworkManager owns the link; a site-managed Wi-Fi profile is verified, never overwritten. |
| `resolver` | The stub resolver: a global scope (`resolver_global_dns`) for the names the link does not claim, the link's servers on the link under verify/live, and a declared filtering resolver. |
| `time` | Exactly one time daemon and the declared zone. |
| `gnome` | Debian's `gnome-core` and desktop task, and a Wayland session. |
| `desktop` | The account's desktop groups (including CUPS's `lpadmin`), locale and Bluetooth daemon. |
| `dconf` | The GNOME policy as data: appearance, screen lock, privacy, an empty and locked extension set, favorites, the grid folders and the screen blank delay. |
| `applications` | The declared applications, Mozilla Firefox's pinned repository and VLC as the default media handler. |
| `developer` | The `developer_tools` groups, the `developer_dotnet_enabled` .NET 10 SDK (Microsoft's repository on 13, the pinned vendor script on 14), the opt-in VSCodium and the Scripts interpreter. |
| `git` | The system Git defaults and the human account's identity, written key by key and read back. |
| `coding_agents` | Opt-in OpenCode at the vendor's latest release, installed by its own script for the human account; no configuration file, no model, provider or credential. |
| `gaming` | The opt-in Steam stack: Steam, controller rules, `gamemode`, `mangohud` and the 32-bit mesa/vulkan stack. |
| `fonts` | The declared families, Noto Extra/CJK and the fontconfig proof. |
| `audio` | The PipeWire package set, minus `gstreamer1.0-vaapi` on Debian 14; the session proof is after login. |
| `printing` | CUPS, the virtual PDF queue and the network printer discovery. |
| `display` | GDM, `WaylandEnable`, the greeter's logo and background read back from GDM's compiled dconf database, and the seat. |
| `plymouth` | The boot splash, compiled into the initramfs and read back. |
| `branding` | The wallpaper, GDM's logo and GRUB's image, from the product's own assets. |
| `security` | The nftables input policy (IPv4 and IPv6 sources), sshd, the SSH client drop-in with the desktop passphrase prompt and the opt-in agent cache, the kept site drop-ins, the password and lockout policy. |

`roles/README.md` is the catalog: each role's full contract and its status.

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

## Project status

Maintained by one author; the current release is `0.6.2` (Debian 13 trixie or
Debian 14 forky amd64; GNOME 48 on trixie and 51 on forky, Wayland). Known
limits:

- `coding_agents` installs OpenCode at the vendor's latest release on every
  converge, without a version pin or a checksum: the owner accepts that
  trade-off, and the install step reports a change only when the installed
  version moves. A host that enables the role removes the two 0.4.x files on its
  first converge, once.
- GNOME's About panel reports "Disk capacity: unknown" on an NVMe host whose
  `UDisksDrive` size is 0 while the block device carries it; `lsblk` and `df -h`
  show the truth (upstream GNOME/udisks).
- `power_hibernation: enabled` is implemented and reviewed, but its only proof
  is a real hibernate and resume at the console; the default `disabled` is
  proved on the laptop.
- The end-of-play assertions (user namespaces, the Avahi/mDNS pair) are not
  tagged: a `--tags` converge skips them.

### The tested base

Debian 14 forky ran with kernel `7.3.6+deb14-amd64` (GNOME 51, OpenSSH 10.6) on
the reference laptop, beside Debian 13 trixie with OpenSSH 10.0. The `0.6.0`
converge on that forky host is the run recorded below: `ok=502 changed=136
failed=1`, stopped at the sshd port assertion that `0.6.1` fixes. The kernel's
own report is the
reference for the mitigation classes: on the 6.12 base,
`/sys/devices/system/cpu/vulnerabilities/` reports `indirect_target_selection`,
`tsa`, `vmscape`, `gather_data_sampling` and `reg_file_data_sampling`. The base
move changed no mitigation in the product's posture — the audit's only failure
was the sshd port casing — and the product keeps `mitigations=auto` and its own
command-line hardening. The kernel documents the classes in
[ITS](https://docs.kernel.org/admin-guide/hw-vuln/indirect-target-selection.html),
[VMSCAPE](https://docs.kernel.org/admin-guide/hw-vuln/vmscape.html) and the
[attack-vector controls](https://docs.kernel.org/admin-guide/hw-vuln/attack_vector_controls.html).

Defaults the product leaves alone: `CONFIG_HZ=250`, `PREEMPT_DYNAMIC`, MGLRU,
large folios, the NVMe `none` scheduler, and `sched_ext` compiled in
(`SCHED_CLASS_EXT=y`) but not scheduling. Wi-Fi powersave 2 is the product's
own default, written with its rationale in `roles/network`.

Knobs the product does not own, and the site sets after this release: `zswap`
(off by default; the site plans `lz4` at 20 %), `fs.inotify.max_user_watches`,
and the `sched_ext` `scx_lavd` trial. `performance_tcp_congestion_control` is
the product's variable; the site plans `bbr` there.

Measured in that audit: `sysbench cpu` `3723.68` events/s on one
thread and `13569.55` on eight (`3.64x`), memory `86401.85` MiB/s, `stress-ng`
`9394.12` bogo/s at 84 °C without throttling, and a `32.9 s` boot of which
`apt-daily.service` was `15.7 s` before `0.6.1` disabled the timers.

## Migration

### From 0.6.1

`0.6.2` replaces the client askpass with the GCR session agent:

- the drop-in writes `IdentityAgent /run/user/%i/gcr/ssh`; a `~/.ssh/config`
  `IdentityAgent` line the site added is now redundant and can go;
- `ssh-askpass`, `ssh-askpass-gnome` and `ssh-askpass-fullscreen` are removed
  and `gcr` and `gcr4` are installed; no `SSH_ASKPASS` is written;
- `security_ssh_client_askpass_packages`, `security_ssh_client_askpass_withdrawn`
  and `security_ssh_client_askpass_effective` are gone: delete them from the
  site inventory. A site that deliberately wants a client askpass sets
  `security_ssh_client_askpass_absent: []` and declares its own program.

### From 0.5.x

`0.6.0` supports Debian 14 forky beside Debian 13 trixie, and moves .NET out of
the developer groups:

- declare `identity_debian_suite: stable` or `testing` on every host; the play
  resolves `/etc/debian_version` and refuses a machine whose suite is not the
  declared one;
- remove `dotnet` from `developer_tools` (the run refuses the name) and set
  `developer_dotnet_enabled: true` where the SDK is wanted;
- on forky, `gstreamer1.0-vaapi` and `ssh-askpass-fullscreen` leave the
  effective package lists, and `common_unattended_upgrades_enabled: false`
  writes `APT::Periodic::Update-Package-Lists "0"` and
  `APT::Periodic::Unattended-Upgrade "0"` and disables the two `apt-daily`
  timers, because forky has no `-security` suite.

### From 0.4.x

`0.5.0` retires the OpenCode pin and the machine-wide configuration:
`coding_agents` no longer declares a version, a SHA-256 or a reinstall switch,
and it writes no `/etc/opencode/opencode.json` or
`/etc/profile.d/10-opencode.sh`. Remove `coding_agents_opencode_version`,
`coding_agents_opencode_install_sha256` and `coding_agents_opencode_reinstall`
from the site inventory; the configuration and cache options of 0.4.x
(`coding_agents_opencode_config`, `coding_agents_system_config_dir`,
`coding_agents_opencode_config_file`, `coding_agents_profile_file`,
`coding_agents_opencode_installer_cache_dir`,
`coding_agents_opencode_installer_path`) are gone with them. A host where the
role is enabled removes the two files on its first converge. The account's
`~/.config/opencode` and `/etc/opencode/skills` are untouched.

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
the Plymouth theme is `GPL-2.0-or-later` and is never relicensed. `LICENSE` is
the AGPL text, `LICENSES/` holds every licence text, `NOTICE` states the layers
and `REUSE.toml` maps every path. `reuse lint` proves the map.

## Security

A security report is private: follow
[`SECURITY.md`](SECURITY.md),
never a public issue. The product declares the firewall, SSH, account-group and
cryptographic policy; the exact values are in `roles/*/defaults/main.yml`.

## Changelog

[`CHANGELOG.md`](CHANGELOG.md) records every release; the current line is `0.6.2`.
