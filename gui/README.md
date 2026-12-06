# dcdib-gui

A small window for [dcdib](https://github.com/alex-free/dreamcast-cdi-burner), which burns
Dreamcast CDI images to CD-R, plus a `dcdib` command that works from any folder.

## Install

Needs `python3-pyside6.qtwidgets` and `pkexec`. Download and unzip a dcdib release, then, in this folder:

```sh
./install.sh path/to/dcdib-v1.1.1-x86_64
```

After editing anything here, run `./install.sh` again without the folder.

| Installed | What it is |
| --- | --- |
| `~/.local/opt/dcdib/` | dcdib itself, its settings, and the scripts below |
| `~/.local/bin/dcdib` | `dcdib-run`: goes to dcdib's folder and asks for sudo |
| `~/.local/bin/dcdib-gui` | the window |
| `~/.local/share/applications/dcdib-gui.desktop` | menu entry, and "Open with" for `.cdi` files |

## How it works

Choosing a file checks it without root: archives are unpacked to `/var/tmp`, and
`cdirip -info` reads the track layout. Burn runs `burn-helper` through `pkexec`, which
runs the `dcdib` script on the checked CDI. Practice does the same with `dcdib -p`, which
keeps the laser off. Burner and speed are stored in
dcdib's own `config/` files, so the command and the window share them.
