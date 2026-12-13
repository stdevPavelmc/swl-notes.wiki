# Data folder

Everything SWL Notes keeps lives in **one folder**:

```
~/.local/share/swl-notes/
```

(or `$XDG_DATA_HOME/swl-notes` if you set `XDG_DATA_HOME`). On **Windows** it is
`%LOCALAPPDATA%\swl-notes` (for example `C:\Users\you\AppData\Local\swl-notes`), and
`SWL Notes\data` for the portable copy. The contents are the same on both systems, so a backup
made on Linux can be unzipped on Windows and the other way round (see [[Export and Backup]]). Settings are stored inside the database
too, so nothing goes to `~/.config`. ⚙ Settings → General → *Data folder* shows the folder and has
an **Open folder** button; the About box (F1) shows it as a link.

## Contents

```
~/.local/share/swl-notes/
├── swl-notes.sqlite                 # the log and all settings
├── dictionary.txt                   # words you added to the dictionary
├── eibi/                            # downloaded EiBi schedules
│   ├── sked-a26.csv
│   ├── sked-b26.csv
│   ├── README.TXT
│   └── state.json
├── share/                           # folders prepared for sharing (rebuilt on each share)
│   └── L000123/
└── multimedia/
    └── 2026/02/01/                  # UTC date of the listening
        ├── 5024.8_Radio-Rebelde_02m_20260201-2141z_001.flac   # recordings made in the app
        ├── L000123_rec1.flac            # audio brought from the computer
        ├── L000123_img1.png             # images
        └── L000123_file1.pdf            # any other attached file
```

- Recordings made in SWL Notes have readable names (see
  [[Recordings and Attachments]]). Older recordings named like `L000123_rec1.flac` are renamed by
  themselves at start-up.
- Attachments of a listening not saved yet wait in `multimedia/.pending/` until you save.
- Each EiBi season takes about 0.5 MB.

## Portability

The database stores **relative paths**, so the folder can be moved or copied to another computer
and you keep the whole log.

- Close SWL Notes before copying the folder, or use **⚙ → General → Back up to .zip…**, which makes
  a consistent copy even with the app open. See [[Export and Backup]].

## Using another folder

To use a different folder — for example on a USB stick:

```bash
swl-notes --data-dir /media/usb/swl-notes
```

or set the environment variable:

```bash
SWL_NOTES_DIR=/media/usb/swl-notes swl-notes
```

`--data-dir` wins over `SWL_NOTES_DIR`, which wins over the default folder.

## Command line and environment

| Option / variable | Effect |
|---|---|
| `--data-dir <folder>` | Use `<folder>` as the data folder |
| `--version` | Print the version and exit |
| `SWL_NOTES_DIR` | Data folder, when `--data-dir` is not given |
| `SWL_NOTES_LANG` | Interface language code (for example `es`), overriding the language chosen in ⚙ Settings |
| `XDG_DATA_HOME` | Parent of the default data folder |

For example, `SWL_NOTES_LANG=es swl-notes` starts SWL Notes in Spanish whatever the setting says.
