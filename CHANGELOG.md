# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.10.2] - 2026-12-29

### Changed

- `apps`: the default `greetings` app is pinned to `v0.3.0` with package
  `greetings_0.3.0-1_amd64.deb` and version `Greetings 0.3.0`.
- `display`: the Greetings package version pin is `0.3.0-1`.

## [0.10.1] - 2026-12-25

### Changed

- `branding`: the dark-scheme wallpaper is the clean Tide waves background and
  the light-scheme wallpaper is the clean Mist waves background, with no text,
  watermark or icon; the GRUB image is the clean waves background without the
  mark, divider or text.
- `plymouth`: the Workstation mark is centred on the waves background; the
  boot, shutdown and reboot messages, the update status handling and the LUKS
  password prompt are unchanged.

## [0.10.0] - 2026-12-23

### Added

- `power`: PPD single power control plane parameters `power_control_plane`
  (default `power-profiles-daemon`, explicit `none` opt-out),
  `power_profiles_package` (installed, enabled and read back by this role),
  `power_profile_default` (`""`/`balanced`/`performance`/`power-saver`) and
  `power_profile_enforce` (default false reports only; true applies and reads
  back); refuses conflicting `tuned`, `tlp` and `auto-cpufreq` packages or
  units, never writes CPU sysfs behind PPD, and documents the balanced,
  performance and power-saver tradeoffs and laptop thermal behavior.
- `performance`: optional read-only energy access parameters
  `performance_energy_group` (empty default = disabled),
  `performance_energy_group_members`, `performance_energy_rapl_zones`
  (`package-0`, `core`), `performance_energy_gpu_hwmon` (false) and
  `performance_energy_udev_rule`: system group, udev rule with
  `0440 root:<group>` on declared `energy_uj` and present `amdgpu` hwmon
  `power1_input`/`power1_average`, reload/trigger, permission and group-member
  read/write-denied read-back, clean skip without amdgpu, rule removal when
  disabled and optional integrity manifest path.
- `performance`: CPU EPP/boost parameters `performance_cpu_epp` (empty
  default; `performance`/`balance_performance`/`balance_power`/`power`) and
  `performance_cpu_boost` (null default; bool when declared) with
  `performance_power_control_plane`; refused behind PPD and applied/read back
  only with `power_control_plane: none`.
- `hardening`: documented `hardening_perf_event_paranoid` policy: default 3,
  deliberate deployment value 1, per-process works at 1, never 0, system-wide
  root/`CAP_PERFMON`.
- Energy measurement protocol and thermal/profile guidance documented in
  `PRESENTATION.md` and the role catalog.

## [0.9.3] - 2026-12-22

### Changed

- `apps`: the default `greetings` app is pinned to `v0.2.0` with package
  `greetings_0.2.0-1_amd64.deb` and version `Greetings 0.2.0`.
- `display`: the Greetings package version pin is `0.2.0-1`.

## [0.9.2] - 2026-12-22

### Added

- `applications`: generic LibreOffice AppArmor management: the site declares
  extra temporary roots through `applications_libreoffice_tmpdirs` (empty by
  default), the role renders the soffice local override with the packaged
  `abstractions/dconf`, conditional `abstractions/glycin`, `/run/user/*/dconf`
  and gvfs metadata rules plus owner-qualified rules for every declared root,
  renders the glycin bwrap temp override when the packaged glycin files are
  present, removes the temporary disable links, reloads the present shipped
  profiles, enforces them, and reads `aa-status --json` and both override files
  back; hosts without the shipped profiles or glycin files skip the guarded
  parts safely on Debian 13 and 14.

## [0.9.1] - 2026-12-21

### Added

- `applications`: GNOME's Loupe image viewer is declared again as the default
  image handler (`org.gnome.Loupe.desktop`) and the Graphics app folder points
  at it; `loupe` and `glycin-loaders` are no longer retired or refused on
  Debian 13 or 14, while `eog` is retired and refused. Loupe's glycin loaders
  use the default unprivileged user namespaces
  (`hardening_unprivileged_userns_clone: 1`).

### Fixed

- `applications`: LibreOffice installs the `libreoffice-style-sifr` and
  `libreoffice-style-elementary` icon themes with its GTK backends and language
  pack, read back through `dpkg-query` and the `images_sifr_dark.zip` and
  `images_elementary.zip` archives while `libreoffice-style-colibre` stays
  installed; GNOME dark now has the automatic `sifr_dark` set and GNOME light
  the `elementary` set instead of falling back from a missing dark theme.

## [0.9.0] - 2026-12-20

### Added

- `applications`: LibreOffice installs `libreoffice-gtk3`,
  `libreoffice-gtk4` and the language pack derived from `workstation_locale`
  (`fr_FR.UTF-8` -> `libreoffice-l10n-fr`), with `dpkg-query` readback.
- `mail`: local-only Exim transport (`exim4-daemon-light`, `exim4-config`,
  `bsd-mailx`) with `/etc/mailname`, loopback-only `update-exim4.conf.conf`,
  `MAIN_TLS_ADVERTISE_HOSTS =`, the hardened `exim4.service` drop-in, the
  synchronous `/usr/local/sbin/mail-sendmail` wrapper and `/etc/mail.rc`, the
  owned `/etc/aliases` with a strictly validated local `mail_root_alias`,
  `apt-listchanges` mail to local root, the product `mail-failure@.service`
  and `/usr/local/sbin/mail-failure.sh`.
