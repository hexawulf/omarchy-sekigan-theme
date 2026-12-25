# sekigan: 隻眼 (*Sekigan no Shōkaiki*)

> "The One-Eyed Sentinel." A light monochrome teal-grey theme for [Omarchy](https://omarchy.org/) built on the canonical 0xWulf teal standard.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/sekigan)

![sekigan live desktop](previews/desktop.jpg)

## The story of *Sekigan no Shōkaiki*

Far north along a snow-buried service road, pale teal-grey fog swallows the horizon. Wooden utility poles carry sagging wires down both sides of the tire ruts until the line disappears into whiteout.

Halfway across the frozen plain, a derelict bipedal patrol machine stands motionless above the road. Tangled cables, frayed hoses, and rusted scrap hang from its heavy spherical hull. Four uneven antenna masts rise into the overcast sky. Below its splayed legs, dark boxy utility vehicles and a handful of bundled figures pause beside piles of splintered timber.

Almost every surface in the valley stays cold and drained of color. Only the machine's single recessed optic still holds power. Its pale cyan-teal light (`#5EEAD4` to `#0D9488`) cuts through the winter mist and marks the road ahead.

That silent landmark is **隻眼の哨戒機 (*Sekigan no Shōkaiki*)**, the one-eyed sentinel.

**sekigan** brings that quiet winter monochrome to your desktop. Pale snow-mist surfaces (`#EDF2F1` and `#DCE6E5`) stay calm under long hours of code. Deep charcoal-teal text (`#152423`) holds crisp contrast, and desaturated ANSI hues keep syntax clear without visual noise. Canonical 0xWulf teal tokens (`#0F766E`, `#0D9488`, `#14B8A6`, `#99F6E4`) act as the sole bright signal.

---

## Previews

| Live desktop (Hyprland, Omarchy Shell, Ghostty) | Concept banner (`隻眼の哨戒機`) | Palette and contrast preview (`omarchy agent look`) |
|---|---|---|
| ![sekigan live desktop](previews/desktop.jpg) | ![sekigan concept banner](previews/concept.jpg) | ![sekigan palette preview](previews/palette.png) |

### Intro

[![The one-eyed sentinel walks out of the fog](previews/intro-sekigan.webp)](backgrounds/intros/1-sekigan.mp4)

The snow road is empty. Then a huge shape appears in the fog, its teal eye lights up, and the sentinel walks toward you. It stops above the trucks and the picture becomes the wallpaper. Omarchy 4.5 and newer play [`backgrounds/intros/1-sekigan.mp4`](backgrounds/intros/1-sekigan.mp4) once, at login or when you switch to **sekigan**. The video is 3840x2160 and 9.5 seconds long.

### Animated wallpaper

[![The sentinel turns and its eye throws a beam of light across the plain](previews/loop-sekigan.webp)](backgrounds/loops/1-sekigan.mp4)

After the intro, the sentinel keeps watch. It turns slowly, its eye throws a beam of teal light across the plain, and it blinks. Then it turns back to the road. The loop is 3840x2160 and 8 seconds long. The videos have no sound. You can [turn it off or on](#turn-the-animated-wallpaper-on-or-off) with one command.

## Turn the animated wallpaper on or off

Copy one of these commands into a terminal. You do not need to download anything first.

**Off** (show the still wallpaper):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s off
```

**On** (play the animated wallpaper again):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s on
```

The switch works for every Omarchy theme with an animated wallpaper. It stays set after a restart, a theme change, or a theme update. The intro still plays once.

**Power use:** The animated wallpaper plays all the time, like the ones in the stock Omarchy themes. It stops behind a fullscreen window. On a desktop with a GeForce RTX 2080 Ti, the graphics card used about 90 W with the animation and about 50 W with the still wallpaper. Other graphics cards can differ. The [Omarchy manual](https://github.com/omacom/omarchy/blob/HEAD/manual/40-backgrounds.md) says that laptops on battery show the still wallpaper.

---

## Installation and activation

### 1. Install and activate the theme

```bash
omarchy theme install https://github.com/hexawulf/omarchy-sekigan-theme.git
omarchy theme set sekigan
```

You can also install from the Omarchy menu. Open **Install > Style > Theme**, paste the repository URL, and choose **Sekigan** under **Style > Theme** (`Super + Ctrl + Shift + Space`).

### 2. Optional Hyprland window metrics

For security, `omarchy theme install` ignores `.lua` files from cloned repositories. Omarchy still applies active and inactive window border colors (`#14B8A6` to `#0D9488`, inactive `#C2D1D0`) directly from `colors.toml`. To add `10px` rounded corners, airy gaps, and soft light-mode shadows, put this block in `~/.config/hypr/looknfeel.lua`:

```lua
hl.config({
  general = {
    gaps_in = 6,
    gaps_out = 12,
  },
  decoration = {
    rounding = 10,
    shadow = {
      enabled = true,
      range = 20,
      render_power = 3,
      color = "rgba(15242326)",
      color_inactive = "rgba(15242314)",
    },
  },
})
```

Then reload Hyprland:

```bash
hyprctl reload && hyprctl configerrors
```

### 3. Ghostty light monochrome teal-grey theme (`sekigan`)

[`extras/ghostty/sekigan`](extras/ghostty/sekigan) is a standalone Ghostty theme derived from the canonical 0xWulf teal standard. It lives under `extras/ghostty/` so `omarchy theme install` keeps it cleanly with no root terminal-config warnings.

Install it from your local Omarchy theme folder:

```bash
mkdir -p ~/.config/ghostty/themes
cp ~/.config/omarchy/themes/sekigan/extras/ghostty/sekigan ~/.config/ghostty/themes/sekigan
```

Then select it in `~/.config/ghostty/config`:

```ini
theme = sekigan
```

If your `~/.config/ghostty/config` loads Omarchy dynamic terminal theming, comment out the `config-file = ?"~/.local/state/omarchy/current/theme/ghostty.conf"` line or map `sekigan` inside an Omarchy `theme-set` hook. Reload open Ghostty windows with `omarchy-restart-terminal`.

### 4. Optional Fastfetch theme

[`extras/fastfetch/`](extras/fastfetch) holds a [Fastfetch](https://github.com/fastfetch-cli/fastfetch) layout with true-color pixel art. It shows the one-eyed sentinel, the telegraph poles, and the small group on the snow road. The text colors come from the Ghostty theme in this repository.

![Sekigan Fastfetch theme in Ghostty](previews/fastfetch.png)

An install from the Omarchy Marketplace can leave out the `extras/` folder, so clone the repository first:

```bash
git clone https://github.com/hexawulf/omarchy-sekigan-theme.git
mkdir -p ~/.config/fastfetch/themes/sekigan
cp omarchy-sekigan-theme/extras/fastfetch/{config.jsonc,logo.txt} ~/.config/fastfetch/themes/sekigan/
```

Show it once without changing your setup:

```bash
fastfetch -c ~/.config/fastfetch/themes/sekigan/config.jsonc
```

To make it the default, save a copy of your current config and link the new one:

```bash
[ -e ~/.config/fastfetch/config.jsonc ] && mv ~/.config/fastfetch/config.jsonc ~/.config/fastfetch/config.jsonc.bak
ln -s ~/.config/fastfetch/themes/sekigan/config.jsonc ~/.config/fastfetch/config.jsonc
```

To switch the layout with the theme, use `fastfetch-theme.sh` from [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras) instead of these steps.

#### Compact layout for small screens

The compact layout needs only 61 columns and 18 rows. It fits half of a 1366x768 laptop screen.

![Sekigan compact Fastfetch layout](previews/fastfetch-compact.png)

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
./fastfetch-theme.sh install sekigan --compact
```

To go back to the full layout, run the same command without `--compact`.

---

## Monochrome teal-grey palette (light mode)

Ninety-five percent of the palette stays in calm winter fog greys and charcoal-teal inks. Only the canonical 0xWulf teal tokens (`#0F766E`, `#0D9488`, `#14B8A6`, `#99F6E4`) carry chroma. Primary text (`#152423`) reaches 14.19:1 WCAG contrast on `#EDF2F1`, muted text (`#566B69`) reaches 5.02:1, and all desaturated syntax inks clear 4.8:1.

### Base, surfaces, borders, and accents

| Token | Role | Hex | OKLCH | Contrast on `#EDF2F1` |
|---|---|---|---|---|
| `background` | Primary surface (snow mist) | `#EDF2F1` | `oklch(0.957 0.0055 183.0)` | 1.00:1 |
| `lighter_background` | Pale frost highlight | `#F6FAF9` | `oklch(0.982 0.0044 179.7)` | 1.07:1 |
| `dark_background` | Secondary surface and frosted bar (`0.85` alpha) | `#DCE6E5` | `oklch(0.917 0.0108 189.8)` | 1.13:1 |
| `darker_background` | Muted ice-fog border and recessed track | `#C2D1D0` | `oklch(0.849 0.0163 192.0)` | 1.39:1 |
| `selection` | Canonical light-UI selection (`teal-200`) | `#99F6E4` | `oklch(0.910 0.0927 180.4)` | 1.11:1 |
| `foreground` | Primary charcoal-teal text | `#152423` | `oklch(0.246 0.0205 190.6)` | 14.19:1 |
| `bright_foreground` | Deep shadow charcoal | `#0F1C1C` | `oklch(0.214 0.0182 195.9)` | 15.44:1 |
| `light_foreground` | Secondary charcoal-teal ink | `#2F4544` | `oklch(0.372 0.0275 192.5)` | 9.03:1 |
| `muted` | Muted labels and comments | `#566B69` | `oklch(0.510 0.0253 189.3)` | 5.02:1 |
| `accent` / `bright_green` | Deep teal syntax accent (`teal-700`) | `#0F766E` | `oklch(0.511 0.0861 186.4)` | 4.84:1 |
| `cyan` | Deep optic teal for text (`teal-700`) | `#0F766E` | `oklch(0.511 0.0861 186.4)` | 4.84:1 |
| `icon_mark` | App icon teal (`teal-600`) | `#0D9488` | `oklch(0.600 0.1038 184.7)` | 3.31:1 |
| `bright_cyan` | Active light-mode teal (`teal-600`) | `#0D9488` | `oklch(0.600 0.1038 184.7)` | 3.31:1 |
| `hyprland_active_border` | Active gradient (`teal-500` to `teal-600`) | `#14B8A6` to `#0D9488` | `oklch(0.704 0.1230 182.5)` to `oklch(0.600 0.1038 184.7)` | border |
| `hyprland_inactive_border` | Winter-fog border | `#C2D1D0` | `oklch(0.849 0.0163 192.0)` | border |

### Terminal ANSI 16 colors

| Slot | Name | Hex | OKLCH | Contrast on `#EDF2F1` |
|---|---|---|---|---|
| Black (`0`) | Charcoal teal | `#152423` | `oklch(0.246 0.0205 190.6)` | 14.19:1 |
| Bright Black (`8`) | Fog slate | `#566B69` | `oklch(0.510 0.0253 189.3)` | 5.02:1 |
| Red (`1`) | Desaturated iron rose | `#7A4F55` | `oklch(0.477 0.0585 10.4)` | 6.04:1 |
| Bright Red (`9`) | Muted rust rose | `#915E65` | `oklch(0.539 0.0673 10.6)` | 4.65:1 |
| Green (`2`) | Frozen pine teal | `#2D6E68` | `oklch(0.495 0.0667 187.0)` | 5.24:1 |
| Bright Green (`10`) | Deep canonical teal (`teal-700`) | `#0F766E` | `oklch(0.511 0.0861 186.4)` | 4.84:1 |
| Yellow (`3`) | Weathered lichen | `#736846` | `oklch(0.519 0.0514 92.2)` | 4.89:1 |
| Bright Yellow (`11`) | Pale winter ochre | `#8C7E55` | `oklch(0.596 0.0600 91.4)` | 3.55:1 |
| Blue (`4`) | Cold steel blue | `#355C6E` | `oklch(0.453 0.0531 229.3)` | 6.39:1 |
| Bright Blue (`12`) | Overcast slate blue | `#467387` | `oklch(0.531 0.0586 228.1)` | 4.57:1 |
| Magenta (`5`) | Muted shadow violet | `#5C546B` | `oklch(0.462 0.0380 300.8)` | 6.33:1 |
| Bright Magenta (`13`) | Pale haze violet | `#736985` | `oklch(0.540 0.0446 301.2)` | 4.54:1 |
| Cyan (`6`) | Deep optic teal (`teal-700`) | `#0F766E` | `oklch(0.511 0.0861 186.4)` | 4.84:1 |
| Bright Cyan (`14`) | Active light-mode teal (`teal-600`) | `#0D9488` | `oklch(0.600 0.1038 184.7)` | 3.31:1 |
| White (`7`) | Pale fog highlight | `#CBD6D4` | `oklch(0.869 0.0110 186.0)` | 1.32:1 |
| Bright White (`15`) | Snow mist white | `#F6FAF9` | `oklch(0.982 0.0044 179.7)` | 1.07:1 |

---

## What this theme ships

This repository targets Omarchy 4.x and keeps executable files out of the root directory so `omarchy theme install` runs with no warnings.

- `colors.toml`: Light monochrome teal-grey palette (`mode = "light"`). Omarchy templates generate configs for Hyprland borders, foot, Ghostty, Alacritty, Kitty, Neovim, Helix, VS Code, Obsidian, Qt, GTK, Chromium, and Claude/Pi.
- `shell.toml`: Omarchy Shell surface overrides for the frosted `#DCE6E5` top bar (`0.85` alpha), `#14B8A6` notification borders, `#0D9488` focus rings, and `#99F6E4` launcher selections.
- `btop.theme`: Light monochrome teal-grey system monitor palette for CPU, memory, network, and disk graphs.
- `chromium.theme`: Browser frame color that matches the top bar.
- `extras/ghostty/sekigan`: Standalone monochrome teal-grey Ghostty theme.
- `extras/fastfetch/`: Fastfetch layout (`config.jsonc`) and pixel art (`logo.txt`) that match the Ghostty theme, and a compact version of both (`config-compact.jsonc`, `logo-compact.txt`).
- `light.mode`: Light-mode marker file for older Omarchy versions.
- `backgrounds/1-sekigan.jpg`: Clean 2720x1530 winter sentinel wallpaper.
- `backgrounds/intros/1-sekigan.mp4`: 9.5-second intro for login and theme switch (3840x2160, 24 fps, H.264).
- `backgrounds/loops/1-sekigan.mp4`: 8-second animated wallpaper (3840x2160, 24 fps, H.264).
- `preview.png` and `previews/`: Live desktop (`1920x1080` preview), palette preview, concept artwork banner (`隻眼の哨戒機`), and animated WebP previews of the intro and the loop.

---

## Author and license

Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`).  
Licensed under the [MIT License](LICENSE).

Google Veo 3.1 made the movement of the intro and the animated wallpaper at 1080p. The videos are enlarged to 4K.
