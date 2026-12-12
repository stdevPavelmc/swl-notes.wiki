# Sessions and tree

## Automatic sessions

A **session** groups consecutive listenings with **no pause longer than 30 minutes** between them.
You never create one by hand.

- A session **can cover several bands**: changing band does not start a new one.
- The **active session** is the most recent one whose last listening (or its start, if it has no
  listenings yet) was 30 minutes ago or less.
- When you save in *New listening* or *Viewing*: if there is an active session, the listening goes
  there; otherwise a **new session** starts at the current UTC time and the status bar says so.
- A new session uses the location, radio, antenna and audio input selected at that moment.
- **Editing** an old listening does not move it to another session and does not reactivate its
  session.
- **＋ New session (Ctrl+N)** starts a new session even if the active one is still open — for
  example when you change location. A session started this way that gets no listenings is removed
  when you close the app.
- **UTC midnight:** a session that starts at 23:50 and continues at 00:10 stays whole on the day
  and month it **started** (*Session d31, 23:50z*).
- The mode strip shows, for example, *Session d1, 21:02z · last listening 12 min ago*, and turns
  amber when less than 5 minutes are left before the next listening would open a new session.

The 30-minute pause is set in ⚙ → General → *Maximum pause within a session*.

## The tree

The left panel shows your log as **Year › Month › Session › Band › Frequency**:

```
▾ 2026
  ▸ January
  ▾ February
    ▸ Session d1, 02:15z
    ▾ Session d1, 21:02z          active
      ▾ MW
          670 - Radio Progreso
          800 - TWN
          1180 - Radio Martí          🎙🖼
      ▾ 49m
          5010 - WRMI Legends
          5024.8 - Radio Rebelde      🎙
    ▸ Session d3, 23:40z
```

| Level | Format | Example |
|---|---|---|
| Year | number | `2026` |
| Month | name in the interface language | `February` |
| Session | `Session d<day>, <HH:MM>z`: day of the month and UTC start time | `Session d1, 21:02z` |
| Band | short name | `MW`, `49m`, `FM` |
| Frequency | `<kHz> - <station>` | `5024.8 - Radio Rebelde` |

- **Order:** years, months and sessions in chronological order; bands and frequencies from low to
  high. A frequency heard twice in a session appears twice, ordered by time.
- The active session is in **bold**, labelled *active*. When the app opens, the tree expands to it
  (or to the last session).
- Icons show attachments (🎙 recording, 🖼 image, 📎 other file). Everything else is in the **tooltip**: the
  session's location, radio and antenna, the number of listenings, and the time and level of each.
- **One click** on a node with children expands or collapses it. **One click** on a frequency loads
  it in *Viewing* mode.
- **Keyboard:** ↑/↓ move, ←/→ collapse/expand, Enter views, F2 edits, Del deletes.

### Context menus

| Node | Actions |
|---|---|
| Year, month | Export…, Delete… |
| Session | Export…, Delete…, Merge with previous session, Merge with next session |
| Band | Export…, Delete… |
| Frequency | View, Edit, Delete… |

*Export…* opens the export dialog with that node already chosen — see [[Export and Backup]].

## Search

The search box above the tree (**Ctrl+F**) filters the tree by station name or kHz.

## Bands

The band of each listening is worked out from its frequency, in this order:

1. **Broadcast bands:** LW, MW, 120m, 90m, 75m, 60m, 49m, 41m, 31m, 25m, 22m, 19m, 16m, 15m, 13m,
   11m and FM.
2. **Amateur bands:** 160m … 10m, 6m, 2m and 70cm, plus the **citizens band (CB)**,
   26 965–27 405 kHz.
3. **Just outside a band:** a frequency up to 50 kHz outside a shortwave broadcast band (120m to
   11m) counts as the nearest one. For example 9930 kHz goes to **31m** (9400–9900).
4. Anything else is a **utility** range in MHz, such as `4-5MHz`.

The band edges depend on your **ITU region** (⚙ → Listener). *Extended*, the default, takes the
widest limits of the three regions so every band is recognised. Changing the region recalculates
the band of every saved listening and rearranges the tree.

## Merging sessions

If a session was interrupted and split in two, right-click one of them in the tree:

- **Merge with previous session** (Ctrl+Shift+↑)
- **Merge with next session** (Ctrl+Shift+↓)

Merging is possible when there is **1 hour or less** between the last listening of the first
session and the start of the second (even on different days) and both have the **same location**.
The menu item shows the gap between them (for example *— 15 min apart*); when merging is not
possible it is greyed out with the reason (*more than 1 h*, *another location*). You are
asked to confirm, with the numbers. The listenings of the second session move to the first, which
keeps its start time, and the second session disappears. **This cannot be undone.**

## Deleting

You can delete years, months, sessions, bands, listenings and attachments: right-click →
*Delete…*, or select and press **Del**.

- The confirmation lists **what will be deleted** — sessions, listenings, recordings and images,
  for example *This will delete 1 session, 14 listenings, 6 recordings and 3 images.* The default
  button is **Cancel**.
- Recording, image and file attachments go to the **system trash**, not deleted for good.
- A session left with no listenings after a deletion is deleted too, and the confirmation counts
  it.
- If a file cannot be moved to the trash, it stays where it is and you are told.
