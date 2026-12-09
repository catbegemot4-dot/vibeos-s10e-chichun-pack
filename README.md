# vibeos-s10e-chichun-pack
# this is only for beyond0lte not beyond1lte not beyond2lte,only for exynos


<img width="540" height="1140" alt="preview" src="https://github.com/user-attachments/assets/65d8b7d2-95f9-45f9-b199-aec1f12febb1" />


Custom space-themed **4D parallax wallpaper** (`pigeon-4d`) and matching **S-Boot `up_param` boot & Download Mode screens** for **Samsung Galaxy S10e (`beyond0lte`)** running **VibeOS**.

## Contents
- `wallpaper-4d/` — 4-layer 60 FPS parallax scene (`pigeon-4d`) + GNOME/VibeOS background XML.
- `up_param-images/` — JFIF 1.01 baseline images (`logo.jpg`, `svb_orange.jpg`, `booting_warning.jpg`, `warning.jpg`, `warning_svb.jpg`, `download.jpg`).
- `images-backup/` — Ready-to-flash `up_param_space.img` and stock `up_param_backup.img`.

## Installation on Galaxy S10e (VibeOS)

### 1. Install 4D Parallax Wallpaper
```bash
sudo cp -r wallpaper-4d/pigeon-4d /usr/share/vibeos-launcher/parallax/
sudo cp wallpaper-4d/vibeos-parallax-pigeon-4d.xml /usr/share/gnome-background-properties/
gsettings set vibeos.Shell wallpaper-parallax '/usr/share/vibeos-launcher/parallax/pigeon-4d'
```

### 2. Flash `up_param` Boot & Download Mode Screens
> ⚠️ **Warning:** Only flash on unlocked bootloaders (`beyond0lte`). Always keep a backup of your original `up_param` partition.

```bash
sudo dd if=images-backup/up_param_space.img of=/dev/disk/by-partlabel/up_param bs=4M && sync
```
