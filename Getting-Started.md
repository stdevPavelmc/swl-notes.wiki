# Getting started

## First run

The first time you open SWL Notes, a short wizard, **Welcome to SWL Notes**, gets it ready. Every
field is optional and the wizard does not come back.

1. **About you** — first name, last name and callsign. They appear in exports and reports.
2. **Where you listen from** — a *listening profile*: a name (for example *Home — Havana*),
   country, province or state, city and an optional Maidenhead grid locator (`AA00` or `AA00aa`).
   You can add more profiles later in ⚙ Settings.
3. **Your radio** — its name and, if it has CAT control, how to connect to it, with a
   **Test connection** button. See [[Radios and CAT]].

Click **Start logging** to finish. Everything can be changed later in [[Settings]].

## The main window

| Area | What is there |
|---|---|
| **Toolbar** | ⚙ Settings · ＋ New session (forces a new session) · ⇪ Export… · 📖 Station Book · ⓘ About |
| **Left panel** | Search box (station or kHz) and the sessions tree — see [[Sessions and Tree]] |
| **Mode strip** | The current mode of the right panel (*NEW LISTENING*, *VIEWING* or *EDITING*), the active session and the time since the last listening; ✎ Edit button |
| **Equipment row** | Drop-downs for Location, Radio, Antenna and Audio rec (recording input), and the ● CAT indicator |
| **Band dial** | A classic dial of the current band with the stations you can hear — see [[Logging]] |
| **Frequency display** | Green LED digits with a needle S-meter on the left and the band and mode on the right; next to it the Record and Play buttons |
| **Listening data** | Station; mode, language, SINPO with ⓘ, 🎙 Record, 🔎 Search for it and the listened time; Comments |
| **Attachments** | Cards for recordings, images and files; on the right 📷 Image, the email buttons and the share buttons |
| **Actions** | Discard · **Save (Ctrl+Enter)** |
| **Status bar** | The latest message, the CAT state and a UTC clock |

The equipment row: a change in Location, Radio, Antenna or Audio rec applies to the **next**
listenings and is remembered, also after a restart. Listenings already saved keep their values.

The ● CAT indicator is green when connected, amber while connecting, red on error (click it to
retry now) and grey when the radio has no CAT.

The window size, the splitter and the state of the tree are remembered between uses.

## Log your first listening

The right panel always starts in **New listening** mode (green strip).

1. **Tune.** With CAT, the frequency and mode follow the radio. Without CAT, set the frequency on
   the LED display: click the upper half of a digit to add one and the lower half to subtract one,
   use the mouse wheel, or just type the frequency in kHz and press Enter.
2. **Station.** After a moment, SWL Notes fills in the most recent station you logged within
   ±5 kHz, in grey italics, or `UNID` if there is none. Click the field to see earlier stations and
   the EiBi stations on the air now, or type your own identification.
3. **Mode and language.** Choose AM, FM, CW, LSB or USB (with CAT it is read from the radio), and
   the language you hear. Any text is allowed, such as *Possible English*.
4. **SINPO** (optional). Type S, I, N and P (1–5); O is filled in for you.
5. **Comments.** Free text, with spell checking in Spanish and English. Enter makes a new line.
6. **Attachments** (optional). Press 🎙 Record (Ctrl+R) to record the audio, 📷 Image (Ctrl+I) to
   add a picture, or paste a screenshot with Ctrl+V.
7. **Save** with **Ctrl+Enter** (or the Save button). The status bar confirms, for example
   *Saved · 5024.8 kHz · 49m*.

After saving, the panel stays in *New listening* with the same frequency and mode, ready for the
next one.

See [[Logging]] for every field in detail.

## Sessions

You never create sessions by hand. Listenings with no pause longer than **30 minutes** between them
form one session, which can cover several bands. When you save and there is no active session, a
new one starts and the status bar says so (*Saved · 5024.8 kHz · 49m · New Session d1, 23:40z*). ＋ New session (Ctrl+N)
starts one on purpose, for example when you change location.

See [[Sessions and Tree]].

## Nothing is lost

If there are unsaved changes and you open another listening or close the app, SWL Notes asks
**Save / Discard / Cancel**. A "●" in the mode strip shows pending changes.
