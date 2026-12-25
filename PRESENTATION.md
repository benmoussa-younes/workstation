# Workstation Edition

Ansible roles that turn a freshly installed Debian 13 (trixie) or Debian 14
(forky) amd64 machine into a GNOME desktop on Wayland, shipped as the
collection `benmoussa.workstation`.

## In one paragraph

Workstation Edition is the desktop counterpart of `benmoussa.server`. One
declared run sets up the whole desktop machine: GNOME on Wayland with
Greetings as the login manager, PipeWire audio, fonts, printing, the declared
applications and default released apps, the network link under NetworkManager,
the resolver, time, the machine's identity, local-only mail, fail2ban, a
scoped AIDE integrity check, the boot chain (GRUB, Plymouth) and a security
baseline. A second run changes nothing.
The product owns the desktop machine but does not create the human account:
the installer or the site creates it, and the product adds its desktop groups
and its locale. GNOME on Wayland is the only desktop it ships.

## The problem it solves

A desktop assembled by hand drifts: the next machine differs from the last, a
reinstall loses the decisions, and nothing proves that a setting took effect.
Workstation Edition replaces that with a declaration. The site states the
values in its inventory and vault, the roles apply them, and every role reads
its own change back from the running system. No address, host name, SSID,
secret or customer name is stored in a role.

## Who it is for

- An operator who runs Debian desktops for a site and already uses Ansible,
  and wants one declared, reproducible machine per desk.
- A site that applies its own security policy: firewall sources, SSH policy,
  password and lockout rules, kernel and audit settings are declared values.
- A fork. The code is free software under `AGPL-3.0-or-later` and the
  branding visuals under `GPL-2.0-or-later`; every visual is a variable, so a
  fork can supply its own.

## What it delivers

**Desktop stack**
- An explicit GNOME package set equivalent to `gnome-core` and the desktop
  task dependencies, with Loupe as the default image viewer. A Wayland session
  must exist.
- Greetings as the login manager: the pinned package with its `benmoussa`
  paths, the branded `/etc/benmoussa/greetings/config.json` read back, the
  seat owned through `greetingsd.service`, and GDM retired.
- PipeWire with `alsa-ucm-conf` and the GStreamer codecs, the declared font
  families, and CUPS with a virtual PDF queue and network printer discovery
  over Avahi/mDNS.
- A profile-wide GNOME policy as data: appearance, the light- and dark-scheme
  wallpapers, screen lock, privacy, favorites and six application-grid
  folders. No Shell extension and no Tweaks: the packages are purged and apt
  refuses to reinstall them.

**Network, resolver and time**
- NetworkManager owns the wired or Wi-Fi link, with a declared static address.
  A `systemd-networkd` host is handed over.
- The Wi-Fi key is derived from the passphrase and stored root-only, never in
  clear.
- A stub resolver whose global and fallback servers answer the names the link
  does not claim, and exactly one time daemon with the declared timezone.

**Identity and boot**
- The product's name in os-release, on `/etc/issue` and on the login banner.
- A GRUB menu with the product title, the declared keymap, an optional
  password (`hardening_grub_password`, hashed as PBKDF2-HMAC-SHA512) and a
  declared resolution (`branding_grub_gfxmode`).
- A Plymouth theme with the product's centred fixed mark on the clean waves
  background, compiled into the initramfs.

**Applications**
- Ptyxis, LibreOffice with `libreoffice-gtk3`, `libreoffice-gtk4` and the
  workstation language pack, Evolution, Inkscape, GIMP, GNOME Secrets, GNOME
  Seahorse, GNOME Music, VLC, Foliate, GNOME Logs, Loupe and Mozilla Firefox
  from Mozilla's pinned apt repository.
- Default released apps installed from their pinned GitHub release assets
  with `SHA256SUMS` verification: scripts, identity, vpn-manager, mailbell,
  diagnostics and greetings.
- Loupe is the default image handler and VLC the default media handler.

**Developer tools**
- The groups selected in `developer_tools`: build, debug, clang, search, lint,
  ansible, database, python, network, packaging, bench, test, shell, docs,
  jre and vscodium.
- The .NET 10 SDK when `developer_dotnet_enabled` is true.
- No editor is installed by default, and the `developer` role writes no dotfile
  or service.
- The `git` role writes the human account's minimal Git configuration: the
  system defaults (`init.defaultBranch=main`, `user.useConfigOnly=true`,
  `fetch.prune`, `pull.rebase`, `push.autoSetupRemote`, `color.ui`) and the
  account's `user.name`/`user.email` from the site, read back.

**Security baseline**
- nftables with an input default-deny policy, SSH and mDNS restricted to the
  declared sources.
- A hardened sshd (no compression, password and lockout policy, password
  history, `MaxStartups 10:30:60`).
- An SSH client drop-in with the GCR session agent and its unlock dialog.
- sysctl, module, auditd (with capacity mail to local root) and
  resource-limit hardening, and `/tmp` mounted `noexec`.
