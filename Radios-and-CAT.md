# Radios and CAT

CAT (*Computer Aided Transceiver*) lets SWL Notes read the radio's frequency, mode and signal level,
and tune the radio from the app. It is **optional**: SWL Notes works just as well with a portable
radio without any control. Without CAT you set the frequency and mode yourself and the S-meter is
greyed out.

> **Receive only.** SWL Notes never sends PTT or any other transmit command to a radio.

## Adding a radio

Radios are set in **⚙ Settings → Radios** (or in the first-run wizard). Each radio has a name and
the box **This radio supports CAT control (hamlib)**. With the box ticked, choose one of three
connections under **CAT connection**:

| Connection | What SWL Notes does | What you set |
|---|---|---|
| **Launch rigctld (managed by SWL Notes)** — the default | Starts its own `rigctld` on a free local port when the radio is selected, stops it when you change radio or quit, and restarts it if it dies (the CAT indicator shows it) | Hamlib model (searchable: type *FT-991*, *IC-7300*…), serial port, baud, format (bits, parity, stop), handshake and, for Icom, the CI-V address. *(default)* means the value hamlib uses for that model |
| **Connect to an existing rigctld (client mode)** | Connects as a client to a `rigctld` that is already running; never starts or stops it. Use it for a radio on another computer, or shared with WSJT-X or fldigi | Host : port (default `127.0.0.1:4532`) |
| **GQRX remote control (SDR receiver)** | Connects to GQRX's remote control. GQRX is not hamlib, so SWL Notes speaks its protocol directly | Host : port (default `127.0.0.1:7356`) and **S9 is … dBFS** (default −73) |

Detected serial ports are listed with stable names first (such as `/dev/serial/by-id/…`). On
**Windows** they are COM ports (`COM3`, `COM4`, `COM10`…): the list shows the ports present when the
dialog opens, so plug the radio in first. If your radio's port is missing, install its USB driver
(for example Silicon Labs CP210x) and check *Device Manager → Ports (COM & LPT)*. You can also type
the port name.

### GQRX

1. In GQRX, turn on **Tools → Remote control**.
2. In SWL Notes, choose **GQRX remote control (SDR receiver)** and check the host and port.
3. Calibrate the S-meter: GQRX reports the signal level in dBFS, which depends on the SDR's gain.
   *S9 is … dBFS* sets which level the S-meter shows as S9. **Test connection** shows the current
   dBFS to help you set it.

You can also record only GQRX's audio — see [[Recordings and Attachments]].

## Test connection

**Test connection** reads frequency, mode and level, measures the radio's real response time and
suggests a polling interval, for example:

*✓ 11930 kHz · AM · S9+10dB — average response 4 ms → suggested polling 250 ms*

Click **Apply** to use the suggested polling interval.

While the ⚙ Settings dialog is open, CAT is released (so that *Test connection* can use the serial
port); it reconnects with the new settings when you close the dialog.

## Timing (Advanced)

Each radio has an **Advanced — CAT timing** section:

| Setting | Default | Notes |
|---|---|---|
| Frequency polling | 250 ms | Frequency and mode. Slow radios (old, 4800 bps): 500–1000 ms |
| S level polling | 250 ms | 0 = off (or if the radio does not report a level) |
| Send delay (debounce) | 150 ms | Wait after the last turn of the wheel before sending, so the radio is not flooded |
| Timeout · Retries | 1000 ms · 2 | hamlib `timeout` / `retry`. With an existing rigctld, the timeout is the network timeout |
| Byte delay · after command | 0 ms · 0 ms | hamlib `write_delay` / `post_write_delay` |

Options that only make sense when SWL Notes launches `rigctld` are greyed out for an existing
`rigctld`.

## How CAT behaves in the main window

- CAT uses the **radio selected in the equipment row**.
- Frequency and mode are polled; the S level feeds the S-meter if the radio reports it.
- Changes made on the display are sent to the radio after the send delay; the mode is sent when
  you choose it.
- Opening a listening from the tree tunes the radio to it. In *Editing* the listening is decoupled
  from the radio (see [[Logging]]).
- The **● CAT** indicator: green = connected, amber = connecting, red = error (click to retry now),
  grey = the radio has no CAT. If the connection drops, SWL Notes retries by itself.

### Modes

hamlib modes are grouped like this:

| hamlib | SWL Notes |
|---|---|
| `AM`, `AMS`, `SAM` | AM |
| `FM`, `FMN`, `WFM`, `WFM_ST`, `WFM_ST_OIRT` | FM |
| `CW`, `CWR`, `CWU`, `CWL` | CW |
| `LSB`, `PKTLSB` | LSB |
| `USB`, `PKTUSB` | USB |
| others (`RTTY`, `DSB`…) | the hamlib name as is |

### S level

hamlib's `STRENGTH` is read in dB relative to S9 (6 dB per S unit). For GQRX, the dBFS value is
converted with the radio's *S9 is … dBFS* calibration.

## Diagnostic tools

From a source checkout you can probe a radio outside the app:

```
PYTHONPATH=src python3 -m swl_notes.tools.cat_probe --port 4532          # existing rigctld
PYTHONPATH=src python3 -m swl_notes.tools.cat_probe --model 1035 --serial /dev/ttyUSB0 --baud 38400   # FT-991A (Windows: --serial COM3)
```