- `hardening`: auditd capacity alerts declare `space_left_action = email` and
  `action_mail_acct = root`, read back.
- `fail2ban`: the `sshd` jail on the systemd journal with the `nftables`
  actions, the declared SSH sources joined into `ignoreip`, local-root ban
  mail through `action_mw`, and readbacks keeping the product `inet workstation`
  table separate from `inet f2b-table`.
- `apps`: the default released apps `scripts` v0.8.0, `identity` 0.3.1,
  `vpn-manager` v0.3.0, `mailbell` v0.3.0, `diagnostics` v0.1.0 and
  `greetings` v0.1.5 installed only from their pinned GitHub release assets
  after `SHA256SUMS` verification, scripts first, with version and display-free
  self-test readbacks.
- `integrity`: a SHA-256 manifest and scoped AIDE policy over every
  product-written path plus site `integrity_aide_extra_paths`, a daily root
  check mailing local root on changes or errors, the Debian
  `dailyaidecheck.timer` masked, and a tail rebuild.
- `display`: Greetings replaces GDM as the login manager; the role asserts the
  pinned package with its `benmoussa` paths, renders and reads back
  `/etc/benmoussa/greetings/config.json`, retires `gdm3`, resolves
  `display-manager.service` through the Greetings unit alias, and reads the
  seat back.
### Changed

- `docs`: the Verdant Signal palette name is removed from names and
  documentation.
- The legacy brand wording is retired from documentation and role metadata;
  the owner copyright and contact domain remain.
- The release workflow's publishing job requires the protected `release`
  environment.
- `branding` installs the product badge for Greetings at
  `/usr/share/benmoussa/greetings/workstation-logo.png` instead of the GDM logo.
- `gnome` drops `gdm3` from its declared package set.
- `developer` no longer owns the `scripts` group or installs Scripts; the
  `apps` role owns `/usr/bin/scripts`.
- `common` declares `common_unattended_mail` and
  `common_unattended_mail_report` in its argument contract; unattended,
  reboot-check and smartd wording no longer claims the product has no mail
  path.

### Fixed

- Workstations without the GTK LibreOffice backends or their language pack no
  longer open LibreOffice without the workstation integration or UI language.

## [0.8.2] - 2026-12-16

### Fixed

- `common`: the apt refusal template loops over
  `common_refused_packages_effective`, so on Debian 13 `glycin-loaders` is
  written to `/etc/apt/preferences.d/90-workstation-refused.pref` as the
  converge's `apt-cache policy` read-back already requires.

## [0.8.1] - 2026-12-15

### Changed

- `plymouth`: the boot splash keeps the fixed emerald badge and stops rotating
  it: `rotate_img`, `update_glow_anim`, the animation constants and counters
  and the boot progress globals are removed, and the refresh callback is empty
  while `Plymouth.SetRefreshFunction` stays registered so Plymouth still
  updates the screen.
- The README and PRESENTATION present the product without a release version,
  versioned release asset names or a dated compliance snapshot; the gate no
  longer requires the README to carry the current version.
- The docs match the implementation: accurate gate, log and release notes,
  GDM configuration path and reboot conditions, weighted OpenSCAP score
  explanation, the Git role and screenshot licence; template rationale comments
  are recorded in `AGENTS.md`, and the README no longer embeds stale screenshots
  or static compliance badges.
- `assets`: the Bitcrafts lockups, bright and mark logo exports, extra logo
  sizes and transparent placeholder are removed; the project carries only the
  wallpaper pair, GDM logo, GRUB image and Plymouth theme, all
  `GPL-2.0-or-later`.
- `hardening`: a drop-in for `smartmontools.service` sets `smartd_opts=` empty
  (`hardening_smartd_unit_dropin_dir`, `hardening_smartd_unit_dropin`) and the
  effective unit environment is read back, so systemd no longer warns about the
  referenced-but-unset variable; `PRESENTATION.md` records that the `augenrules`
  old-style watch warning is a performance advisory and `auditctl -s`
  `failure 1` is the audit failure mode, not a failed rule.

## [0.8.0] - 2026-12-14

### Added

- `branding`: the default visual set uses the default flat marks and the
  branded dark and light wave wallpapers; `branding_wallpaper_light_source`
  installs the light-scheme wallpaper beside the dark-scheme one, GRUB and
  Plymouth carry the new mark and background, Plymouth keeps the default mark,
  and the branding visuals and the Plymouth theme are `GPL-2.0-or-later`.
- `hardening`: `hardening_grub_password` (`hardening_grub_superuser` and
  `hardening_grub_password_script` accompany it) derives the PBKDF2-HMAC-SHA512
  hash into `/etc/grub.d/01-password`, marks the generated boot menu entries
  `--unrestricted` so an unattended boot does not prompt while editing and the
  GRUB console still require the password, and reads both back from
  `/boot/grub/grub.cfg`.
- `branding`: `branding_grub_gfxmode` declares `GRUB_GFXMODE` (default
  `1920x1080x32,1024x768x32,auto`) and reads the generated `set gfxmode` line
  back, so the UEFI GOP default no longer forces the menu to 800x600.
