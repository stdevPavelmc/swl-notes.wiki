# Recordings and attachments

A listening can have any number of recordings, images and other files.

## Recording

1. Choose the input in **Audio rec** on the equipment row (the choice is remembered).
2. Press **🎙 Record** (next to the SINPO), the ⏺ Record button next to the display, or **Ctrl+R**.
3. The button shows the time as `m:ss / max` with a progress bar. Press again (or Ctrl+R) to stop.

- Recordings are **FLAC**, mono, at **24 kHz** by default (16, 22.05, 24 or 48 kHz in ⚙ → Audio).
  Useful audio of a broadcast fits in 2–10 kHz, so a faster rate adds nothing. If the device cannot
  record at 24 kHz, SWL Notes records at 48 kHz and reduces it; the file is always at the rate you
  chose.
- The file is written to disk while recording, so nothing is lost if the app closes suddenly.
- About 1.5 MB per minute: a 2-minute recording takes about 3 MB.
- At the **maximum length** (2:00 by default, ⚙ → Audio) the recording stops by itself and you are
  told.
- **Normalize recordings to −1 dBFS** (⚙ → Audio, off by default): when the recording stops, it is
  scaled so its peak is 1 dB below full scale. The gain goes up or down evenly, without compression,
  and the status bar shows the dB applied.
- Saving the listening while recording stops the recording and includes it. Changing listening,
  opening ⚙ or closing the app asks first.

### Recording GQRX's audio

On Linux with PipeWire, the input **GQRX output (PipeWire)** records **only the audio GQRX plays**,
not the speaker monitor, which would mix in music or desktop sounds. It needs `pw-record`
(package `pipewire-bin`). If GQRX is not playing, nothing is recorded and you are told.

## Playing

Press ▶ **Play** or **Ctrl+P** to play the selected recording, or the latest one if none is
selected, on the playback device of ⚙ → Audio. Press again to stop.

Right-click ⏺ or ▶ for the list of the listening's recordings (*Recording #1 · 0:42 · 21:41z*,
with the one playing marked): choose one to play it. Below are *Stop playback* and
*New recording* / *Stop recording*.

Audio files you attach from the computer (FLAC, WAV, OGG, Opus, MP3) also show their length and
play in the app.

## Images

Press **📷 Image** or **Ctrl+I** to choose images (PNG, JPG, WEBP, GIF, BMP, TIFF). Change the file
filter to *All files* to attach any other file.

## Paste and drag

In the attachments area, press **Ctrl+V** or right-click → **Paste** (enabled only when the
clipboard has something to attach). Handy for screenshots of an SDR waterfall:

- A **screenshot** (an image on the clipboard) is saved as PNG and labelled *Pasted image 21:45z*.
- **Files copied** in the file manager (Ctrl+C) or **dragged** onto the window are attached **as
  they are**, whatever their type, with their file name as the label. Images get a thumbnail, audio
  gets its length and plays in the app, and anything else (a QSL card PDF, a decoder log…) is kept
  as a **file** with the system icon.
- Right-click → **Add files…** opens the file chooser with all types.
- Pasting or dropping an image in **Comments** attaches it too (it is not inserted as text).

## The attachments list

Attachments appear as cards: the length of each recording, a thumbnail of each image, or the icon
of the file. The title shows the count, *Attachments (n)*.

| Action | How |
|---|---|
| Open | Double click: audio plays in SWL Notes, everything else opens with the system application |
| Rename | Right-click → **Rename…** (or F2) |
| Open the folder | Right-click → **Open folder** |
| Delete | **Del** or right-click → **Delete…** (with confirmation; the file goes to the system trash) |

**Renaming** changes only the name shown in SWL Notes; the file on disk keeps its systematic name.

## Unsaved attachments

Attachments of a listening that is **not saved yet** are written to disk straight away and linked
to the listening when you save. If you discard the listening, you are asked first and they go to the
trash. If the app closed unexpectedly, the next start offers them in *New listening*:
*Recovered n unsaved attachments from the last session: save or discard them.*

## File names

Recordings made with SWL Notes get readable names, so you can recognise them in the folder:

```
<kHz>_<station>_<length>_<YYYYMMDD-HHMM>z_<NNN>.flac
1180_Radio-Martí_02m_20261210-0113z_001.flac
```

- the frequency in kHz as in the tree; the station with `-` instead of spaces (accents kept; empty →
  `UNID`);
- the length in rounded minutes (`02m`), or seconds under a minute (`45s`);
- the UTC date and time the recording **started**;
- a counter of that station's recordings in the whole log (001, 002…).

The name is set when the listening is saved; editing the station later does not rename the file.
Images, other files and audio brought from the computer are named like `L000123_img1.png`. See
[[Data Folder]].
