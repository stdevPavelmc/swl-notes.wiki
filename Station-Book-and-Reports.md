# Station Book and reports

After a listening you may want to send the station a **reception report** by email, with the
recording and images attached, to ask for a QSL. The Station Book keeps the stations' addresses for
that.

## The Station Book

Open it with **📖 Station Book** on the toolbar (to the right of *Export…*) or **Ctrl+Shift+B**. It
is a separate window:

- on the left, the stations in alphabetical order, with a search box (name, alias, email…);
- on top, the buttons **＋ Add**, **Save** (Ctrl+S), **Revert**, **Delete**, **Merge / Alias…** and
  **Add from log**;
- on the right, the fields of the selected station.

| Field | Content |
|---|---|
| Station | The real name; unique (case does not matter) |
| Contact person | QSL manager, frequency manager… |
| Email | One or more, separated by `, `. You are warned if one does not look like an address |
| Address | Two lines: street or P.O. Box, then city, postal code, country |
| Notes | Free text |
| Aliases | One per line: short forms and typos (*R. Romania Int.*, *RRI*…) |

The Station Book is **independent** of the names you type in listenings, which it never changes (a
listening can say *channel 292?* because you were not sure). A listening finds its station in the
book by name or alias, ignoring case, spaces, `?` and `{…}`.

### Merge / Alias

When the same station is in the book twice (say *RRI* and *Radio Romania International*),
right-click the wrong one (or use the **Merge / Alias…** button) and choose the real station. The
one you clicked is removed from the book; its name and aliases become aliases of the real one,
together with any emails the real one does not have, and the real station's empty fields (contact,
address, notes) are filled in.

### Add from log

**Add from log** adds the stations of your listenings that the book does not know yet (by name or
alias; `UNID` is skipped).

Deleting a station from the book does not touch its listenings.

## Emailing a reception report

On the right of the attachments list there are two buttons:

| Button | What it does |
|---|---|
| **✉ Email Report to Station** | Enabled when the listening's station is in the Station Book and has an email. The draft is addressed to its emails and greets the contact person |
| **✉ Email Report** | The same draft without a recipient |

The report is for the listening shown, or in *New listening* mode, for the one you just saved (if
you are editing with changes, they are saved first).

The report is **in English**:

- **Subject:** *Reception report: station, kHz, date time UTC*.
- **Body:** station, date, times (start–end with the listened time), frequency and band, mode,
  language, SINPO, S level (average, minimum and peak), receiver, antenna, location with locator,
  your comments, the list of attachments and a request for a QSL, signed with your name, callsign
  and city.
- **Paper QSL:** if you filled in *Physical QSL Address* in ⚙ → Listener, the report adds
  "For a paper QSL card, my postal address is:" with those lines, right after the QSL request.
- **Attachments:** the listening's recordings, images and files.

**SWL Notes does not send anything.** It opens a draft in your system's mail program, with the
attachments, and you review it and send it yourself:

- **Linux:** through `xdg-email` (package `xdg-utils`), in Thunderbird, Evolution, KMail…
- **Windows:** through Simple MAPI, in the default mail program — Outlook, Thunderbird, eM Client…
  (set it in *Settings → Apps → Default apps → Email*). The Mail app built into Windows does not
  take drafts this way.

Otherwise a `mailto:` link opens with the text only, and you are told to attach the files by hand.

See also [[Sharing]] to post a listening on social networks.
