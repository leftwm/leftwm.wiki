# Troubleshooting
## Table of contents

- [Configuration](#configuration)
- [Environment](#environment)

## Configuration
| Issue | Description | Solution |
|-|-|:-:|
| No config.ron file exists | LeftWM does not always ship with a `config.ron`. You will need to execute LeftWM at least once for one to be generated. | Try the following: ``` leftwm-worker ``` |
| Config.ron is not being parsed | LeftWM ships with a binary called leftwm-check. It might not be installed by the AUR. | Try the following: ``` leftwm-check ``` |
| Keybinding doesn't work/foreign keyboards | You may need to set the modifier (`modifier = []`) or to specify the name of the key, e.g. `eacute` for é. If it is a keypad number, use a modkey with value `lock`.| Refer to [this](https://docs.rs/x11/latest/x11/keysym/index.html) list of keys |
| Keybinding doesn't work | It's likely you need to specify a value, a modifier, or have a typo. | Refer to the definition above or open an issue |
| Not all required binaries present | It's likely you don't have all required binaries in your PATH variable. | Try the following: Install leftwm using `cargo install --path {path}` where {path} is a directory in your PATH variable; set the PATH variable, usually in .bashrc, .profile, or similar depending on your shell |
| LeftWM is not obeying a Workspace `default_layout` | It's likely you don't have `layout_mode` variable set to `Workspace` | Try the following: Update the config.ron `layout_mode` to use `Workspace`: `layout_mode: Workspace` |

*Note: until the final deprecation of `toml` if no `config.ron` is found, leftwm will try to load a legacy `config.toml` only if that isn't found either it will write a new `config.ron` based on the intelnal `default` config.*

## Environment
| Issue | Description | Solution |
|-|-|:-:|
| Leftwm-check works, but I still get a black screen | You may not have a theme. | Attempt to execute a keybinding (e.g. terminal: modkey+Shift+Return). |
| Leftwm-check works, but I still get a black screen and keybindings don't work | You may not have XDG_RUNTIME_DIR set. | Install elogind or follow the guide. |
| Leftwm binary not present | Leftwm binary not found after install. | Install/build with `--features leftwm-watchdog` |


## Azerty mapping
| Key | Keysyms |
|-|:-:|
| & | ampersand |
| é | eacute |
| " | quotedbl |
| ' | apostrophe |
| ( | parenleft |
| - | minus |
| è | egrave |
| _ | underscore |
| ç | ccedilla |
| à | agrave |

## NumPad for Tags
Here is a config snippet for using the NumPad for Tag Navigation, just put this your `keybinds = [ ... ]` section in your `config.ron`:
```rust
        (command: GotoTag, value: "1", modifier: ["modkey"], key: "KP_End"),
        (command: GotoTag, value: "2", modifier: ["modkey"], key: "KP_Down"),
        (command: GotoTag, value: "3", modifier: ["modkey"], key: "KP_Next"),
        (command: GotoTag, value: "4", modifier: ["modkey"], key: "KP_Left"),
        (command: GotoTag, value: "5", modifier: ["modkey"], key: "KP_Begin"),
        (command: GotoTag, value: "6", modifier: ["modkey"], key: "KP_Right"),
        (command: GotoTag, value: "7", modifier: ["modkey"], key: "KP_Home"),
        (command: GotoTag, value: "8", modifier: ["modkey"], key: "KP_Up"),
        (command: GotoTag, value: "9", modifier: ["modkey"], key: "KP_Prior"),
        (command: MoveToTag, value: "1", modifier: ["modkey", "Shift"], key: "KP_End"),
        (command: MoveToTag, value: "2", modifier: ["modkey", "Shift"], key: "KP_Down"),
        (command: MoveToTag, value: "3", modifier: ["modkey", "Shift"], key: "KP_Next"),
        (command: MoveToTag, value: "4", modifier: ["modkey", "Shift"], key: "KP_Left"),
        (command: MoveToTag, value: "5", modifier: ["modkey", "Shift"], key: "KP_Begin"),
        (command: MoveToTag, value: "6", modifier: ["modkey", "Shift"], key: "KP_Right"),
        (command: MoveToTag, value: "7", modifier: ["modkey", "Shift"], key: "KP_Home"),
        (command: MoveToTag, value: "8", modifier: ["modkey", "Shift"], key: "KP_Up"),
        (command: MoveToTag, value: "9", modifier: ["modkey", "Shift"], key: "KP_Prior"),
```