# Settings

Open **⚙ Settings** from the toolbar or with **Ctrl+,**. Nothing is written until you press
**Save**; **Cancel** discards every change, including the theme preview.

The tabs that manage lists (listening profiles, radios, antennas) have the list on the left, the
form on the right, and the buttons **＋ Add**, **Duplicate** and **Archive**. An archived item no
longer appears in the drop-downs, but old listenings keep it; it is shown in italics and can be
brought back with **Restore**.

## Listener

| Setting | Notes |
|---|---|
| First name, Last name | Used in exports, reports, shares |
| Callsign | Optional. Goes to ADIF `STATION_CALLSIGN` / `OPERATOR` |
| Physical QSL Address | Up to 4 lines (empty lines are dropped). Added to the email reception reports so stations can mail you a paper QSL card |
| ITU region | Region 1 — Europe, Africa, Middle East · Region 2 — Americas · Region 3 — Asia and Oceania · **Extended — all regions** (default) |
| Interface language | Automatic (system language), or one of the installed translations: English (default) and Español |

**ITU region.** Band edges follow your region. *Extended* uses the widest limits of the three
regions, so every band is recognised, even those that do not exist in your region (for example long
wave in the Americas). In exchange, some frequencies can land in a band that does not apply to
them in your region, such as 7250 kHz, classed as 41m although in Region 2 it is amateur radio.
Changing the region recalculates the band of all saved listenings and tells you how many changed.

**Interface language.** A dialog says the change applies when SWL Notes restarts, with
**Restart now** and **Later**. *Restart now* first checks that there are no unsaved changes or a
recording in progress. The `SWL_NOTES_LANG` environment variable overrides this setting (see
[[Data Folder]]).

## Listening profiles

The places you listen from: **Name** (for example *Home — Havana*), **Country**,
**Province / state**, **City** and an optional **Grid locator** (Maidenhead, 4 or 6 characters:
`AA00` or `AA00aa`, checked). The city, country and grid are used in exports, reports, *Search for
it* (including whether it is day or night there) and shares.

## Radios

Name and **This radio supports CAT control (hamlib)**. With CAT: the connection (launch `rigctld`,
connect to an existing `rigctld`, or GQRX remote control), its parameters, the *Advanced — CAT
timing* section and **Test connection**. Everything is explained in [[Radios and CAT]].

## Antennas

A list of antennas, each with a name and optional notes (length, height, orientation…). Two are
created at first: *Built-in telescopic* and *Long wire* (named in the interface language at the
time the data folder was created).

## Audio

| Setting | Default | Notes |
|---|---|---|
| Recording device | — | With a **Test** level meter. A note says whether the device records at the chosen rate directly or is reduced from 48 kHz. *GQRX output (PipeWire)* records only GQRX's audio |
| Playback device | System default | Where recordings play |
| Maximum recording length | 2:00 | A recording stops by itself at this length |
| Sample rate | 24 kHz | 16, 22.05, 24 or 48 kHz |
| Normalize recordings to −1 dBFS | Off | Scales each recording so its peak is at −1 dBFS |

See [[Recordings and Attachments]].

## General

| Setting | Default | Notes |
|---|---|---|
| Appearance | Follow the system | **Follow the system**, **Light** or **Dark**; applied at once |
| Station tolerance | ±5 kHz | Earlier stations within this distance are suggested |
| Maximum pause within a session | 30 min | A listening saved after this pause starts a new session |
| Band dial history | 7 days | The band dial shows in cyan the stations of older sessions logged in these last days within an hour of the current time |
| Suggested languages | the ten starting languages | One per line; shown in the Language list after the ones you have already used |
| Mastodon server | — | Your Mastodon server, for the Mastodon share button (asked the first time if empty) |
| Data folder | — | Where your data lives, with **Open folder**. Another folder can be used with `--data-dir` or `SWL_NOTES_DIR` |
| Back up to .zip… | — | See [[Export and Backup]] |
| EiBi schedules | Download automatically: on | The status of the list (for example `B26 · downloaded 2026-12-05 · 8869 entries`) and **Update now** |

### Theme

*Follow the system* uses the desktop's palette and follows it if you change the desktop theme with
the app open. *Light* and *Dark* set SWL Notes' own palette, because not every Linux desktop honours
the colour-scheme request. The LED display is always green on black.

### EiBi schedules

SWL Notes uses the free [EiBi](http://www.eibispace.de/) shortwave schedules by Eike Bierwirth.
EiBi publishes one file per season: **A** (summer, from the last Sunday of March) and **B**
(winter, from the last Sunday of October); `B26` is winter 2026/27.

- A few seconds after start-up, in the background, SWL Notes checks for the current season's file,
  **at most once a day**, and downloads it only if it changed. *Update now* forces the check.
- When a new season starts and its file is not published yet, the previous season's list is used,
  and the new one is tried again on the next start.
- A downloaded file that does not look like an EiBi list never replaces the good one.
- Without network, the list already in the folder is used, without nagging; the status is here and
  in the tooltip of the EiBi group.
- It is a plain HTTP GET to eibispace.de; none of your data is sent. Untick *Download
  automatically* to turn it off.
- Files are kept in `eibi/` in the [[Data Folder]], including older seasons for looking up old
  listenings.
