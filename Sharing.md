# Sharing

Under the email buttons, on the right of the attachments list, there is a row of share buttons:
**𝕏 · Facebook · Reddit · Bluesky · Mastodon**. They work on the same listening as the email
report: the one shown, or in *New listening* mode the one you just saved (if you are editing with
changes, they are saved first).

**SWL Notes does not post anything.** It prepares the post; you check it and publish it yourself.

## What happens when you click

No network lets a link preload images or files, so a click does three things:

### 1. The post opens in your browser

A new post opens with the **text already written**, in English: the station (the Station Book name
if it is there), kHz and band, UTC date and time, mode, language, SINPO, receiver and antenna, your
city, your comments cut to fit the network, and `#SWL #shortwave #DX`.

| Network | What opens |
|---|---|
| **𝕏** | A new post with the text (up to 280 characters) |
| **Bluesky** | A new post with the text (up to 300 characters) |
| **Mastodon** | A new post on your server with the text (up to 500 characters) |
| **Reddit** | A new text post with a title and the full report; choose the community (for example r/shortwave) on Reddit's page |
| **Facebook** | facebook.com; Facebook only shares web links, so the post text is put on the clipboard |

**Mastodon** needs your server (for example `mastodon.social` or `mastodon.radio`). SWL Notes asks
the first time; you can change it in ⚙ → General → *Mastodon server*.

### 2. An info card goes to the clipboard

A 1280×720 **info card** with the station, kHz, date, SINPO and your name is always made and put on
the clipboard: press **Ctrl+V** in the post to paste it. (On Facebook the clipboard holds the text
and the card.)

### 3. A folder opens with everything to upload

The folder `share/L000123/` inside your [[Data Folder]] opens in the file manager, with everything
you can drag into the post:

- the info card;
- the listening's images and other files;
- `post.txt` with the post text;
- if the listening has a recording, an **MP4 video** — networks do not accept audio on its own.

The **video** is a slideshow: the info card, then each image of the listening, each shown for the
same time, spread over the length of the recording. It is made by `ffmpeg` (H.264 + AAC,
1280×720). Without `ffmpeg`, you are told and everything else is still shared; install it with
`sudo apt install ffmpeg`.

The folder is rebuilt each time you share that listening.

## Instagram

Instagram does not allow posting from a link, so there is no Instagram button. You can still upload
the card, images or video from the share folder by hand.
