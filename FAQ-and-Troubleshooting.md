# FAQ and troubleshooting

## General

**Which systems are supported?**
Ubuntu 26.04, on amd64 and arm64. Other distributions are not supported for now. See
[[Installation]].

**Can I import logs from other programs?**
No, importing is not supported for now. SWL Notes exports to CSV, ADIF and text.

**Why is everything in UTC?**
So that sessions, logs and reports agree wherever the listener and the station are. The status bar
always shows a UTC clock.

**I changed the interface language and nothing happened.**
The new language is used when SWL Notes restarts: choose **Restart now** in the dialog, or restart
later. If `SWL_NOTES_LANG` is set in your environment, it overrides the setting.

**I uninstalled SWL Notes. Is my log gone?**
No. Removing the package leaves your [[Data Folder]] (`~/.local/share/swl-notes/`) in place.

**Where did a deleted recording or image go?**
To the system trash. You can restore the file from there, but the listening no longer points to it.

## Windows

**Windows says it protected my PC when I run the setup.**
The files are not signed yet. Click **More info → Run anyway**. You can compare the file with
`SHA256SUMS` on the release page.

**My antivirus deletes or blocks `swl-notes.exe` or `rigctld.exe`.**
A false positive, common with programs packed like SWL Notes. Restore the file and add an
exception, and please report it to your antivirus vendor.

**My radio's COM port is not in the list.**
Plug the radio in and switch it on before opening ⚙ Settings, install its USB driver (Silicon Labs
CP210x for most Yaesu and Icom radios), and look for the port in *Device Manager → Ports (COM &
LPT)*. You can type the port name, such as `COM12`, into the box.

**The report email opens without attachments.**
Your default mail program does not accept drafts through Simple MAPI (the built-in Mail app does
not). Choose Outlook or Thunderbird in *Settings → Apps → Default apps → Email*, or attach the files
by hand.

**Can I move my log between Linux and Windows?**
Yes: make a backup (⚙ → General → *Back up to .zip…*) on one system, close SWL Notes on the other
and unzip the backup into its data folder (see [[Export and Backup]]).

## Radio and CAT

**My radio has no CAT. Can I still use SWL Notes?**
Yes. Leave *This radio supports CAT control (hamlib)* unticked. Set the frequency on the LED
display and choose the mode yourself. The S-meter stays greyed out; SINPO is always available.

**Does SWL Notes ever transmit?**
No. CAT is receive only: SWL Notes never sends PTT or any transmit command.

**The ● CAT indicator is red.**
Click it to retry now; SWL Notes also retries by itself. Then check in ⚙ → Radios with **Test
connection**:
- *Launch rigctld*: the hamlib model, serial port and speed must match the radio. If another
  program (WSJT-X, fldigi, another `rigctld`) already has the serial port, choose *Connect to an
  existing rigctld (client mode)* and point it at that `rigctld` instead.
- *Existing rigctld*: check the host and port (default `127.0.0.1:4532`) and that `rigctld` is
  running.
- *GQRX*: check that **Tools → Remote control** is on in GQRX and the port (default `7356`).

**The display jumps or the radio is sluggish.**
Old or slow radios (for example 4800 bps) may need slower polling: set *Frequency polling* to
500–1000 ms in ⚙ → Radios → *Advanced — CAT timing*, or use **Test connection** and **Apply** its
suggestion.

**The S-meter is greyed out even with CAT.**
The radio does not report its signal level through hamlib, or *S level polling* is 0.

**With GQRX the S-meter reads too high or too low.**
GQRX gives the level in dBFS, which depends on the SDR's gain. Adjust *S9 is … dBFS* for that
radio; **Test connection** shows the current dBFS.

## Audio

**"No recording device found."**
SWL Notes sees no audio input. Check that the device is connected and visible to the system, then
reopen ⚙ → Audio. From a source checkout, `python3 -m swl_notes.tools.audio_probe --list` lists the
devices it sees (with `PYTHONPATH=src`).

**"This device cannot record at … kHz."**
Choose another sample rate in ⚙ → Audio, or another device. A device that only records at 48 kHz
is fine for 24 kHz: SWL Notes reduces it.

**The GQRX output input is missing, or records nothing.**
*GQRX output (PipeWire)* needs PipeWire and `pw-record` (`sudo apt install pipewire-bin`). GQRX must
be playing audio; if it is not, nothing is recorded and you are told.

**The recording stopped by itself.**
It reached the maximum length (2:00 by default). Change it in ⚙ → Audio → *Maximum recording
length*.

**Recordings are too quiet.**
Turn on *Normalize recordings to −1 dBFS* in ⚙ → Audio.

## EiBi schedules

**The Station drop-down shows no EiBi stations.**
- The list may not be downloaded yet: it is fetched a few seconds after start-up, at most once a
  day. Check the status in ⚙ → General → *EiBi schedules* and press **Update now**.
- *Download automatically* may be off.
- Without network and with no list ever downloaded, the EiBi group does not appear.
- There may simply be no broadcast on the air at that frequency (±1 kHz) and UTC time.

**A new season started but the old list is used.**
EiBi often publishes the new season's file late. Until it appears, SWL Notes uses the previous
season's list and tries again on the next start.

**Why does the band dial not show EiBi stations on MW?**
The dial shows EiBi stations only for shortwave broadcast (1.7–30 MHz), never LW or MW.

## Reports and sharing

**✉ Email Report to Station is greyed out.**
The listening's station is not in the [[Station Book|Station Book and Reports]] (by name or alias),
or it has no email. Add it in 📖 Station Book, or use **✉ Email Report** and type the address.

**The email opened without the attachments.**
`xdg-email` was not found, so a `mailto:` link was used. Install `xdg-utils`
(`sudo apt install xdg-utils`) or attach the files by hand. SWL Notes never sends the email itself.

**Sharing made no video.**
The video needs `ffmpeg`: `sudo apt install ffmpeg`. It is made only when the listening has a
recording. Everything else is shared anyway.

**Mastodon opened the wrong server.**
Change it in ⚙ → General → *Mastodon server*.

**🔎 Search for it or a share did not open the browser.**
SWL Notes uses `xdg-open` (from `xdg-utils`) and falls back to the system's default browser.

## Bands and sessions

**Why is 7250 kHz shown as 41m?**
With the ITU region set to *Extended* (the default), band edges are the widest of the three
regions. Choose your own region in ⚙ → Listener to use its exact limits.

**Why is 9930 kHz in 31m?**
Frequencies up to 50 kHz outside a shortwave broadcast band count as the nearest band.

**My session was split in two.**
Right-click one of them in the tree → *Merge with previous session* / *Merge with next session*.
It is possible when the gap is 1 hour or less and both have the same location. See
[[Sessions and Tree]].

**A session I forced with ＋ New session disappeared.**
A forced session that got no listenings is removed when you close the app.
