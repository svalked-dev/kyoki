# kyoki

- minimal tiling tty greeter written in rust
- goal: lightweight login manager without bloated dependencies

## features

- tiling layout with screen margins (login pane on left, two asymmetric panes on right)
- wm/de session selector (wayland compositors, x11 window managers, raw shell)
- arbitrary command output in right panes (`cat`, `pfetch`, etc.) with ansi color support
- built-in matrix rain widget
- toml config (`config.toml`) for margins, split ratios, commands, and sessions
- dry-run mode (`--dry-run`) for safe testing inside regular terminals

## build

cargo build --release

## run

cargo run -- --dry-run