- `branding`: the dark- and light-scheme wallpapers carry the product name,
  `GNOME · WAYLAND` and `DEBIAN · SYSTEMD`, and the GRUB image carries the same
  subtitle lines.
- `security`: `pam_pwhistory` is bound to the declared history depth with
  `enforce_for_root` and sshd advertises `MaxStartups 10:30:60`.
- `hardening`: `/tmp` is mounted `noexec`, the `atm` and `can` protocols are
  blocked, the audit rules match the server edition and the ANSSI watch rules,
  and `/var/log/faillock` and `/var/log/sudo.log` are created before the rules
  load.

### Changed

- `gnome`: the desktop is an explicit package set equivalent to `gnome-core`
  and `task-gnome-desktop` without Loupe; the two metapackages are retired,
  Papers and Showtime are installed and Evince/Totem/Loupe are removed. EOG is
  the declared image viewer and the default handler for image MIME types.
- `common`: `glycin-loaders` is retired and refused on Debian 13 and kept on
  Debian 14 forky where `libgdk-pixbuf-2.0-0` depends on it;
  `low-memory-monitor` is added on Debian 13 only.
- `keyboard`: GRUB loads the declared keymap through `at_keyboard`, keeping
  `console` as the fallback input, and reads the input and keymap lines back
  from `/boot/grub/grub.cfg`.
- `dconf`: `picture-uri` takes the light-scheme wallpaper and `picture-uri-dark`
  the dark-scheme one, matching GNOME's colour-scheme selection.
- `identity`: `/etc/issue` no longer prints the kernel release.
- Unprivileged user namespaces stay enabled for containers and Flatpak; the
  image viewer no longer relies on them.

### Fixed

- `branding`: the SVGs name Inter before the DejaVu Sans fallback, the light
  wallpaper subtitles use forest-700 at 0.92 opacity for at least 5.99:1
  contrast, and `display` uses `#020d09` behind the greeter to match `dconf`.

### Removed

- `common`: `rsync` is removed.

## [0.7.0] - 2026-12-11

### Changed

- The repository gate runs on Scripts 0.7.1. The 0.7.1 launch guard refuses
  Python shebang targets, so the gate keeps the checks that need no Python
  program: tree, secrets, roles, archive, reuse, shellcheck and self. The
  playbook syntax, `ansible-lint`, `yamllint`, `reuse lint`, `ansible-test
  sanity` and the collection build run in the CI shell. The gate's `archive`
  check reads the shell-built `dist/` tarball: run `ansible-galaxy collection
  build --output-path dist` before `gate self`.
- The release tooling writes and verifies the `SHA256SUMS` digests in-process;
  the release workflow keeps the real `sha256sum -c` as a shell step.

### Removed

- The `coding_agents` role and its `coding_agents` tag are removed: no site
  installs a coding agent. Users install the OpenCode CLI and desktop
  themselves and own `$HOME/.opencode` and `~/.config/opencode`; the Studio
  collection owns `/etc/opencode`. The role's `/etc/opencode/opencode.json`
  and `/etc/profile.d/10-opencode.sh` cleanups go with it, and the
  `coding_agents_*` variables are gone. A site removes those variables and the
  `coding_agents` tag from its inventory and any `--tags` run.

## [0.6.2] - 2026-12-11

### Changed

- `security` replaces the client askpass with the GCR session agent. The client
  drop-in names `IdentityAgent /run/user/%i/gcr/ssh`, so `ssh` unlocks the
  private key through `gcr-prompter`, whose "Automatically unlock this key
  whenever I'm logged in" checkbox saves the passphrase in the login keyring:
  that is how a key-only account works without typing the passphrase again.
  `gcr` and `gcr4` are installed; the session starts `gcr-ssh-agent` from the
  package's own user socket unit, so the role writes no unit and runs no
  `ssh-add`. `IdentityAgent` overrides `SSH_AUTH_SOCK`, which leaves root and
  an account with no session without an agent; the role catalog records the
  limit.
- The role reads its own change back: the two programs the packages ship must
  be executable, the removed packages must be absent, and `ssh -G` must report
  the socket for the human account.

### Removed

- `security` no longer installs `ssh-askpass`, `ssh-askpass-gnome` or
  `ssh-askpass-fullscreen`, and removes them where an earlier release
  installed them. A client askpass overrides the agent prompt, shows the
  Seahorse window and never saves the passphrase. `SSH_ASKPASS` is never
  written, and the gate refuses it in the role.
- `security_ssh_client_askpass_packages`, `security_ssh_client_askpass_withdrawn`
  and `security_ssh_client_askpass_effective` are gone; a site deletes them.
  `security_ssh_client_agent_packages` and `security_ssh_client_askpass_absent`
  replace them.

## [0.6.1] - 2026-12-11

### Fixed

- `security` reads the effective `sshd -T` port by value instead of matching the
  keyword case: OpenSSH 10.4 dumps directives in mixed case (`Port 22` where
  10.0 printed `port 22`), which failed the play on Debian 14 forky although
  the daemon listened on the declared port. A longer port no longer satisfies
  the declared one. The gate's roles check refuses a case-sensitive comparison.
- `printing` and `display` edit a package conffile (`/etc/cups/cupsd.conf`,
  `/etc/gdm3/daemon.conf`) only when it exists under `--check`, so a check run
  on a host whose package is not installed yet reaches the rest of the play
  instead of stopping at the missing file. A real run is unchanged: the package
  installs the file first, and `printing` still fails loudly when it is absent.
