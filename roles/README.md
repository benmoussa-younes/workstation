# Role catalog

Every behaviour of this product is one role, listed here once. A role carries
no README of its own. The catalog is the single list of roles; a new role is
added to this table in the same change that creates it.

| Role | Concern | Status |
|---|---|---|
| `common` | The package baseline, the periodic security upgrades (`common_unattended_upgrades_enabled`: true enables and starts the `apt-daily` timers; false disables and stops them and zeroes both periodic keys, for a base with no security suite) and the configuration directories. The server's list minus the server-only removals; Shotwell, `shotwell-common`, `eog`, `gnome-core` and `task-gnome-desktop` are retired (Loupe is the image viewer), and Avahi runs for the mDNS printer discovery (the location service's GPS-over-mDNS source stays off). `glycin-loaders` stays installed on both releases: Loupe needs it on Debian 13 and `libgdk-pixbuf-2.0-0` depends on it on Debian 14. No GNOME Shell extension, extension switcher or Tweaks: the packages are purged, and an apt `Pin-Priority: -1` makes apt refuse to install `gnome-tweaks`, `gnome-shell-extension-prefs` and `eog` again. | implemented |
| `identity` | The product's name on the machine: os-release, `/etc/issue`, the login banner, the machine identity. `identity_product` is `workstation-gnome`; `identity_debian_suite` (`stable` or `testing`) is the suite the play proves against `/etc/debian_version`. | implemented |
| `journald` | The journal's size and retention. | implemented |
| `keyboard` | The console keyboard, and GRUB's copy of it. The GRUB keymap is loaded through `at_keyboard` with `console` kept as the fallback input, and both the input line and the `${prefix}` keymap path are read back from `/boot/grub/grub.cfg`. | implemented |
| `hardening` | The server's kernel and system hardening, without the Bluetooth core blacklist; `bnep` stays blacklisted and `rfcomm` is available for HFP/SAP/OBEX. It adds the desktop's kernel line (`splash`) and an optional console shell. The `/tmp` drop-in is derived from fstab, with the live options as the fallback when no fstab entry declares the mount. Unprivileged user namespaces are enabled for Loupe's glycin loaders, containers, Flatpak-based applications and other programs that rely on them. A site closes them with `hardening_unprivileged_userns_clone: 0`, except `gaming_enabled: true`, which keeps them at 1 for Steam. The boot menu title is `hardening_grub_title` (`Workstation Edition`), replaced in Debian's `10_linux` and read back. A declared `hardening_grub_password` is hashed into `/etc/grub.d/01-password`, the menu entries are marked `--unrestricted`, and both are read back from `/boot/grub/grub.cfg`. A `smartmontools.service` drop-in declares `smartd_opts=` empty so the unit has no referenced-but-unset variable, and the effective unit environment is read back. | implemented |
| `performance` | The server's declared tuning, with `dbus-broker` as the system and user-manager bus provider and Debian's `dbus-daemon` as the rollback. | implemented |
| `power` | Hibernation, hybrid sleep and suspend-then-hibernate disabled by default: the sleep drop-in, the masked targets and the logind read-back (a refused `systemctl hibernate`). `power_hibernation: enabled` is the site's explicit acceptance of the unencrypted-swap risk; it writes the initramfs resume file, replays a failed rebuild, and refuses a host whose running kernel was not booted with `resume=`. It never creates, converts, formats or encrypts a swap and never writes GRUB. | implemented |
| `network` | The link, owned by NetworkManager: a `systemd-networkd` host is handed over from a detached oneshot. The boot keyfile and the running profile carry the domains the link claims (`network_routing_domains`); the role maintains its own profile (`network_profile_managed: true`, the default), updating and re-applying it and clearing domains the site withdrew, and only verifies a site profile. The boot-mode keyfile takes a declared static address and DNS, refuses a reboot with neither resolver, and carries the Wi-Fi key derived from the passphrase. | implemented |
| `resolver` | The stub resolver: `resolver_global_dns` is the global scope for the names the link does not claim and is unset when empty; under verify/live the link's servers stay on the link, and `resolver_fallback_dns`, when declared, answers the rest. | implemented |
| `time` | Exactly one time daemon, and the declared timezone. | implemented |
| `gnome` | An explicit GNOME desktop package set equivalent to `gnome-core` and desktop task dependencies, the product's only desktop; Papers and Showtime are installed before the package set, Evince and Totem are retired, and Loupe is declared by `applications`; `low-memory-monitor` is added on Debian 13 only; a Wayland session must exist. | implemented |
| `desktop` | The human account's desktop groups (including CUPS's `lpadmin`), its canonical locale (written through Debian's `/etc/default/locale` symlink) and the Bluetooth daemon. The account itself is a precondition. | implemented |
| `dconf` | The profile-wide GNOME policy, as data: appearance, wallpaper, screen lock, privacy, no shell extension (the set is empty and locked), favorites and the application-grid folders (Utilities, System, Media, Office, Graphics, Internet). The light-scheme wallpaper goes to `picture-uri` and the dark-scheme one to `picture-uri-dark`; the colour scheme itself stays the account's choice. The folders are the grid's initial state; an account's arrangement lives in `app-picker-layout` and is reset to rebuild it. The screen blank delay is the account's (15 minutes default); choosing Never disables the idle blank and lock, while the screen lock and the suspend policy stay locked. | implemented |
| `applications` | The declared applications (Ptyxis, LibreOffice, Evolution, Inkscape, GIMP, GNOME Secrets, GNOME Seahorse, GNOME Music, VLC, Foliate, GNOME Logs, Loupe) and Mozilla Firefox, with LibreOffice's `libreoffice-gtk3`/`libreoffice-gtk4` integration, the `libreoffice-style-sifr`/`libreoffice-style-elementary` icon themes (GNOME dark `sifr_dark`, light `elementary`) and the language pack derived from `workstation_locale`, with `dpkg-query` package readback (including `libreoffice-style-colibre` staying installed) and the icon archives read back; the role adds Mozilla's pinned apt repository, purges `firefox-esr`, retires the old VSCodium default unless `vscodium` is selected in `developer_tools`, asserts the default image and media players' desktop entries, and declares Loupe and VLC as the default handlers for image and video/audio MIME types. The role also owns the generic LibreOffice AppArmor overrides: it validates the site's `applications_libreoffice_tmpdirs` roots, renders the soffice local override with the packaged `abstractions/dconf`, conditional `abstractions/glycin`, `/run/user/*/dconf` and gvfs metadata rules plus owner-qualified rules for each root, renders the glycin bwrap temp override when the packaged glycin AppArmor files are present, removes the temporary disable links, reloads the present shipped profiles, enforces them, and reads `aa-status --json` and both override files back; hosts without the shipped profiles or glycin files skip the guarded parts safely. | implemented |
| `developer` | The declared developer tool groups via `developer_tools` (build, debug, clang, search, lint, ansible, database, python, network, packaging, bench, test, shell, docs, jre, vscodium); Debian packages, the .NET 10 SDK when `developer_dotnet_enabled` is true (Microsoft's official repository on Debian 13, the pinned vendor `dotnet-install.sh` on Debian 14, which Microsoft publishes no repository for), and VSCodium from its pinned repository when `vscodium` is selected. No editor by default, no dotfile or service, and no LaTeX group; the product `apps` role owns `/usr/bin/scripts`. | implemented |
| `git` | The human account's minimal Git configuration: the system defaults (`init.defaultBranch=main`, `user.useConfigOnly=true`, `fetch.prune`, `pull.rebase`, `push.autoSetupRemote`, `color.ui`) and the account's `user.name`/`user.email` from the site. Key by key in `/etc/gitconfig` and the account's `~/.gitconfig` (or `$XDG_CONFIG_HOME/git/config` when set), read back; no whole-file template and no invented identity. | implemented |
| `gaming` | The opt-in gaming stack: Debian's Steam installer, controller rules, `gamemode`, `mangohud` and the 32-bit mesa/vulkan stack. Keeps unprivileged user namespaces at 1 for Steam's pressure-vessel sandbox, even when a site sets `hardening_unprivileged_userns_clone: 0`. Requires Debian `contrib` and i386; inert unless `gaming_enabled` is true. Steam is proprietary, isolated and opt-in. | implemented |
| `fonts` | The declared font families and the fontconfig proof. | implemented |
| `audio` | The PipeWire package set, `alsa-ucm-conf` and the GStreamer codecs, minus `gstreamer1.0-vaapi` on Debian 14, where it is absent; the session proof is after login. The `alsa-utils` restore workaround is opt-in (`audio_fix_alsa_restore`, default false), available for hosts that show the udev warnings. | implemented |
| `printing` | CUPS, the virtual PDF queue and the network printer discovery (the scheduler is socket-activated: `cups.socket` is enabled and started and `cupsd` starts on demand; Avahi/mDNS; the human account in `lpadmin`; `cups-browsed` stays purged). | implemented |
| `display` | Greetings: asserts the pinned package and its benmoussa paths, refuses competing managers, renders and reads back `/etc/benmoussa/greetings/config.json` from the branding values, retires `gdm3`, enables and starts `greetingsd` and `greetings-console`, resolves `display-manager.service` through the Greetings unit alias, and reads the seat and default target back. | implemented |
| `plymouth` | The Workstation boot splash: the theme, its boot/shutdown/reboot messages, its selection and the initramfs, read back. | implemented |
| `branding` | The dark-scheme and light-scheme wallpapers, Greetings' product badge and GRUB's image from this product's own `GPL-2.0-or-later` assets, and the boot menu resolution (`branding_grub_gfxmode`) written to `/etc/default/grub` and read back from `/boot/grub/grub.cfg`. | implemented |
| `security` | nftables input policy (IPv4 and IPv6 sources for SSH, mDNS and the extra services), sshd (no compression), the system-wide SSH client drop-in and the GCR session agent it names (`gcr-ssh-agent`, `gcr-prompter`), the password and lockout policy. mDNS 5353 is accepted from the site's sources for the printer discovery. The nftables unit is started and a post-boot check proves the table survived the reboot. The effective `sshd -T` dump is read back and its port compared by value, so OpenSSH 10.4's mixed-case directive names (`Port 22` where 10.0 printed `port 22`) do not fail a healthy daemon. | implemented |
| `mail` | Local-only Exim (`exim4-daemon-light`, `exim4-config`, `bsd-mailx`): `/etc/mailname`, loopback-only `update-exim4.conf.conf` derived from IPv6 loopback state, `MAIN_TLS_ADVERTISE_HOSTS =`, the hardened `exim4.service` drop-in, synchronous `/usr/local/sbin/mail-sendmail` and `/etc/mail.rc`, the owned `/etc/aliases` with a strictly validated local `mail_root_alias`, apt-listchanges mail to local root, the product `mail-failure@.service` and `/usr/local/sbin/mail-failure.sh`, all read back. No relay or external recipient. | implemented |
| `fail2ban` | fail2ban with `whois`, the `sshd` jail on the systemd journal and the `nftables` banning actions, the declared SSH sources joined into `ignoreip`, local-root ban mail through `action_mw`; the product `inet workstation` table stays separate from fail2ban's `inet f2b-table`; no distribution filter override. | implemented |
| `apps` | The owner's pinned default workstation apps (`scripts` v0.8.0, `identity` 0.3.1, `vpn-manager` v0.3.0, `mailbell` v0.3.0, `diagnostics` v0.1.0, `greetings` v0.1.5) installed only from their GitHub release assets after SHA256SUMS verification, scripts first, cached under `/var/cache/workstation/apps`, read back by `dpkg-query`, version command and display-free self-tests; no service/daemon/setuid is written by the role (the Greetings package owns its units). | implemented |
| `integrity` | A SHA-256 manifest of every product-written file outside packages, scoped AIDE policy over the same complete path set plus site `integrity_aide_extra_paths`, root daily check that mails local root changes (rc 1–7) and errors (rc 14–25), Debian `dailyaidecheck.timer` masked, and a tail rebuild after every write. | implemented |

The `security` role also writes `/etc/ssh/ssh_config.d/99-workstation.conf`. Debian
includes that directory before its own `Host *` block, and `ssh_config` keeps the
first value it reads, so the drop-in applies to every account without a file in
any home. A user's `~/.ssh/config` is still read before the system files and can
override it: the drop-in is the product's policy, not a guarantee against a
user's own file.

The drop-in names `IdentityAgent /run/user/%i/gcr/ssh`: `%i` is the local user's
id, so each account reaches its own session socket. `IdentityAgent` overrides
`SSH_AUTH_SOCK`, which leaves root and an account with no session without an
agent — that is the limit, and none of the product's own `ssh -Q` and `ssh -G`
reads authenticate.

The role installs `gcr` and `gcr4`. `gcr4` ships `gcr-ssh-agent`, the session
agent that advertises every `~/.ssh/*.pub`, and `gcr` ships `gcr-prompter`, the
dialog that unlocks the private key with the "Automatically unlock this key
whenever I'm logged in" checkbox, which saves the passphrase in the login
keyring. The socket unit belongs to `gcr4` and the user manager starts it at
login: the role writes no unit of its own and no `ssh-add` call.

The role removes `ssh-askpass`, `ssh-askpass-gnome` and
`ssh-askpass-fullscreen`, and reads the removal back: a client askpass overrides
the agent prompt, shows the Seahorse window, and the passphrase it collects is
never saved in the keyring. `SSH_ASKPASS` is not written either. The agent's own
`/usr/libexec/gcr4-ssh-askpass` is an internal helper (it exits 2 unless
`GCR_SSH_ASKPASS_SOCKET` is set) and is never a valid `SSH_ASKPASS`.

The opt-in `security_ssh_client_add_keys_to_agent` (empty by default) writes a
`Match localuser` block with `AddKeysToAgent` for the human account only; a
service account never matches.

A site that writes its own client drop-in declares it in
`security_ssh_client_kept`; the role never retires a listed file, and the site
accepts that a `50-*.conf` may override a product directive.

A role is `implemented` once its tasks, defaults and `meta/argument_specs.yml`
exist and a converge proves it; the evidence is the gate and the converge.
A role that cannot work without a value declares it and fails loudly; it never
invents a host, a user, a printer or a package.
