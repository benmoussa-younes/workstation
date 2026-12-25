# The product's visuals

Workstation Edition ships the default visual set under `GPL-2.0-or-later`: the
clean dark-scheme (Tide) and light-scheme (Mist) wave wallpapers, a Greetings
badge mark, a clean waves GRUB image and the Plymouth theme. The branding SVG sources sit next to their rendered PNGs;
the Plymouth password and dot images ship as PNGs only. The files live under
`assets/branding/`; the `File` column below is relative to that directory.

| File | Size | Used by | Installed as |
|---|---|---|---|
| `workstation-wallpaper.svg` / `workstation-wallpaper.png` | 3840×2160 | the clean dark-scheme Tide wallpaper (`picture-uri-dark`) | `/usr/share/backgrounds/workstation-wallpaper.png` |
| `workstation-wallpaper-light.svg` / `workstation-wallpaper-light.png` | 3840×2160 | the clean light-scheme Mist wallpaper (`picture-uri`) | `/usr/share/backgrounds/workstation-wallpaper-light.png` |
| `workstation-logo.svg` / `workstation-logo-64.png` | 512×512, 64×64 | the Greetings login badge and its vector source | `/usr/share/benmoussa/greetings/workstation-logo.png` |
| `workstation-grub.svg` / `workstation-grub.png` | 1920×1080 | the GRUB menu's clean waves image and its vector source | `/boot/grub/workstation-grub.png` |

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
(3840×2160), the centred `logo_circle.png` (256×256), `password_field.png` (263×40),
`password_field16.png` (269×46), `password_dot.png` and `password_dot16.png`
(21×21), and `debian.png` (1×1). `REUSE.toml` declares the directory with the
upstream authors.

## Rebranding

A fork or a site that wants its own marks does not edit this directory or a
role: it overrides `branding_wallpaper_source`,
`branding_wallpaper_light_source`, `branding_logo_source`,
`branding_greetings_badge`, `branding_grub_image_source` and `identity_name`,
and supplies its own files from its own path. `README.md` ("Your own branding") gives the variables and the
Plymouth steps.