- `common_unattended_upgrades_enabled: false` disables and stops
  `apt-daily.timer` and `apt-daily-upgrade.timer` and writes
  `APT::Periodic::Update-Package-Lists "0"`, so a host that updates by hand no
  longer runs a refresh at boot. A disabled timer stays disabled across an
  `apt` upgrade: the postinst re-enables it only while the link it recorded at
  install time still exists. `true` enables and starts both timers, so the
  switch holds in both directions.

### Added

- The README records the base the product was converged on, the mitigation
  classes the kernel reports and why the base move changes none, the defaults
  the product leaves alone, the knobs the site owns, and the reference
  machine's measurements.

## [0.6.0] - 2026-12-10

### Added

- Debian 14 (forky) is a supported base beside Debian 13 (trixie). The play
  reads `/etc/debian_version` once, accepts the numeric major (`13.8`, `14.0`)
  and the codename marker (`forky/sid`), and sets `identity_debian_major` and
  `identity_debian_release_name` for every role. `identity_debian_suite`
  (`stable` or `testing`, default `stable`) is the site's declaration; a
  machine whose marker names another suite, `12.4`, `sid` and `bookworm/sid`
  are refused with a sentence naming both values.
- `developer_dotnet_enabled` installs the .NET 10 SDK outside the developer
  groups: Microsoft's official repository where the major is published (13),
  and the vendor `dotnet-install.sh` with a pinned SHA-256 on 14, then
  `dotnet --list-sdks` is read back.
- `common_unattended_upgrades_enabled` (default true) writes
  `APT::Periodic::Unattended-Upgrade "0"` when false: Debian 14 has no
  `-security` suite, so the security-only origin list installs nothing.

### Changed

- `audio` withdraws `gstreamer1.0-vaapi` and `security` withdraws
  `ssh-askpass-fullscreen` on Debian 14, where Debian no longer ships them; each
  role installs its declared list minus a per-major map.
- The `dotnet` developer tool group is gone: a site that still declares it is
  refused with a sentence instead of installing nothing silently.
- `display` reads the greeter's logo and wallpaper back from GDM's compiled
  dconf database through the `Debian-gdm` profile, and reloads GDM to compile a
  changed setting instead of restarting the display manager and ending the
  autologin session. The keyfile grep proved only the input.
- The play refuses ansible-core older than 2.20 on Debian 14, whose target
  Python is 3.14; 2.19 targets Python 3.8 to 3.13. The collection's
  `meta/runtime.yml` floor stays `>=2.19.0` for trixie.

### Migration

- Declare `identity_debian_suite` on every host, remove `dotnet` from
  `developer_tools`, and set `developer_dotnet_enabled` where the SDK is wanted.

## [0.5.7] - 2026-12-04

The `v0.5.6` tag names the pre-bump commit and produced no release: its
content shipped in `0.5.7`.

### Changed

- `meta/runtime.yml` bounds `requires_ansible` to `>=2.19.0,<2.23.0`, the range
  CI tests (2.19–2.22); an unlisted newer core is refused instead of assumed.

### Fixed

- `security` declares `Compression no` in the sshd drop-in, so the desktop
  matches the servers: compression is a per-session oracle on
  attacker-influenced plaintext and a CPU cost on a LAN.

## [0.5.5] - 2026-12-02

### Added

- `resolver`: `resolver_global_dns` is the stub's global scope. The link's own
  servers are global only while the link has no owner pushing them
  (`boot`/`boot_pending`), never under `verify`/`live`; the role reads the split
  back (`resolvectl domain` carries no `~.`, the link carries the declared
  servers with or without their DoT name, and the global scope carries
  `resolver_global_dns`).
- `network`: `network_routing_domains` reaches the boot keyfiles, the
  hand-over/adopted profile and the running profile; `network_boot_dns` reaches
  the boot keyfile and the hand-over/adopted profile. The role maintains the
  profile it manages (`network_profile_managed: true`, the default), updates and
  re-applies it, clears domains the site withdrew, and only verifies a site
  profile; empty keeps the link as the catch-all.

## [0.5.4] - 2026-12-02

### Added

- GNOME Seahorse (Passwords and Keys) is part of the declared applications:
  `applications_packages` installs `seahorse` next to GNOME Secrets, and the
  password and key manager ships in the application grid. Measured on Debian 13
  (trixie): `seahorse` is 47.0.1-2 and ships
  `/usr/share/applications/org.gnome.seahorse.Application.desktop`.

### Fixed

- The `printing` role is idempotent on Debian 13: it enables and starts
  `cups.socket`, the socket-activated unit that starts `cupsd` on demand,
  instead of `cups.service`, whose `cupsd` exits on its own idle timeout while
  socket-activated (`IdleExitTimeout 60` in `/etc/cups/cupsd.conf`), leaving
  the unit inactive on a converged host. Measured on a
  converged trixie host: `systemctl is-enabled cups.service` answers `enabled`
  (rc 0) while `systemctl is-active cups.service` answers `inactive` (rc 3), so
  the old task reported a change on every converge; `cups.socket` is `enabled`
  and `active`, `cups.path` is `active` and `lpstat -r` answers
  `scheduler is running`.

## [0.5.3] - 2026-12-01

### Added

