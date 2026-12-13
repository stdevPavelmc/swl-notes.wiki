# Export and backup

## The export dialog

Open it with **⇪ Export…** on the toolbar, **Ctrl+Shift+E**, or right-click → *Export…* on a year,
month, session or band in the tree (that scope is then already chosen).

- **What to export:** *The whole log*, a *Year*, a *Month*, the *Selected session* (or the band you
  right-clicked), or a *UTC range*. Tick *Only what matches the tree search* to export only what the
  tree's search box shows. With nothing selected in the tree, the last session is proposed.
- **Format:** CSV, ADIF or Human Text, each with its options (below).
- **Count:** before exporting you see how many listenings, sessions, bands, radios and antennas are
  included.
- **Preview:** a live preview of the result (the first lines), updated as you change the options.
- **Export to:** the destination file. The proposed name follows the scope, for example
  `swl-notes_2026-02-01_2102z.txt`, `swl-notes_2026-02.csv` or `swl-notes_all.adx`.
- **Include attachment files (makes a .zip):** makes a `.zip` with the exported file and a
  `multimedia/` folder; the paths in the export are relative to the zip. You are warned if an
  attachment file is missing on disk.
- **⧉ Copy to clipboard** copies the text of the export (without attachments). **Export** writes
  the file.

SWL Notes remembers the last format, the options and the destination folder.

## CSV

UTF-8, RFC 4180, one row per listening. Column names are always in English, whatever the interface
language:

```
date_utc,time_utc,listened_min,freq_khz,band,mode,station,language,sinpo,s_avg,s_now,s_min,s_peak,location,grid,radio,antenna,session,comments,attachments
2026-02-01,21:05,7.5,5024.8,60m,AM,Radio Rebelde,Español,44344,S6,S7,S5,S8,Casa,FL03,FT-991A,Hilo largo,d1 21:02z,"Noticiero nacional, QSB lento",5024.8_Radio-Rebelde_02m_20260201-2105z_001.flac;L000002_img1.png
```

- `listened_min`: listened time in minutes with one decimal (empty for listenings saved before this
  existed).
- **One physical line per row:** line breaks in comments become `\ ` and blank lines are removed,
  because many spreadsheets break on line breaks inside quotes.
- Attachments are listed by file name, or in a `.zip` by their path inside it.

Options:

| Option | Choices |
|---|---|
| Separator | Comma ( , ), or Semicolon ( ; ) — Excel / LibreOffice in Spanish open it directly |
| UTF-8 BOM | On / off (helps Excel detect the accents) |
| S-meter in dB relative to S9 | Instead of `S7` / `S9+10dB` |

## ADIF

ADIF 3.1.x, one record per listening, marked as SWL. Two flavours:

- **`.adi`** — ASCII, the most compatible; accents are lost (*Radio Martí* → *Radio Marti*).
- **`.adx`** — XML, UTF-8; keeps the accents in the `*_INTL` fields.

| ADIF field | From |
|---|---|
| `QSO_DATE`, `TIME_ON` | UTC date and time you tuned in (save time minus listened time); without a listened time, the listening's time |
| `QSO_DATE_OFF`, `TIME_OFF` | The save time, only when there is a listened time |
| `FREQ` | Frequency in MHz (`5.0248`) |
| `BAND` | Only for bands defined in ADIF (amateur bands); broadcast bands such as `49m` are left out |
| `MODE`, `SUBMODE` | `AM`, `FM`, `CW`; LSB/USB as `MODE=SSB` with `SUBMODE=LSB` or `USB` |
| `CALL` | The **station name** (broadcasters have no callsign) |
| `SWL` | `Y` |
| `RST_RCVD` | SINPO (`44344`) |
| `COMMENT`, `NOTES` | Comments (single line, or multi-line) |
| `STATION_CALLSIGN`, `OPERATOR` | Your callsign, if you have one |
| `MY_GRIDSQUARE`, `MY_CITY`, `MY_COUNTRY` | Your listening profile (the province goes in `APP_SWLNOTES_PROVINCE`) |
| `MY_RIG`, `MY_ANTENNA` | Radio and antenna |
| `APP_SWLNOTES_…` | SWL Notes' own fields for what ADIF does not cover (language, S levels, session, attachments…) |

The header includes `ADIF_VER`, `PROGRAMID=SWL Notes`, `PROGRAMVERSION` and `CREATED_TIMESTAMP`.

## Human Text

Plain text (`.txt`, UTF-8) to read, paste in a forum or group, or send by email:

```
RX session for February 1, 2026 from 2102 UTC

Legend for the radios/antennas:

* [RA]: Yaesu FT-991A
* [RB]: TECSUN PL-880
* [AA]: Hilo largo
* [AB]: Telescópica integrada

60m
===
5010 - 2113z (12 min) - WRMI Legends, English [RA/AA] S9+10dB SINPO: 44344 Wavescan program
5024.8 - 2118z - Radio Rebelde, Español [RB/AB] S7-9 SINPO: 34344 Noticiero / QSB lento
5025 - 2121z - UNID [RA/AA] S3 sounds like arabic speech

31m
===
9490 - 2141z - R. República, French [RA/AA] S9+20dB good signal
```

- Each session starts with *RX session for &lt;date&gt; from &lt;HHMM&gt; UTC*, then the legend of
  radios and antennas, then each band with its listenings, one per line.
- A line is: `kHz - HHMMz - station, language [radio/antenna] level SINPO: sinpo comments`. Parts
  without a value are left out; line breaks in comments become ` / `.
- The level is the 60-second S-meter average, or a range such as `S7-9` when the signal varied by 2
  S units or more without passing S9. It appears only with an S-meter.
- **Legend:** with one radio and one antenna, the header just says
  `Radio: … · Antenna: …` and lines have no tag. With several, they get codes in order of first
  use: `[RA]`, `[RB]`… for radios and `[AA]`, `[AB]`… for antennas.

Options:

| Option | Default |
|---|---|
| Language of the text (*RX session for…*, *Legend…*) | English, or the interface language. Your own data is never translated |
| Nominal frequency (round to kHz and add the exact one) | Off. Example: `5025 … (5024.850 kHz)` |
| Attachments on each line | Off. Adds `[rec 0:42] [img]` |

## Backup

**⚙ Settings → General → Back up to .zip…** saves your whole log to one `.zip`: a consistent copy of
the database (safe even with the app open), the `multimedia/` folder and your personal dictionary,
without unsaved or temporary files. It remembers the folder you chose.

Use the backup rather than copying the data folder while the app is open: a copy taken while SWL
Notes is running could leave the database inconsistent. See [[Data Folder]].

### Using a backup

The `.zip` holds the contents of the data folder. To bring a log back — on the same computer or on
another one, Linux or Windows — close SWL Notes and unzip the backup into the data folder
(`~/.local/share/swl-notes` on Linux, `%LOCALAPPDATA%\swl-notes` on Windows, `SWL Notes\data` for
the portable copy), replacing what is there. Or keep it elsewhere and start SWL Notes with
`--data-dir` pointing to the unzipped folder.
