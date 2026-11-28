# ThinkPad E490 Dotfiles

Personal [Chezmoi](https://www.chezmoi.io/)-managed dotfiles for a minimal **Ubuntu 26.04 / Niri (Wayland)** desktop on a Lenovo ThinkPad E490.

The repository tracks selected configuration files and small helper scripts—not an operating-system image or an unattended installation procedure. The setup is tailored to my machine, and some absolute paths refer to `/home/murat`.

## Desktop at a glance

| Area | Configuration |
| --- | --- |
| Wayland compositor | [Niri](https://github.com/YaLTeR/niri) |
| Terminal | [Kitty](https://sw.kovidgoyal.net/kitty/) with GoogleSansCode Nerd Font Mono |
| Application launcher | [Fuzzel](https://codeberg.org/dnkl/fuzzel) |
| Notifications | Mako (started from Niri) |
| Shell and prompt | Bash, [Starship](https://starship.rs/), Flyline |
| Command history | [Atuin](https://atuin.sh/) |
| Fuzzy finder | [fzf](https://github.com/junegunn/fzf) with `fd` |
| File manager | [Yazi](https://yazi-rs.github.io/) |
| File listing and search | [eza](https://github.com/eza-community/eza), [ripgrep](https://github.com/BurntSushi/ripgrep) |
| Markdown viewer | [Glow](https://github.com/charmbracelet/glow) |
| Theme | Catppuccin Mocha-inspired colors |

The local machine uses an external ASUS HDMI display alongside the ThinkPad's internal screen. The compositor configuration uses the US and Turkish keyboard layouts.

## What's tracked

The source uses Chezmoi's filename conventions:

- `dot_bashrc` and `dot_profile` — Bash startup configuration.
- `private_dot_config/niri/config.kdl` — compositor layout, startup, and keybindings.
- `private_dot_config/kitty/kitty.conf` — terminal, font, clipboard, and colors.
- `private_dot_config/fuzzel/fuzzel.ini` — launcher.
- `private_dot_config/starship.toml` — prompt.
- `private_dot_config/atuin/config.toml` — local command-history search preferences.
- `private_dot_config/fzf/`, `eza/`, `ripgrep/`, and `glow/` — terminal-tool configuration.
- `private_dot_config/yazi/` — file manager settings, keybindings, and theme.
- `private_dot_config/wayland/scripts/executable_kitty-copy-scrollback` — Kitty scrollback-to-clipboard helper.
- `private_dot_local/bin/executable_audio-control`, `executable_audio-toggle`, and `executable_wlsunset-toggle` — audio and display-temperature helpers.

**Note:** Chezmoi's `private_` prefix sets restrictive permissions on the target paths. **It does not encrypt or hide the file contents on GitHub.**

## Selected Niri shortcuts

| Shortcut | Action |
| --- | --- |
| `Super + Return` | Open Kitty |
| `Super + Space` or `Super + D` | Open Fuzzel |
| `Super + Q` | Close focused window |
| `Super + H/J/K/L` | Navigate columns/windows |
| `Super + 1…9` | Focus workspace |
| `Super + F7` | Switch audio output |
| `Super + F8` | Show audio status |
| `Super + Shift + F9` | Toggle wlsunset |
| `Super + Ctrl + Space` | Switch keyboard layout |
| `Super + Shift + E` | Exit Niri |

Other shortcuts and details are defined in [config.kdl](private_dot_config/niri/config.kdl).

## Using Chezmoi

On the configured ThinkPad, Chezmoi uses the local Git checkout as its source directory:

```text
/home/murat/github/dotfiles
```

Inspect the source and managed files:

```bash
chezmoi source-path
chezmoi managed
chezmoi status
chezmoi diff
```

After editing an existing, managed file in `~/.config` or the home directory, update Chezmoi's source and review the Git diff:

```bash
chezmoi re-add
git -C ~/github/dotfiles status
git -C ~/github/dotfiles diff
```

Once you have reviewed the changes for secrets and machine-specific data, commit and push:

```bash
git -C ~/github/dotfiles add -A
git -C ~/github/dotfiles commit -m "Update dotfiles"
git -C ~/github/dotfiles push origin main
```

`git commit` will report that there is nothing to commit when no files have changed; this is normal.

### Applying elsewhere

**Do not run `chezmoi apply` blindly on another machine.** Inspect the repository, required software, executable paths, display names, and current files first. Preview changes with `chezmoi diff`. This setup is not designed as a portable, fully automated installer.

Some configurations reference `/home/murat`, specific scripts, locally installed binaries, Nerd Fonts, and external programs. Yazi also references document-opening helpers that are not included in this repository. You may need to adapt these before applying.

## Security and scope

This **public** repository intentionally excludes SSH private keys, authentication tokens, secret-service keyrings, browser profiles, local application databases, and Espanso snippets. Only selected dotfiles and helper scripts are tracked.

Inspect all changes before publishing them. No automated secret scanner can guarantee that a repository contains no sensitive information.

## License

No license has been selected for this personal configuration repository.
