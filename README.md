# Vague for Omarchy

An Omarchy theme based on the Vague palette, with matching terminal colors, LazyVim/Neovim integration via `vague.nvim`, icons, and a generated wallpaper.

## Install

Publish this repository as `omarchy-vague-theme` so Omarchy installs it as `vague`:

```bash
omarchy theme install https://github.com/ariadev/omarchy-vague-theme.git
```

After installation, Omarchy applies the theme automatically. To switch back to it later:

```bash
omarchy theme set "Vague"
```

## Included

- `colors.toml` for Omarchy-generated terminal, Waybar, Hyprland, Mako, btop, and app themes
- `neovim.lua` using `vague-theme/vague.nvim`
- `icons.theme` using `Yaru-purple`
- `backgrounds/omarchy.png` and `background.svg` using the Vague palette

## Palette

The colors are sourced from the Vague palette:

https://github.com/vague-theme/vague#color-palette

## Publish

From this directory:

```bash
git init
git add .
git commit -m "Add Vague Omarchy theme"
git branch -M main
git remote add origin git@github.com:ariadev/omarchy-vague-theme.git
git push -u origin main
```

## Notes

Omarchy installs a theme by cloning the repository directly into `~/.config/omarchy/themes/<theme-name>`. Keep the theme files at the repository root.
