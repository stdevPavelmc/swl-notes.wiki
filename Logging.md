# Logging

This page covers the right-hand panel of the main window, where you log a listening.

## The three modes

The panel is always in one of three modes, shown by the colour of the mode strip. You always know
whether **Save** creates a listening or changes an existing one.

| Mode | Strip | How you get there | What you can change | Save (Ctrl+Enter) |
|---|---|---|---|---|
| **New listening** | green | When the app opens, with ＋ New session, or after saving | Everything | Creates a listening in the active session, or in a new session if there is none |
| **Viewing** | grey | Click a frequency in the tree, or *View* in its menu | Frequency, mode, station, language, SINPO and comments, as a starting point; the session data are read-only | Creates a **new** listening with the current UTC time |
| **Editing** | amber | ✎ Edit, Ctrl+E / F2, or *Edit* in the tree menu | Everything, attachments included | **Changes** the existing listening. Esc cancels |

- The strip turns amber in *New listening* too when less than 5 minutes are left before the next
  listening would start a new session.
- A "●" in the strip means unsaved changes.

**Saving from Viewing** makes a copy:

- The new listening goes to the active session (or to a new one).
- If you did not change the comments, SWL Notes asks *Reuse the previous comment?* —
  **Reuse** or **Edit**.
- Attachments of the original are **not** copied.

**With CAT**, opening a listening from the tree tunes the radio to its frequency and mode (if a
recording is running, you are asked first). In *New listening* and *Viewing*, the display follows
the radio and the radio follows the display. In *Editing* the old listening is **decoupled** from
the radio: turning the dial does not change what you are correcting. CAT always uses the radio
selected in the equipment row, not the one stored in the listening you are looking at.

## Frequency display

Ten green LED digits in Hz (up to 9.999 GHz), grouped by three; leading zeros are dimmed.

- **Mouse:** click the upper half of a digit for +1 and the lower half for −1; the wheel does the
  same. Digits carry and borrow (9 + 1 → 0 and the next digit goes up). Hovering a digit lights it
  and shows ▲/▼.
- **Keyboard:** ←/→ choose a digit, ↑/↓ (and Page Up / Page Down) change it. Type a number to enter
  the frequency in kHz and press Enter (Esc cancels).
- **Double click** opens a field to type the frequency.
- The **band** and **mode** are shown to the right of the digits.
- The limits are 0 Hz and the top of the display, or the radio's range if hamlib reports it.

### Band list

Click the band box (left or right click), or press **Ctrl+B**, to open a list in the same LED style
with two columns:

- **Broadcast:** LW, MW, 120m … 11m, CB and FM, tuned in AM (FM in FM).
- **Amateur radio (HF):** 160m … 10m, in LSB below 10 MHz and USB above (60m in USB).

Each row shows the band edges in kHz for your ITU region (see [[Settings]]). Bands that do not
exist in your region are greyed out. Choosing a band tunes to its lower edge (LW and MW to their
first channel) with its mode, as if you had typed it; with CAT the radio follows. Use the arrows,
Enter and Esc from the keyboard.

### S-meter

With a radio that reports its signal level by CAT, a needle S-meter sits on the left of the
digits: S1 … S9 and +20, +40, +60 dB. Yellow ticks under the scale mark the lowest and highest
level and a green triangle the average of the last 60 seconds. They reset when the frequency
changes. The tooltip gives *now · 60 s average · min · peak*. The four values are saved with the
listening. Without a level from the radio, the meter is dimmed and its tooltip explains why.

## Band dial

Between the equipment row and the LED display, a classic dial shows the current band, plus 15 % on
each side (shaded). Under the scale are the stations:

| Colour | Stations |
|---|---|
| **Green** | All stations of the active session |
| **Cyan** | Stations of older sessions logged in the last 7 days within an hour of the current time; one mark per frequency and each name once (if the active session has it, it stays green). The number of days is *Band dial history* in ⚙ → General |
| **Amber** | EiBi stations on the air now — broadcast only and only on shortwave (1.7–30 MHz): never LW or MW, and no utility, digital (DRM), military, Volmet, weather, number stations, jammers, etc. |

- Names are shortened when they collide: full → abbreviated (*Radio* = *R.*, *Voice of* = *Vo.*,
  *International* = *Int.*…) → abbreviated on two lines → initials (*RRI*). If even that does not
  fit, a dot is left on the scale.
- A red shadow with a thin line marks where the receiver is tuned.
- **Click a name** to tune that station; **click the line or a frequency** to tune there (rounded);
  **click a dot** for a menu of its stations. With CAT the radio follows.

## Station

An editable field with suggestions.

- **Automatic fill:** when the frequency changes (after about 400 ms), SWL Notes puts the station of
  the **most recent listening within ±5 kHz**, or **`UNID`** if there is none. The automatic value
  is shown in grey italics until you confirm or change it, and never replaces what you typed.
