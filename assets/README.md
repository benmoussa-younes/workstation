# The product's visuals

Workstation Edition ships the default visual set under `GPL-2.0-or-later`: a
dark-scheme wallpaper, a light-scheme wallpaper, a GDM mark, a GRUB image and
the Plymouth theme. The branding SVG sources sit next to their rendered PNGs;
the Plymouth password and dot images ship as PNGs only. The files live under
`assets/branding/`; the `File` column below is relative to that directory.

| File | Size | Used by | Installed as |
|---|---|---|---|
| `workstation-wallpaper.svg` / `workstation-wallpaper.png` | 3840×2160 | the dark-scheme desktop wallpaper (`picture-uri-dark`) | `/usr/share/backgrounds/workstation-wallpaper.png` |
| `workstation-wallpaper-light.svg` / `workstation-wallpaper-light.png` | 3840×2160 | the light-scheme desktop wallpaper (`picture-uri`) | `/usr/share/backgrounds/workstation-wallpaper-light.png` |
| `workstation-logo.svg` | 512×512 | the main dark-tile vector source | (not installed) |
| `workstation-logo-64.png` | 64×64 | GDM's login logo | `/etc/gdm3/assets/logo.png` |
| `workstation-logo-256.png`, `workstation-logo-512.png` | 256, 512 | raster exports of the main mark | (not installed) |
| `workstation-logo-bright.svg` / `workstation-logo-bright-64.png`, `-256.png`, `-512.png` | 512, 64, 256, 512 | the flat emerald-tile variant for lighter contexts | (not installed) |
| `workstation-mark.svg` / `workstation-mark-256.png`, `-512.png` | 512, 256, 512 | the glyph on a transparent background | (not installed) |
| `workstation-lockup-dark.svg` / `.png` | 1200×280 | horizontal lockup for dark surfaces | (not installed) |
| `workstation-lockup-light.svg` / `.png` | 1200×280 | horizontal lockup for light surfaces | (not installed) |
| `workstation-grub.svg` / `workstation-grub.png` | 1920×1080 | the GRUB menu's image | `/boot/grub/workstation-grub.png` |
| `transparent.png` | 1×1 | a neutral placeholder | (not installed) |

GNOME uses `org.gnome.desktop.background picture-uri` for the light scheme and
`picture-uri-dark` for the dark scheme; `dconf` declares both, and the theme's
colour scheme stays the account's choice.

The `branding` role takes its default sources from `assets/branding/`; a site that
overrides `identity_name` and the `branding_*_source` variables supplies its own
files from its own path.

## The Plymouth theme

`assets/branding/theme/workstation/` is the boot splash. Its script and
manifest derive from Debian's `softwaves` theme. The whole theme is
`GPL-2.0-or-later`: `plymouth_background_waves.png` with its SVG source
(3840×2160), `logo_circle.png` (256×256), `password_field.png` (263×40),
`password_field16.png` (269×46), `password_dot.png` and `password_dot16.png`
(21×21), and `debian.png` (1×1). `REUSE.toml` declares the directory with the
upstream authors.

## Rebranding

A fork or a site that wants its own marks does not edit this directory or a
role: it overrides `branding_wallpaper_source`,
`branding_wallpaper_light_source`, `branding_logo_source`,
`branding_grub_image_source` and `identity_name`, and supplies its own files
from its own path. `README.md` ("Your own branding") gives the variables and the
Plymouth steps.