- `hardening` exposes `kernel.perf_event_paranoid` as
  `hardening_perf_event_paranoid` (default 3) and reads the running value back:
  the product refuses unprivileged performance sampling unless a site declares
  1, and the value the site declares is the one the assert holds.

### Changed

- The `network` boot-address contract describes the two-play hand-over: the
  network play runs on the inventory `ansible_host`, and the desktop play
  connects at the declared boot address only when the boot proof holds.
- The no-comments convention names the `roles/*/templates/*.j2` comments as
  shipped configuration, like a `content:` block.
- `CONTRIBUTING.md` states the ansible-lint floor (26.11.0) and the gate
  compares it to every `ansible-lint` pin in the CI workflow.

### Fixed

- The gate refuses a task that notifies the audit clear without the state read
  before it, and pins the GRUB read-back and its zero-count assert.
- The gate pins the full boot-connect guard and parses the play-level `vars`
  mapping inline, block and quoted; a play-level `ansible_host` override fails.
- The gate pins the user-namespace fact to the network play and the nftables
  read-back task, its condition and its message.
- `security` renders an empty nftables state as `unknown` in the fail message
  instead of an empty pair.

## [0.5.2] - 2026-12-01

### Changed

- The current documentation and the firewall contract no longer point at the
  `virtualization` or `container` products; the CHANGELOG keeps the release
  history of their removal.

### Fixed

- `hardening` queues the audit state read and the clear directly from every
  rule task: a clear notified by the reload handler ran after `augenrules
  --load` had loaded the immutable rules and failed with `auditctl -D` rc 255
  on a fresh host. The handlers run read, clear, reload, and the gate asserts
  that order.
- `hardening` replaces every Debian GRUB title form with the product title
  (`hardening_grub_title`, `Workstation Edition`): Debian 13.8 writes
  `OS="${GRUB_DISTRIBUTOR}"` and `OS=GNU/Linux`, so the old replace matched
  nothing and the boot menu kept the `GNU/Linux` suffix. The gate applies the
  role's regexp to the three shipped forms.
- The desktop converge reboots right after the network role when the boot
  hand-over runs, before the desktop apt roles, and then reconnects at the
  declared address; the no-reboot path keeps the inventory address and still
  reaches the desktop roles.
- The unprivileged user namespace assert derives its expected value in the
  network play, so the desktop play no longer templates a hardening role
  default that is absent from its play.
- `security` starts the nftables unit and reads the running state back: the
  unit drop-in restarts the service and the post-boot check proves the table
  after a reboot.

## [0.5.1] - 2026-11-27

### Added

- `security` installs `ssh-askpass`, `ssh-askpass-gnome` and
  `ssh-askpass-fullscreen`, so an ssh or git call with no terminal can ask for
  a passphrase. `SSH_ASKPASS` is not written: OpenSSH 10 falls back to
  `/usr/bin/ssh-askpass`, and `environment.d` is not read by `login`, `su` or
  `sshd`.
- `git` writes the system Git defaults (`init.defaultBranch=main`,
  `user.useConfigOnly=true`, `fetch.prune`, `pull.rebase`,
  `push.autoSetupRemote`, `color.ui`) and the human account's
  `user.name`/`user.email` when the site declares them. Each key is written and
  read back; no whole-file template overwrites the site's own settings.
- `security` offers an opt-in bounded agent cache
  (`security_ssh_client_add_keys_to_agent`, empty by default): a value such as
  `8h` writes `Match localuser` + `AddKeysToAgent`, so only the human account
  caches a key; a service account never matches.
- `security` never retires a client drop-in named in
  `security_ssh_client_kept` (default empty): a site's `50-site.conf` stays in
  place, and the site accepts that it sorts before `99-workstation.conf`. A
  foreign file that is not listed is still retired.

## [0.5.0] - 2026-11-26

### Changed

- `coding_agents` installs OpenCode at the vendor's latest release on every
  converge, as the human account, with the vendor installer's
  `--no-modify-path`. The install task compares the installed version before
  and after the install and reports changed only when it moves, so a second
  converge with no new release prints `changed=0`. The installer is deliberately
  unpinned: the product accepts the vendor's latest release without a checksum,
  by owner decision.

### Removed

- `coding_agents` writes no configuration file and no PATH drop-in: the
  machine-wide `/etc/opencode/opencode.json`, the
  `/etc/profile.d/10-opencode.sh` drop-in, `coding_agents_opencode_config` and
  its path variables are gone. The account owns `~/.config/opencode`, its shell
  files and its PATH; `/etc/opencode/skills` is never touched. A host where the
  role is enabled removes the two files the previous release wrote.
- `coding_agents_opencode_version`, `coding_agents_opencode_install_sha256`,
  `coding_agents_opencode_reinstall` and the installer cache are removed with
  the pin.

## [0.4.2] - 2026-11-24

### Changed

- The firewall accepts IPv6 sources: SSH, mDNS, the extra services and the
  forward flows render `ip6 saddr` (or `ip6 nexthdr`) when the site declares an
  IPv6 CIDR; `ip saddr` alone rejected the ruleset. A port or protocol without
  sources is opened on both families, as a port already was.
- The Avahi and mDNS switches are asserted together at the end of the play: a
  site that disables one without the other fails instead of opening 5353 with
  no responder, or running a daemon no packet reaches.
