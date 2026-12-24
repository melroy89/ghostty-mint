# Mint themes for Ghostty

Mint Dark and Mint Light bring the terminal colors from [Velocitty](https://github.com/linuxmint/velocitty), Linux Mint’s terminal emulator, to [Ghostty](https://ghostty.org/).

Both themes include the original foreground, background, and 16 ANSI colors. They use the bright ANSI shades to match Velocitty's setting.

| Theme      | Background | Foreground |
| ---------- | ---------- | ---------- |
| Mint Dark  | `#29292E`  | `#F6F5F4`  |
| Mint Light | `#F8F8F9`  | `#2E3436`  |

![Ghostty running Mint Dark](ghostty_mint_dark_theme.png)

## Install

Requires Ghostty 1.2 or newer. Run these commands from the repository root:

```sh
config_dir="${XDG_CONFIG_HOME:-$HOME/.config}/ghostty"
mkdir -p "$config_dir/themes"
cp "themes/Mint Dark" "themes/Mint Light" "$config_dir/themes/"
```

On Ghostty 1.4 for Linux, choose **⋮ → Config → Open Configuration in OS Editor** (or press **Ctrl+,**) and add or replace the `theme` line. The usual path on Linux is `~/.config/ghostty/config.ghostty`. This repo’s `config.ghostty` contains the Mint Dark example.

## Choose a theme

For Mint Dark:

```ini
theme = Mint Dark
```

For Mint Light:

```ini
theme = Mint Light
```

To follow the desktop’s light or dark appearance automatically, set it to:

```ini
theme = light:Mint Light,dark:Mint Dark
```

Save the config, then choose **⋮ → Config → Reload Configuration** or press **Ctrl+Shift+,**. Run `ghostty +list-themes` to confirm that Ghostty can find both themes. If the colors still differ, check your config for explicit `background`, `foreground`, `palette`, or `bold-color` settings, which override the theme.

[Ghostty theme documentation](https://ghostty.org/docs/features/theme)