- Local-only Exim mail, fail2ban over the product firewall, and a scoped AIDE
  integrity check that mails local root on changes or errors.
- Hibernation, hybrid sleep and suspend-then-hibernate disabled by default.

**Opt-in**
- A gaming stack (Debian's Steam installer from `contrib`, controller rules,
  `gamemode`, `mangohud`, the 32-bit graphics stack), inert unless
  `gaming_enabled: true`.

## Measured compliance

The figures below come from a read-only audit of the production infrastructure,
using Lynis, `debsecan`, OpenSCAP/OVAL (SSG 0.1.82 datastream, CIS Debian 13
level 1 and ANSSI-BP-028 enhanced profiles) and an inspection of the effective
state.

| Measure | Fixed workstation, Debian 13 (trixie) | Laptop, Debian 14 (forky) |
|---|---|---|
| Lynis | 82/100 | 80/100 |
| `debsecan`: fixed CVEs pending | 0 | 0 |
| CIS Debian 13 level 1 (OpenSCAP/OVAL) | 99.99 % weighted score (307 pass) | not evaluated: no datastream for Debian 14 |
| ANSSI-BP-028 enhanced (OpenSCAP/OVAL) | 100 % weighted score (185 pass) | not evaluated |
| auditd | active and immutable, 20 rules | active and immutable, 55 rules |
| AppArmor | active | active |

The percentages are OpenSCAP's weighted scores, not pass-to-total ratios; the
parenthesised count is the number of passing rules.

On the fixed workstation, OpenSCAP reported 0 true positives; the other
results were classified as 84 false positives, 55 accepted deviations, 7 audit
limits, 3 false negatives and 4 not applicable, each with a recorded reason.

These figures describe the audited site. The OpenSCAP profiles were tailored
for the site, and the measured hosts also ran the site's own compliance controls
outside this product. They are not a certification, and another site's values
give another result.

## Energy and performance

**Power control plane**

- `power-profiles-daemon` (PPD) is the single power control plane on a workstation. The `power` role owns `power_profiles_package` (`power-profiles-daemon`) when `power_control_plane: power-profiles-daemon` (default), enables and starts its unit, reads it back, and refuses conflicting `tuned`, `tlp` and `auto-cpufreq` packages or units.
- `power_profile_default` accepts empty, `balanced`, `performance` or `power-saver`; `power_profile_enforce: false` (default) reports the active profile and never overwrites the owner's session choice; true applies the declared profile and reads it back.
- `balanced` is the recommended laptop default and the best measured PPD speed/energy tradeoff. `performance` is for short max-speed work; `power-saver` is for battery and thermal limits.
- Measured laptop (120 s memory-bound `text order`, RAPL package checkpoints 10/60/90/120 s, 2026-12-23): `balanced` 2463 J / 0.292 GiB/s / 70.3 J/GiB (best PPD tradeoff, still reaches 98-100 C and throttles under sustained 4-lane load); `performance`/current 2584-2621 J / 0.284-0.296 GiB/s / 73.8-75.9 J/GiB (also throttles at 98-100 C); boost-off 1505 J / 0.213 GiB/s / 58.7 J/GiB at 78 C; `efficient` 1302 J / 0.174 GiB/s / 62.4 J/GiB at 82 C; `power-saver` 764 J / 0.115 GiB/s / 55.3 J/GiB at 54 C.
- If no throttling is required for sustained all-core work, use fewer threads or improved cooling, or the slower boost-off/`efficient`/`power-saver` profiles; the product adds no thermal daemon and no hidden sysfs policy.
- Keep PPD as the only power control plane; CPU EPP and boost are managed only with the explicit `power_control_plane: none` opt-out, never behind PPD. Intel i915 stays at runtime `auto`; GPU package RAPL is not whole-machine AC power.

**Energy measurement protocol**

- Run each measurement on a quiet host with topology, flags and load recorded; restore every temporary state change under a trap and verify the restore; use a fair sink and discard failed runs.
- Sample cumulative package/core/psys RAPL `energy_uj` at 10/60/90/120 s checkpoints; record idle W, throughput, 90-120 s steady-state J/GiB, CPU/GPU temperatures and frequency/throttle evidence; record GPU power where exposed (`amdgpu` hwmon PPT) else use an AC/battery meter.
- Deterministic arithmetic: wrap-safe ΔµJ = C-P if C>=P else C+R-P (C current, P previous, R max_energy_range_uj; at most one wrap, never reset); J = µJ/1e6; W = ΔµJ×1000/Δt_ns; J/GiB = J×2^30/bytes; kWh = J/3.6e6; cost = kWh×tariff; carbon = kWh×intensity.
- Use an idle baseline only for marginal energy; repeat runs and report the median; RAPL measures a component boundary, not whole-machine AC power.

**Energy access and profiling**

