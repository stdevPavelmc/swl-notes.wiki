# Installation

SWL Notes runs on **Ubuntu 26.04** (a `.deb` package) and, since version 2.0.0, on
**Windows 10 and 11, 64-bit** (an installer or a portable `.zip`). Other systems are not supported
for now.

## Install on Ubuntu

1. Download `swl-notes_<version>_all.deb` (the newest one) from the
   [GitHub Releases](https://github.com/stdevPavelmc/swl-notes/releases) page.
2. Install it with `apt`, which also installs the dependencies:

   ```bash
   sudo apt install ./swl-notes_*_all.deb
   ```

There is one package for all architectures (`Architecture: all`); it is built and tested on both
**amd64** and **arm64**.

After installing, SWL Notes appears in the applications menu; from a terminal, run `swl-notes`.
hamlib's `rigctld` comes with it as a dependency (`libhamlib-utils`), as do the Spanish and English
spelling dictionaries.

## Install on Windows

Download one of these from the [GitHub Releases](https://github.com/stdevPavelmc/swl-notes/releases)
page (the newest version):

| File | What it is |
|---|---|
| `swl-notes-<version>-windows-x64-setup.exe` | **Installer.** Installs SWL Notes for your user in `%LOCALAPPDATA%\Programs\SWL Notes`, without administrator rights, with a Start-menu entry (and a desktop icon if you want). |
| `swl-notes-<version>-windows-x64-portable.zip` | **Portable.** Unzip it anywhere — a USB stick too — and run `SWL Notes\swl-notes.exe`. Its data folder is `SWL Notes\data`, next to the program. |

Both include everything: **Hamlib** (SWL Notes starts its own `rigctld`), **ffmpeg** (for the
video when sharing) and the Spanish and English spelling dictionaries. Nothing else to install.

**SmartScreen.** The files are not signed yet, so the first time Windows may say it protected your
PC. Click **More info → Run anyway**. Check the file against `SHA256SUMS` on the release page if
you want to be sure it is the original.

**Radio drivers.** Radios with a USB cable appear as COM ports once their driver is installed —
for example the Silicon Labs CP210x driver for most Yaesu and Icom radios. See
[[Radios and CAT]].

### Updating on Windows

- **Installer:** download the newer setup and run it. It finds the installed SWL Notes, closes it
  if it is running, replaces the program and keeps your data and settings. Silent update:
  `swl-notes-<version>-windows-x64-setup.exe /SILENT /CLOSEAPPLICATIONS`.
- **Portable:** close SWL Notes and unzip the newer `.zip` over the old folder. The `.zip` has no
  `data` folder, so your log stays.

### Uninstalling on Windows

*Settings → Apps → SWL Notes → Uninstall* (or *Uninstall SWL Notes* in the Start menu). Your data in
`%LOCALAPPDATA%\swl-notes` stays; delete that folder yourself if you want. The portable copy is
removed by deleting its folder (including `data`, so back it up first).

## Optional packages (Ubuntu)

| Package | What it adds |
|---|---|
| `xdg-utils` (recommended) | `xdg-email` opens reception reports in your mail program with the attachments; `xdg-open` opens the browser for *Search for it* and sharing |
| `qt6-svg-plugins` (recommended) | Displays the SVG application icon |
| `ffmpeg` (suggested) | Makes the MP4 video when you share a listening that has a recording |
| `gqrx-sdr` (suggested) | The GQRX SDR receiver, which SWL Notes can control (see [[Radios and CAT]]) |
| `pipewire-bin` (suggested) | `pw-record`, needed to record only GQRX's audio output |

Install any of them with `sudo apt install <package>`.

## Build from source (Ubuntu)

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

## Uninstall (Ubuntu)

```bash
sudo apt remove swl-notes
```

(or `sudo make uninstall` from the source tree). Removing the package does **not** delete your log:
the [[Data Folder]] stays in `~/.local/share/swl-notes/`.

## Build the Windows version

On a Windows PC with Python 3.12 and [Inno Setup 6](https://jrsoftware.org/isinfo.php):

```bat
git clone https://github.com/stdevPavelmc/swl-notes.git
cd swl-notes
python -m pip install -r windows\requirements.txt
python windows\build.py
```

The installer and the portable `.zip` appear in `build\windows\out`. GitHub Actions builds and
tests them on every push (`.github/workflows/windows.yml`).