- **Drop-down:** when you enter the field (click or Tab) while it is empty or holds the automatic
  value, a list opens with:
  - **From your log** — earlier stations within ±5 kHz, with frequency and date of the last
    listening (*Radio Rebelde — 5024.8 kHz — 2026-01-28*), sorted by closeness, then date.
  - **EiBi** — a group such as *EiBi B26 · 5025 kHz · 21:41z* with the stations on the air at that
    frequency (±1 kHz) and UTC time: station, language, target area, UTC schedule and country, plus
    the days if not daily and *irregular* / *alternative* / *test* when EiBi says so. Uncertain
    ones go last, in grey. The tooltip of each line gives the full names, the transmitter site and
    the last report.
- The list stays open until you choose an option, start typing (the first letter closes it and
  replaces the automatic value), press Esc or click outside.
- Choosing a station from your log also suggests its **mode** and **language** if you have not
  touched them. Choosing an EiBi line fills the station and suggests the language (and the mode
  only when EiBi gives one). Everything stays editable.
- EiBi uses the current time in *New listening* and the listening's time in *Viewing* and
  *Editing*. Without an EiBi list (never downloaded and no network), the group simply does not
  appear.
- The ±5 kHz tolerance is set in ⚙ → General.

## Mode

An editable drop-down: **AM, FM, CW, LSB, USB**. Without CAT you choose it; the last mode used in
that band is proposed. With CAT it is read from the radio, and changing it sends it to the radio.

## Language

An editable drop-down. It starts with Spanish, English, Portuguese, French, Arabic, Chinese
(Mandarin), Russian, German, Korean and Japanese, and accepts **any text** (*Possible English*,
*Arabic dialect?*, *Esperanto*). New texts are remembered and the list is sorted by use. It may be
left empty.

## SINPO

Five boxes, 1 to 5, labelled **S I N P O**. SINPO is **optional**, but if you fill it in, S, I, N
and P are all needed.

- **O (overall) is always the lowest of S, I, N and P.** It is filled in for you, in grey, and
  cannot be edited.
- **Guide while typing:** while the cursor is in S, I, N or P, a guide under the box shows the
  name of the letter and its scale from 5 to 1 (for S, also the S-meter levels). Esc or leaving the
  box closes it; that Esc does not discard the listening.
- **ⓘ** opens the ITU-R SINPO table:

  | Value | S · Signal strength | I · Interference | N · Noise | P · Propagation disturbance | O · Overall rating |
  |---|---|---|---|---|---|
  | 5 | Excellent | Nil | Nil | Nil | Excellent |
  | 4 | Good | Slight | Slight | Slight | Good |
  | 3 | Fair | Moderate | Moderate | Moderate | Fair |
  | 2 | Poor | Severe | Severe | Severe | Poor |
  | 1 | Barely audible | Extreme | Extreme | Extreme | Unusable |

- **With an S-meter**, S is suggested in grey from the 60-second average. If you leave S empty,
  the suggestion is used when you save. I, N and P are always yours.

  | SINPO S | S-meter (60 s average) |
  |---|---|
  | 5 | S9+10 dB or more |
  | 4 | S8 … S9+9 dB |
  | 3 | S6 … S7 |
  | 2 | S4 … S5 |
  | 1 | S3 or less |

## Listened time

On the SINPO row, *Listened 03:12* counts live from the moment you tuned the frequency.

- Tuning within the station tolerance (±5 kHz) keeps counting; moving further away, starting a new
  listening (after saving) or opening one in *Viewing* restarts it.
- When you save, the time from tuning in to saving is stored with the listening. *Editing* keeps
  the stored value; *Viewing* and *Editing* show it in grey (*Listened 12 min*).
- It appears in the tree tooltip and in exports (CSV `listened_min`, ADIF `TIME_ON`/`TIME_OFF`,
  Human Text *2113z (12 min)*).

## Comments

A text editor with spell checking in **Spanish and English at once**: a word is correct if it is in
either dictionary. Mistakes are underlined in red; right-click for suggestions and
*Add "word" to dictionary*. **Enter** makes a new line; **Ctrl+Enter** saves. Pasting or dropping
an image here attaches it instead of inserting it as text.

## 🔎 Search for it

The **🔎 Search for it** button, next to 🎙 Record, opens a Google search in your browser (through
`xdg-open` if available, otherwise the system browser) for what is on the frequency. The query is
in English and is built from:

- the frequency in kHz;
- the language, if set (without `?`);
- the band (amateur bands with *ham*);
- the mode, except AM;
- whether it is day or night at your location;
- the location's city and country.

For example: *radio station on 820 khz in English MW heard at night from Camagüey, Cuba*.

Day or night is approximate: 06:00 to 18:00 in the solar time of your location's grid locator or,
without one, in the computer's local time.

## Saving and discarding

- **Save (Ctrl+Enter)** acts according to the mode (see above). The status bar confirms without a
  dialog: *Saved · 5024.8 kHz · 49m*.
- **Discard (Esc)** cancels editing or clears the new listening. If it has unsaved attachments,
  you are asked first; they go to the system trash.
