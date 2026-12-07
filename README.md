# Lumon Code

A variant of Omarchy’s stock Lumon theme with brighter comments, lavender keywords, mint strings, and blue functions. Omarchy generates the terminal, Neovim, Helix, and VS Code colors from the palette.

## Install

With stock Lumon and its wallpaper packages installed, run this from the repository to install the theme and reuse Omarchy’s packaged wallpapers.

```sh
theme_dir="$HOME/.config/omarchy/themes/lumon-code"
stock_bg="/usr/share/omarchy/themes/lumon/backgrounds"

test -r "$stock_bg/loops/01-united-in-severance.mp4" &&
mkdir -p "$theme_dir/backgrounds" &&
cp colors.toml hyprland.lua btop.theme chromium.theme "$theme_dir/" &&
cp -r "$stock_bg/." "$theme_dir/backgrounds/" &&
omarchy theme set "Lumon Code"
```

Select **United In Severance** in the background picker to use the animated wallpaper.

Based on [Lumon by OldJobobo](https://github.com/OldJobobo/omarchy-lumon-theme) as shipped by [Omarchy](https://github.com/omacom/omarchy).
# lumon-code