- `performance_energy_group` (empty default = disabled) creates the declared system group; `performance_energy_group_members`, `performance_energy_rapl_zones` (`package-0`, `core`), `performance_energy_gpu_hwmon` (false) and `performance_energy_udev_rule` declare the rest. The udev rule gives `0440 root:<group>` read-only access to the declared `energy_uj` files and present `amdgpu` hwmon PPT attributes, with no write or reset access.
- `hardening_perf_event_paranoid` stays 3 by default; a deployment that profiles declares 1 deliberately (per-process user and kernel perf works at 1), never 0. System-wide `perf -a` needs root or `CAP_PERFMON`, not a lower sysctl.

## Architecture

- **One role per concern.** The 24 roles are listed once, with their status,
  in `roles/README.md`. `playbooks/site.yml` runs them in order.
- **A contract per role.** Each role declares its variables in
  `meta/argument_specs.yml`. A role that cannot work without a value fails
  loudly; it never invents a host, a user, a printer or a package.
- **A read-back.** A role that writes a value asserts the running system took
  it. Writing a file is not proof.
- **Idempotence.** A second converge must print `changed=0`.
- **A guarded entry.** The play reads `/etc/debian_version` first and refuses
  a machine whose suite is not the one the site declares, or one that is not
  amd64.
- **End-of-play assertions.** The Avahi and mDNS switches must agree, and the
  final user-namespace value must be the declared one.
- **Only `ansible.builtin`.** `requirements.yml` declares no collection, and
  `meta/runtime.yml` requires `ansible-core` `>=2.19.0,<2.23.0`.
- **A gate on every pull request.** The tree, the secret shapes, the role
  contracts, the archive content, the licence map and shellcheck are checked
  before a merge. `ansible-test sanity` runs on ansible-core 2.19 to 2.22.

## Supported platforms and requirements

- A target running Debian 13 (trixie, the `stable` suite) or Debian 14
  (forky, the `testing` suite) on amd64.
- `ansible-core` 2.19 or later, before 2.23, on the controller. A forky
  target needs 2.20 or later because it runs Python 3.14.
- An existing human account, named by `workstation_user`.
- A privilege-escalation password the controller can use
  (`--ask-become-pass`).
- The target's host key in the controller's `known_hosts`, and the human
  account's public key already in its `authorized_keys`.
- Network access to the package sources the selected options need
  (`packages.mozilla.org` always; Microsoft, VSCodium and GitHub download
  hosts when the matching options are selected).

## Deployment flow

1. Install the release collection and verify the digests:

   ```sh
   ansible-galaxy collection install benmoussa-workstation-*.tar.gz -p ./collections
   sha256sum -c SHA256SUMS
   ```

2. Write the site inventory. `inventories/example/` in the source archive
   documents every site-facing variable with documentation values.
3. Import the collection from a site playbook:

   ```yaml
   - import_playbook: benmoussa.workstation.site
   ```

4. Converge, then converge again:

   ```sh
   ansible-playbook -i inventories/acme/hosts.yml benmoussa.workstation.site \
     --ask-become-pass
   # The second run must print changed=0.
   ansible-playbook -i inventories/acme/hosts.yml benmoussa.workstation.site \
     --ask-become-pass
   ```

5. Check the console: the Greetings screen, the wallpaper, the boot splash
   and the boot menu. The first converge switches the login manager to
   Greetings, so run it over SSH and keep the console within reach.

`--check --diff` is a forecast, not a proof.

## Licensing

| Layer | Licence |
|---|---|
| Product code | `AGPL-3.0-or-later` |
| Documentation and screenshots | `CC-BY-SA-4.0` |
| Branding visuals and Plymouth theme | `GPL-2.0-or-later` |

`galaxy.yml` lists the three licences, `NOTICE` states the layers and
`REUSE.toml` maps every path. A site that wants its own marks does not patch a
role: every visual is a variable (`branding_*_source`, `identity_name`,
`plymouth_theme_*`).

Firefox, VSCodium, the .NET SDK, the Scripts interpreter and Steam are
installed at converge under their own licences. The product neither
redistributes nor relicenses them.

## Status and known limits

- Only the current release line receives security fixes, on a best-effort
  basis.
- External contributions are not accepted at this time, and no support,
  service level or warranty is provided.
- GNOME's About panel may report "Disk capacity: unknown" on an NVMe host;
  `lsblk` and `df -h` show the true size.
- Enabling hibernation (`power_hibernation: enabled`) accepts the risk of
  unencrypted swap. Its only proof is a real hibernate and resume at the
  console.
- The end-of-play assertions carry no tag, so a `--tags` run skips them.
- The SSH client drop-in leaves root, and an account with no session, without
  an agent.
- A `--check` run proves nothing about Greetings, GRUB or Plymouth.
- `augenrules` reports `Old style watch rules are slower` for the declared
  `-w` audit rules; it is a performance advisory, not a failure. `failure 1`
  from `auditctl -s` is the audit failure mode, not a failed rule.

## Maintainer

Younes BENMOUSSA maintains Workstation Edition. A release is a signed tag
`v<version>` with the collection tarball, the source tarball and
`SHA256SUMS`. A security report is private: follow `SECURITY.md`, never a
public issue.
