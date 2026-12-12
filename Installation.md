# Installation

SWL Notes is packaged for **Ubuntu 26.04**. Other distributions are not supported for now.

## Install the package

1. Download `swl-notes_1.1.0_all.deb` from the
   [GitHub Releases](https://github.com/stdevPavelmc/swl-notes/releases) page.
2. Install it with `apt`, which also installs the dependencies:

   ```bash
   sudo apt install ./swl-notes_1.1.0_all.deb
   ```

There is one package for all architectures (`Architecture: all`); it is built and tested on both
**amd64** and **arm64**.

After installing, SWL Notes appears in the applications menu; from a terminal, run `swl-notes`.
hamlib's `rigctld` comes with it as a dependency (`libhamlib-utils`), as do the Spanish and English
spelling dictionaries.

## Optional packages

| Package | What it adds |
|---|---|
| `xdg-utils` (recommended) | `xdg-email` opens reception reports in your mail program with the attachments; `xdg-open` opens the browser for *Search for it* and sharing |
| `qt6-svg-plugins` (recommended) | Displays the SVG application icon |
| `ffmpeg` (suggested) | Makes the MP4 video when you share a listening that has a recording |
| `gqrx-sdr` (suggested) | The GQRX SDR receiver, which SWL Notes can control (see [[Radios and CAT]]) |
| `pipewire-bin` (suggested) | `pw-record`, needed to record only GQRX's audio output |

Install any of them with `sudo apt install <package>`.

## Build from source

You need `make` and Docker, with your user in the `docker` group. The package is built inside an
Ubuntu 26.04 container, so nothing else is needed on your computer.

```bash
git clone https://github.com/stdevPavelmc/swl-notes.git
cd swl-notes
make                 # builds dist/swl-notes_<version>_all.deb in Docker (tests + lintian)
sudo make install    # installs that .deb with apt
```

`sudo make install` never runs Docker as root: if the `.deb` does not exist yet, it asks you to run
`make` first. The files in `dist/` belong to your user, not to root.

Other targets:

| Target | Description |
|---|---|
| `make test` | Run the test suite inside the build container |
| `make run` | Run the app from the source tree (needs `python3-pyside6.qtwidgets` and `python3-pyside6.qtmultimedia` on the host, or run `sudo make install` once) |
| `make i18n` | Update `translations/*.ts` with new strings from the code |
| `make uninstall` | Remove the installed package (`sudo`) |
| `make clean` | Remove generated files |

## Uninstall

```bash
sudo apt remove swl-notes
```

(or `sudo make uninstall` from the source tree). Removing the package does **not** delete your log:
<<<<<<< HEAD
the [[Data Folder]] stays in `~/.local/share/swl-notes/`.
=======
the [[Data Folder]] stays in `~/.local/share/swl-notes/`.
>>>>>>> 53c4a32 (User guide for SWL Notes 1.1.0)