- `power` covers `suspend-then-hibernate`: the sleep drop-in sets
  `AllowSuspendThenHibernate` with the same switch, the target is masked and
  read back, and logind's answer is checked in `disabled` mode.
- `power` replays a failed initramfs rebuild: a marker records the device the
  image was built for, and the role asks for the handler again when the marker
  disagrees.
- A switch back to `disabled` removes the role's OWN resume file (the SPDX one)
  and rebuilds the image; the installer's file stays.
- `power_grub_default` follows `hardening_grub_default`, and the gaming userns
  drop-in path follows `gaming_userns_sysctl`.
- `performance_observe_packages`' description no longer carries a stray
  `- ethtool`; the identity comment no longer cites `0.1.0`; the README's
  `Project status` states the current release and the known limits.

## [0.4.1] - 2026-11-24

### Added

- The GNOME Add Printer panel lists the network printers and the human account
  can add one: Avahi runs, mDNS (UDP 5353) is accepted from the site's
  `security_ssh_sources`, the CUPS `dnssd` backend enumerates, and the account
  is in `lpadmin`. The legacy `cups-browsed` stays purged (CVE-2024-47176); the
  modern backend does the discovery. No printer is declared in the site.

### Changed

- `common` no longer masks Avahi (`common_avahi_enabled: true`): the unit, the
  socket, the systemd alias and the D-Bus activation file are live. The
  location service's GPS-over-mDNS source stays off.
- `security` opens mDNS 5353 from `security_ssh_sources`
  (`security_mdns_enabled: true`).
- `printing` installs `avahi-daemon` and adds the human account to `lpadmin`;
  `desktop` declares `lpadmin` in its default group set.
- A site whose `security_ssh_sources` is empty (SSH anywhere) must decide mDNS
  too: `security_mdns_sources_anywhere: true`, or `security_mdns_enabled:
  false`. An empty `security_mdns_sources` fails the converge otherwise.

### Security

- Avahi and mDNS are a deliberate surface for the printer discovery, and
  `lpadmin` is CUPS's `SystemGroup`: the account can add, modify and remove the
  local queues and their device URIs. A site that refuses sets
  `common_avahi_enabled: false` and `security_mdns_enabled: false` together.

## [0.4.0] - 2026-11-24

### Added

- The `power` role declares the power policy. Hibernation is disabled by
  default: the sleep drop-in sets `AllowHibernation=no` and
  `AllowHybridSleep=no`, `hibernate.target` and `hybrid-sleep.target` are
  masked, and the role proves the result by reading `CanHibernate` from logind
  and by a `systemctl hibernate` that must fail. An `enabled` site must declare
  `power_resume_device`; the role writes
  `/etc/initramfs-tools/conf.d/resume` and notifies `update-initramfs -u`.
- `power` refuses to enable hibernation before the running kernel was booted
  with `resume=<device>`. The kernel line is `hardening`'s
  (`hardening_kernel_cmdline`), and the role reads it instead of editing GRUB.
  The console proof (a real hibernate and resume) is the only proof, and the
  role says so.

### Changed

- Unprivileged user namespaces are enabled on the workstation by default
  (`hardening_unprivileged_userns_clone: 1`). GNOME's default applications need
  them: Loupe's glycin loaders spawn `bwrap`, which a host with
  `kernel.unprivileged_userns_clone=0` refuses. Measured on the laptop
  (2026-11-24): `bwrap` answers "No permissions to create a new namespace",
  Loupe logs a decoding error then opens its failure window; with 1, the loaders
  start and Loupe reports no decoding error. A site sets 0 to close the kernel
  surface and accepts that Loupe and Flatpak-based applications stop working;
  `gaming_enabled: true` keeps them at 1 for Steam.
- The screen blank delay is the account's. `/org/gnome/desktop/session/idle-delay`
  is no longer locked; the system default is 15 minutes (`dconf_idle_delay:
  900`), and an account may choose another value or Never. The screen lock and
  the suspend policy stay locked. Measured on the laptop (2026-11-24):
  `gsettings writable` was false with the lock and 300 s; after unlocking and
  `dconf update`, it is true and the value is 900 s.
- The role now refuses a lock file it does not declare in
  `/etc/dconf/db/local.d/locks` (a leftover from a previous layout could lock a
  key the product leaves to the account) and reads the screen-policy lock file
  back to prove `idle-delay` is not in it.

### Security

- Hibernation writes the whole memory image, including every secret the host
  holds at that instant, to a swap this product does not encrypt. It is off by
  default and never presented as a security property; enabling it is the site's
  documented trade-off. The role creates, converts, formats and encrypts no
  swap.
- The cost of refusing unprivileged user namespaces is now stated where it is
  decided: the sysctl file names Loupe/glycin and Flatpak-based applications,
  not only rootless containers. The final value is asserted at the end of the
  play, after the `gaming` role's override. The AppArmor transition stays
  enforced but was measured ineffective on Debian.
- The idle blank is the account's choice: the screen-lock and suspend keys stay
  locked, but choosing Never disables the idle trigger, so the session is not
  locked by inactivity. The product default is 15 minutes.

## [0.3.1] - 2026-11-21

### Removed

