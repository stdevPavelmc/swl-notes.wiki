# SWL Notes

**SWL Notes** is a shortwave listening (SWL) logbook for Linux. Open it, tune in, and log what you
hear: the station, when (always in UTC) and how — mode, language, S-meter and SINPO — with
comments, FLAC recordings, screenshots and any other file. The interface is in English and
Spanish.

This wiki describes version **1.1.0**.

## Main ideas

- **Everything in UTC.** Dates, times, sessions and exports always use UTC.
- **Quick to log.** Open the app, tune and save. Sessions create themselves.
- **CAT is optional.** It works just as well with a portable radio without control as with a radio
  controlled through hamlib or GQRX. With CAT, frequency, mode and signal level are read for you.
- **Portable data.** Everything lives in one folder: copy the folder and you keep the whole log.
- **Free software.** GPL-3.0-or-later.

## Features

- **Always ready to log.** The panel starts on *New listening*; a session is created when you save.
  A short first-run wizard asks for your name, location and radio.
- **Sessions tree** by year › month › session › band › frequency, with search by station or kHz.
  A session split by an interruption can be merged back with its neighbour.
- **LED frequency display** driven by keyboard, mouse clicks or the wheel, with the band and mode
  next to it, a needle S-meter, and a list of the broadcast, CB, FM and HF amateur bands of your
  ITU region (Ctrl+B).
- **Band dial** above the display, with the stations of the active session (green), of recent
  sessions around this hour (cyan) and of the EiBi schedule on the air now (amber).
- **Station suggestions** from your own log within ±5 kHz, and from the **EiBi** broadcast
  schedules, downloaded in the background.
- **SINPO** with a guide while you type and a reference table (ⓘ); O is filled in for you.
- **Listened time**, counted live from the moment you tune in.
- **🔎 Search for it**: a web search for what is on the frequency.
- **CAT** through hamlib `rigctld` (one you already run, or one SWL Notes starts) or through
  **GQRX** remote control. Receive only: SWL Notes never sends PTT or any transmit command.
- **Recordings** in FLAC from any audio input, or only GQRX's output through PipeWire; images,
  screenshots and any other file by button, drag and drop or Ctrl+V.
- **📖 Station Book** with stations' emails, contact person, address, notes and aliases, and
  **✉ Email Report to Station**: a reception report opened as a draft in your mail program.
- **Share** on X, Facebook, Reddit, Bluesky and Mastodon, with an info card and a slideshow video
  of the recording.
- **Export** to CSV, ADIF (`.adi` / `.adx`) and Human Text, optionally as a ZIP with the
  attachments, and a one-click **backup**.
- **Light, dark or system theme**, applied at once.

## Pages

| Page | What it covers |
|---|---|
| [[Installation]] | Installing the `.deb`, optional packages, building from source, uninstalling |
| [[Getting Started]] | First-run wizard, the main window, your first listening, saving and sessions |
| [[Logging]] | The listening panel in detail: modes, frequency display, band dial, station, SINPO, listened time, Search for it |
| [[Sessions and Tree]] | Automatic sessions, the tree, search, merging sessions, deleting |
| [[Radios and CAT]] | hamlib `rigctld`, GQRX, connection test and polling |
| [[Recordings and Attachments]] | Recording, playing, images, pasting, any file, renaming |
| [[Station Book and Reports]] | The Station Book, aliases, emailing reception reports |
| [[Sharing]] | Sharing a listening on social networks |
| [[Export and Backup]] | CSV, ADIF, Human Text, ZIP with attachments, backup |
| [[Settings]] | Every tab of the ⚙ Settings dialog |
| [[Keyboard Shortcuts]] | All the shortcuts |
| [[Data Folder]] | Where your data lives and how to move it |
| [[FAQ and Troubleshooting]] | Common questions and problems |
| [[Contributing]] | Branches, pull requests, translations, tests, credits, releases |

## Credits

Broadcast schedules: [EiBi](http://www.eibispace.de/) by Eike Bierwirth. CAT:
<<<<<<< HEAD
[Hamlib](https://hamlib.github.io/).
=======
[Hamlib](https://hamlib.github.io/).
>>>>>>> 53c4a32 (User guide for SWL Notes 1.1.0)
