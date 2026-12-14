# The product's visuals

Workstation Edition ships the default visual set under `LicenseRef-Proprietary`:
a dark-scheme wallpaper, a light-scheme wallpaper, a GDM mark, a GRUB image and
the Plymouth theme's images. The SVG sources sit next to the rendered PNGs, so
the set can be regenerated. The files live under `assets/branding/`; the `File`
column below is relative to that directory.

| File | Size | Used by | Installed as |
|---|---|---|---|
| `workstation-wallpaper.svg` / `workstation-wallpaper.png` | 3840×2160 | the dark-scheme desktop wallpaper (`picture-uri-dark`) | `/usr/share/backgrounds/workstation-wallpaper.png` |
| `workstation-wallpaper-light.svg` / `workstation-wallpaper-light.png` | 3840×2160 | the light-scheme desktop wallpaper (`picture-uri`) | `/usr/share/backgrounds/workstation-wallpaper-light.png` |
| `workstation-logo.svg` | 512×512 | the vector source | (not installed) |
| `workstation-logo-64.png` | 64×64 | GDM's login logo, at the native size GDM draws | `/etc/gdm3/assets/logo.png` |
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
manifest derive from Debian's `softwaves` theme and are `GPL-2.0-or-later`; the
images are `LicenseRef-Proprietary`: `plymouth_background_waves.png` with its
SVG source (3840×2160), `logo_circle.png` (256×256), `password_field.png`
(263×40), `password_field16.png` (269×46), `password_dot.png` and
`password_dot16.png` (21×21), and `debian.png` (1×1). `REUSE.toml` declares
both, with the upstream authors for the script and manifest.

## Rebranding

A fork or a site that wants its own marks does not edit this directory or a
role: it overrides `branding_wallpaper_source`,
`branding_wallpaper_light_source`, `branding_logo_source`,
`branding_grub_image_source` and `identity_name`, and supplies its own files
from its own path. `README.md` ("Your own branding") gives the sizes and the
Plymouth steps.