- `gnome-tweaks` and `gnome-shell-extension-prefs` leave the product: Tweaks'
  Shell panel is the extension switcher the locked policy refuses, and its other
  knobs are declared by `dconf`. Both join the `common` absent list, and apt is
  told to refuse them: a `Pin-Priority: -1` preference makes `apt-get install`
  answer "no installable version" (rc 100) instead of reinstalling them, while a
  `dpkg -i` stays the root operator's escape hatch. The `gnome-extensions`
  command is shipped by `gnome-shell` itself and cannot be removed without the
  shell; `disable-user-extensions` and `allow-extension-installation` stay
  locked, so it has nothing to switch on.
- Tweaks and the Extensions app leave the application grid's System folder.

  The `applications` list and the apt refusal must land in the same release: a
  host that runs a collection still declaring `gnome-tweaks` would ask apt to
  install a package the refusal forbids, and the `applications` role would fail
  there. A site that keeps Tweaks sets `common_refused_packages: []` and removes
  it from `common_absent_packages`; the refusal file is then removed instead of
  being left behind.

### Changed

- The extension set is empty and no longer described as four. GNOME Shell 48
  (Debian 13, `gnome-shell 48.7`) has no StatusNotifier/AppIndicator host of its
  own. Measured on the laptop, 2026-11-21: `gdbus … IsStatusNotifierHostRegistered`
  answers `ServiceUnknown`, `dpkg -L gnome-shell` carries no such code, no D-Bus
  service file provides the watcher name, and the only provider on the host is
  the disabled `ubuntu-appindicators@ubuntu.com` extension. A tray is therefore a
  site's explicit decision, never a default, and an application must work
  without one: closing it quits.

### Fixed

- `common` now names an installed extension package at the next converge, and
  proves the apt refusal twice: the `-1` priority is read from apt's version
  table and `apt-get -s install` must answer "no installable version". Drift is
  reported instead of being discovered in a session.
- `dconf`: the keyfile header claimed "four extensions" and "four keys" while the
  declared set has been empty since 0.3.0 and the lock file carries three keys.

## [0.3.0] - 2026-11-20

### Removed

- The optional `virtualization` role (libvirt/virt-manager, rootless Podman) is
  gone from the workstation edition. The `virbr*` and `libvirt_nat` rules, the
  `virt-manager` favorite, `qemu-guest-agent` and the `62-podman-userns.conf`
  drop-in go with it.

### Changed

- No GNOME Shell extension is shipped, enabled or installable: the four
  `gnome-shell-extension-*` packages are removed by the `common` absent list,
  `applications_extension_uuids` and `dconf_extensions` are empty, and
  `disable-user-extensions` / `allow-extension-installation` stay locked.

### Security

- The sshd drop-in declares `RequiredRSASize 2048` and the algorithm lists:
  MACs, ciphers, KEX, host-key and public-key algorithms no longer fall back to
  Debian's defaults that still admit `hmac-sha1`, `umac-64` and 1024-bit RSA.
- The `common` absent list now removes `htop`, the Java runtime and the Commons
  Collections 3 gadget that `libreoffice`'s Recommends pulled in; the office
  suite stays.

### Fixed

- `network`: the invalid `wifi.cloned-mac-address` key is removed (the
  NetworkManager warning and the silent no-op go with it).
- `dconf`: `disable-user-extensions=true`; the four declared extensions can no
  longer be switched off by the account.

## [0.2.1] - 2026-11-20

No `v0.2.1` tag exists: the changes below shipped in `0.3.0`.

### Security

- The nftables drop-in now clears `ExecReload` as well as `ExecStart`. The
  distribution's reload loaded only `/etc/nftables.conf`, whose `flush ruleset`
  removed the product table; a `systemctl reload nftables` now fails instead of
  leaving the workstation without its firewall.

### Fixed

- The Scripts release lookup runs in check mode. `uri` does not execute in a
  dry run, so the registered result carried no `json` and the fact task failed
  before the remaining roles were reached; the downloads stay guarded.
- The dry run reaches the end: the OpenCode installer fetch and read-back are
  guarded, the boot proof ends in check mode, a `find` on a drop-in directory
  the role has not created yet is skipped from a remote `stat` instead of
  warning, and the greeter background file is created when a dry run cannot get
  it from the package.

## [0.2.0] - 2026-11-20

### Fixed

- The Plymouth LUKS password bullets no longer overlap. The dot asset carried a
  17x17 px disc on a 10.5 px step, so consecutive bullets cut into each other;
  it now keeps the 10x10 px upstream geometry at +6+5, which leaves a gap and
  restores the field's proportion.

### Security

- The SSH client now reads a system-wide drop-in
  (`/etc/ssh/ssh_config.d/99-workstation.conf`) that clears `IPQoS` and restricts
  KEX, ciphers, MACs, host keys and user key algorithms. Debian's
  `openssh-client` 10.0p1 marks sessions DSCP EF, and on the measured 2026-11-19
  path every EF SYN was dropped: `ssh -T git@github.com` timed out while
  `IPQoS=none` authenticated. The drop-in applies to every account without a
  file in any home; a user's `~/.ssh/config` is read first and can still
  override it.
- Compatibility: an ECDSA-only host key, an ECDSA user key or a legacy
  `ssh-rsa`/CBC/CTR-only peer is refused. SSH certificate authentication is
  refused too: the lists carry no `*-cert-v01@openssh.com` name. A site that
  needs one of them overrides the `security_ssh_client_*` lists.
