# Solaris Eclipse — Space Opera Animated Theme for Omarchy

An original dark space-opera theme for **Omarchy 4.5+ (Quattro)** built around an orbital plasma-blade duel aboard an obsidian starship bridge above a collapsing binary star eclipse.

Ships with a **1080p30 seamless animated video wallpaper with synchronized 48 kHz stereo duel audio** (plasma blade hums, Doppler sweeps, frame-accurate energy clashes, kinetic shockwave, and an original space-opera orchestral synth score), a **one-shot blade-ignition login/theme-switch intro**, a **custom theme startup chime** (`startup.ogg`), and a complete **25-key Omarchy Quattro palette**.

![Solaris Eclipse Omarchy Desktop Preview](preview.png)

## What's Included

| Asset | Path | Purpose |
| :--- | :--- | :--- |
| Full Palette | `colors.toml` | Complete 25-key dark palette + splash & selection keys for Omarchy templates |
| Animated Loop (with Audio) | `backgrounds/loops/01-solaris-eclipse.mp4` | 16s seamless 1080p30 H.264 loop with 48 kHz stereo duel audio (played by OWE) |
| Matching Poster / Fallback | `backgrounds/01-solaris-eclipse.webp` | 1080p still paired with the loop & intro (picker thumbnail, battery/still fallback) |
| Blade-Ignition Intro | `backgrounds/intros/01-solaris-eclipse.mp4` | 4s one-shot theme-switch / login intro that ignites both blades into the duel |
| Alternate Static Still | `backgrounds/02-solaris-eclipse-standoff.webp` | High-contrast painterly bridge standoff still for low-power or quiet sessions |
| Theme Startup Chime | `startup.ogg` | Dual-blade ignition & D-minor space-opera brass chime |
| Desktop Preview | `preview.png` | 16:9 Omarchy desktop preview |

## Palette

| Role | Hex | Aesthetic |
| :--- | :--- | :--- |
| Background (Obsidian Hull) | `#0a0d16` | Deep starship void |
| Foreground (Starlight Silver) | `#d8e2f5` | High-contrast cool white |
| Accent / Cyan (Hyperion Cyan) | `#38e8ff` | Azure plasma blade & pulsar core |
| Red (Crimson Nova) | `#f0445e` | Cross-guard plasma blade |
| Yellow (Solar Gold) | `#f2b84b` | Dying red giant corona & trim |
| Orange (Corona Flare) | `#f57c42` | Clash sparks & solar plasma stream |
| Blue (Pulsar Blue) | `#579bff` | Neutron singularity accretion arcs |
| Magenta (Eclipse Violet) | `#c678ff` | Deep nebula refraction |
| Green (Ion Emerald) | `#3ad69c` | Telemetry & status indicators |

## Installation

### Omarchy 4.5+ with OWE (Official Video Wallpaper Engine — Recommended)

1. Install and enable **OWE** (`omacom/owe`), Omarchy's official hardware-decoded video wallpaper engine (supports native video audio playback):

```bash
omarchy pkg add owe
systemctl --user enable --now owed.service
omarchy hook install theme-set /usr/share/owe/10-owe-sync
```

2. Install **Solaris Eclipse** directly via the Omarchy CLI:

```bash
omarchy theme install https://github.com/aristotelianay/omarchy-solaris-eclipse-theme.git
```

3. Activate the theme:

```bash
omarchy theme set solaris-eclipse
```

Because `backgrounds/loops/01-solaris-eclipse.mp4` shares the exact stem of `backgrounds/01-solaris-eclipse.webp`, OWE automatically plays the looping animated duel with its stereo audio track while animations are enabled on AC power, and gracefully falls back to the still on battery or when paused.

> **Tip — Audio Control:** OWE plays the wallpaper's audio track once through your default PipeWire/PulseAudio sink across all monitors. To lower or mute wallpaper audio independently at any time, adjust the `owe-render` stream in `wiremix` / `pavucontrol`, or switch to the silent alternate still (`Super + Ctrl + W`).

### Omarchy 3 / Standalone Hyprland (`mpvpaper` Fallback)

If you are on Omarchy 3 or prefer `mpvpaper`:

```bash
mpvpaper -o "loop-file=inf --volume=45 --hwdec=auto" ALL \
  ~/.config/omarchy/themes/solaris-eclipse/backgrounds/loops/01-solaris-eclipse.mp4
```

(Add `--no-audio` to the `-o` options for silent mode.)

## Original Artwork & License

All artwork, characters, starship environment, visual effects, and synthesized music/sound effects are 100% original creations made specifically for this theme and released under the [MIT License](LICENSE).