- The workstation password quality policy now matches the server's: `minlen`
  14, `minclass` 4, `maxsequence` 3, `difok` 2, `dictcheck` 1, `enforcing` 1 and
  `enforce_for_root`. `libpam-pwquality` and the `common-password` line were
  already in place; the template was the weaker half.

## [0.1.0] - 2026-11-18

### Added

- The Ansible collection `benmoussa.workstation` and its 0.1.0 release.
- The desktop baseline: common, identity, journald, keyboard, hardening,
  performance, network, resolver, time and security.
- The GNOME desktop on Wayland: gnome, desktop, dconf, applications, developer,
  coding_agents, fonts, audio, printing and display.
- The boot experience: the emerald branding set, the GRUB image and the
  Workstation Plymouth theme.
- The opt-in gaming stack and the declared developer tool groups.
- An optional local virtualization stack (`virtualization_enabled`):
  libvirt/virt-manager and rootless Podman, with the default NAT network,
  storage pool, user socket and subordinate IDs. No VM or container is created.
- The example inventory with documentation values only (TEST-NET-1).
- The repository gate, the CI workflow and the release workflow.

### Changed

- The default displayed name is `Workstation Edition`; a site overrides
  `identity_name` and the related identity variables.
- The default visual set uses the emerald palette, including the Plymouth
  splash.
- The `alsa-utils` restore workaround is opt-in (`audio_fix_alsa_restore:
  false`): it is enabled in the site `host_vars` of the machine that shows the
  two udev warnings, and a host without the package or the rule is not a
  failure.
- VLC is installed by default and declared as the default handler for the video
  and audio MIME types the workstation ships.
- Shotwell and `shotwell-common` are retired: GNOME's Loupe is the image viewer,
  and the second organizer has no product use.
- VSCodium is no longer installed by default: the `applications` role retires
  the old package and repository, and the `developer` role installs VSCodium
  only when `vscodium` is selected in `developer_tools`.
- `dbus-broker` serves the system bus and the systemd user manager by default
  (`performance_dbus_provider: broker`), as in the Server collection;
  `dbus-daemon` is the rollback. The `dbus-daemon` binary stays installed for
  the accessibility bus and `dbus-run-session`. Measured on a GNOME/Wayland
  session: no failed unit, the shell extension interface and the portals up.
- Avahi is fully retired: besides the masked unit, its unit alias and its
  D-Bus activation file are closed, so no client's request reaches systemd and
  the bus no longer logs an activation failure at boot. The location service's
  network-NMEA source is declared off, since it fetched a GPS over mDNS.
- The `virtualization` role declares `kernel.unprivileged_userns_clone=1` for
  rootless Podman, in a drop-in that loads after the hardening file, and reads it
  back; the libvirt network and pool are read in the C locale so a translated
  `virsh` is not mistaken for an inactive network.
- The Wi-Fi key is always derived from the passphrase: a password that happens
  to look like 64 hex characters is still a passphrase, and sending it verbatim
  made the access point refuse the association. A site that holds a real derived
  key says so with `network_wifi_psk_is_derived: true`. The ifupdown backup is
  written with the derived key, never the passphrase.
- A declared address is proved by the boot that uses it: with
  `network_boot_address` declared and `workstation_reboot_after: true`, the
  playbook flushes its handlers, reboots once the link is handed to
  NetworkManager, reconnects at the declared address and fails on a DHCP lease.
  Nothing reboots unless the site asks for it.
- GRUB's menu title is the product's, not Debian's: `hardening` replaces the
  `GRUB_DISTRIBUTOR` literal and rebuilds the menu, then reads the result back.
- The `security` role declares the libvirt bridge DHCP/DNS/forward/NAT rules
  when `virtualization_enabled`; `virtualization` requires `security` in the
  play. The `desktop` role adds the `systemd-journal` group for GNOME Logs, and
  `dconf` declares the application-grid folders.
- The Plymouth theme shows one emerald W: the static `logo.png` duplicate behind
  the rotating badge is removed from the script and from an installed theme.
- The `developer` role gains the opt-in `scripts` group: it installs the latest
  published Scripts interpreter from the project's public GitHub release, after
  verifying the release `SHA256SUMS`.

### Security

- The firewall is default-deny and sshd is hardened.
- The Wi-Fi keyfile is root-only and the interface is owned by NetworkManager.
- The session is Wayland-only, with GDM's policy in a drop-in.

[0.10.2]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.10.2
[0.10.1]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.10.1
[0.10.0]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.10.0
[0.9.3]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.9.3
[0.9.2]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.9.2
[0.9.1]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.9.1
[0.9.0]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.9.0
[0.8.2]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.8.2
[0.8.1]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.8.1
[0.8.0]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.8.0
[0.7.0]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.7.0
[0.6.2]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.6.2
[0.6.1]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.6.1
[0.6.0]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.6.0
[0.5.7]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.5.7
[0.5.5]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.5.5
[0.5.4]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.5.4
[0.5.3]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.5.3
[0.5.2]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.5.2
[0.5.1]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.5.1
[0.5.0]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.5.0
[0.4.2]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.4.2
[0.4.1]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.4.1
[0.4.0]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.4.0
[0.3.1]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.3.1
[0.3.0]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.3.0
[0.2.0]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.2.0
[0.1.0]: https://github.com/benmoussa-younes/workstation/releases/tag/v0.1.0
