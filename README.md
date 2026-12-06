# Callbooker – contest callbook for HF and VHF

> **Version:** 1.29 · Made by **S55OO** with AI assistance.
> · **Public domain** – see [LICENSE](LICENSE).

A compact always-on-top window that listens to your logger's UDP broadcast
and looks up the callsign you are working. **Every source is queried in
parallel** and **all** of its values are shown side by side, so when the
sources disagree the wrong one stands out and you pick the right value for
the exchange. When they all agree the row collapses to a single value in a
larger font, coloured by how many sources match: **green** when three agree
(QRZ included) – a quick "you can trust this" – **yellow** when two agree and
one differs, white when they all differ.

It listens on **two feeds at once** and picks the right view per callsign:

- a callsign from **VHFCtest4WIN** (its sharing broadcast, UDP **6767**,
  sent as you type) → the **VHF** view: first name + each source's
  **QRA/maidenhead locator** (`Hans - JN76HD`);
- a callsign from **N1MM Logger+** or **DXLog.net** (UDP **12060**) → the
  **operating frequency** decides: **≥ 30 MHz → VHF**, **< 30 MHz → HF** (first name +
  **CQ zone**, plus the **US state** for North-American calls –
  `Fred - MA/5`).

So one window covers an HF station, a VHF station, and VHFCtest4WIN's
pre-log check – no switching apps or modes.

| HF view (first name + CQ zone) | VHF view (first name + locator) |
|---|---|
| ![Callbooker, HF view](docs/callbooker-hf.png) | ![Callbooker, VHF view](docs/callbooker-vhf.png) |

Both shots show the collapsed all-agree state – every source returned the
same value, so the row is a single larger green token. (Two matching sources
out of three would show in yellow, with every slot visible.)

### Sources

| Source | Free? | What it gives |
|---|---|---|
| **QRZ.com** | login optional | the paid [XML API](https://www.qrz.com/page/xml_data.html) (full record incl. grid, state, CQ zone) when a QRZ login is configured and the subscription is live; otherwise the public `/db/` page for the **locator only**. **One column either way** – qrz.com is never queried twice. |
| **[QRZCQ.com](https://www.qrzcq.com)** | yes, no account | name, locator, US state, CQ zone from `qrzcq.com/call/<CALL>` |
| **[HamQTH.com](https://www.hamqth.com)** | yes, no account | name, locator, country from `hamqth.com/<CALL>` |

The QRZ column is always shown in the VHF view (the public page still
yields the locator with no login); in the HF view it appears only when
QRZ credentials are configured.

The UI follows the same design language as the **PingPong** lamp: a small
topmost Tkinter window with a colored canvas and a help icon.

---

## 1. Logger setup

### N1MM Logger+

1. **File → Settings → Configurer → Broadcast Data** (a.k.a. External
   Broadcast), enable:
   - **External Callsign Lookup** – sends a `LookupInfo` packet after you
     type a callsign and press **Space** (moving to the exchange field).
     This is the primary trigger.
   - **Contacts** – sends a `ContactInfo` packet when a QSO is logged.
2. Set the **IP:Port** and port **12060**. Use **`127.0.0.1:12060`** when
   Callbooker runs on the same PC – it keeps working whatever network you
   are on. To reach Callbooker on *other* PCs as well, give a
   **comma-separated list, no spaces**, of each network's subnet-broadcast
   address, e.g.
   `127.0.0.1:12060,192.168.1.255:12060,10.147.17.255:12060` (wired LAN
   plus a ZeroTier/VPN range); N1MM sends to every address in the list.
3. Make sure **Broadcast Data is enabled** on the transmitting computer.

**Callsign never reaches Callbooker after moving the PC to another
network?** The broadcast address in step 2 is almost always still pointing
at the old subnet – a subnet-broadcast like `192.168.178.255` is silently
dropped once that subnet is gone. Keep `127.0.0.1:12060` in the list and a
same-PC setup survives every network change.

Callbooker listens on all interfaces and picks the worked callsign out of
the `LookupInfo` / `ContactInfo` packet. It ignores the local operator's
own call in `RadioInfo`, but **does** read the **frequency** from it as a
fallback for the HF/VHF decision.

### DXLog.net

DXLog.net can send the same `LookupInfo` / `ContactInfo` XML on 12060, so
Callbooker needs no extra setup once it is switched on. Under
**Options → Broadcast** tick:

- **Use N1MM QSO format** – the packet layout Callbooker parses.
- **Callsign on space or tab** – sends a `LookupInfo` packet when you
  press Space/Tab off the callsign field, *before* the QSO is logged.
  This is the pre-log trigger, same role as N1MM's *External Callsign
  Lookup*.
- **QSOs** – optional; adds a `ContactInfo` packet when a QSO is logged.

![DXLog.net – Options → Broadcast](docs/dxlog-broadcast-setup.png)

The broadcast target defaults to `127.0.0.1:12060`
(`Network_QSOsBroadcastPort` in DXLog's config) – leave it as is when
Callbooker runs on the same PC. Verified against DXLog.net v2.6.34.

### Which view — HF or VHF?

- A callsign from **VHFCtest4WIN** (6767) → **VHF** always.
- A callsign from **N1MM / DXLog.net** → by the **frequency**: it is in the
  `LookupInfo` / `ContactInfo` packet (`rxfreq` / `txfreq`), and Callbooker also
  tracks the last `RadioInfo` frequency as a fallback. **≥ 30 MHz → VHF**
  (locators), **< 30 MHz → HF** (name / zone / state).
- With **no frequency** seen yet, Callbooker opens in the **view it was
  last using** (remembered between runs; HF on a first run).

The country is never appended after the name in either view – the CQ zone
is the multiplier that matters and the name stays short.

### The VHFCtest4WIN feed (6767)

**VHFCtest4WIN** (S52AA's VHF contest logger) does not send N1MM
`LookupInfo` packets. Instead it broadcasts the callsign in its entry
field on its **multi-op sharing broadcast** (UDP **6767**) **as it is
typed**. Callbooker listens on 6767 **in addition to** the N1MM port, so
with VHFCtest4WIN the lookup runs *before* the QSO is logged and a wrong
QRA locator can be caught while it is still editable. The feed is **on by
default**; set `vhfctest_share=no` in `Callbooker.cfg` to turn it (and the
UAC prompt below) off.

- **Enable the broadcast in VHFCtest4WIN.** It only sends the entry field
  on 6767 when its network sharing broadcast is switched on (the
  `[Network]` `BroadcastIP` in `VHFCtest4Win.ini`) – even on a single PC.
  With it off, nothing is sent while you type, so **Callbooker only looks
  the call up when you press Enter** (from VHFCtest4WIN's post-log packet
  on 12060) instead of ~0.3 s after you stop typing. If you see lookups
  only on Enter, turn the broadcast on.
- **Port 6767 / UAC.** VHFCtest4WIN keeps 6767 open with an exclusive
  lock, so the only way to read the broadcast while it runs is a raw
  capture socket, which needs elevation. When VHFCtest4WIN is already up,
  Callbooker **relaunches itself elevated** – one **UAC prompt, click
  Yes**. Decline it and the window still opens (N1MM feed only) and tells
  you what to do. No prompt when VHFCtest4WIN is not running yet, or when
  the 6767 feed is disabled.
- Start VHFCtest4WIN **first**, then Callbooker – the other way round on
  the same PC would take 6767 and break VHFCtest4WIN's own network
  sharing.
- **Multi-op:** VHFCtest4WIN broadcasts to the whole network, so every PC
  sees every operator's typing. Callbooker ignores everything except
  **its own PC's** VHFCtest4WIN, so each position's window follows only
  that operator (same local-computer-only rule as the N1MM feed).
- On another PC on the multi-op network, an ordinary listener works with
  no prompt.

### LAN cache sharing (6768)

In a multi-op or multi-PC setup, every Callbooker on the LAN **shares the
callsigns it looks up** on a dedicated broadcast port (**UDP 6768**), so
each call is fetched from QRZ / QRZCQ / HamQTH **once for the whole
network** and every other position gets it instantly.

- **On by default.** `lan_share=no` in `Callbooker.cfg` turns it off;
  `lan_share_port=` moves it.
- On a local cache miss Callbooker asks the LAN first and only queries the
  callbook sites if no peer answers within ~50 ms — imperceptible, and a
  LAN hit is as fast as its own cache.
- On start-up it asks every peer to replay their cache, so a PC that joins
  mid-contest catches up in a few seconds.
- Only the **displayed fields** go on the wire — the same data already in
  `Callbooker_cache.json`. **No QRZ login or session key is ever
  broadcast.**
- **First run may show a Windows Firewall prompt for port 6768 — allow it
  for Private networks** (same as the 6767 / 12060 listeners). On a
  *Public* network profile inbound is blocked by default and peers' data
  silently won't arrive.
- It is isolated from the loggers' own 12060 network — see
  `dev/lan-cache-sharing.md` for why a dedicated port.

**Not sharing between PCs?** It is almost always the receiving PC's
firewall or network profile:

1. **Windows Firewall** is blocking inbound UDP 6768. Allow **Callbooker**
   for the **Private** network, or in an elevated prompt:
   `netsh advfirewall firewall add rule name="Callbooker 6768" dir=in action=allow protocol=UDP localport=6768`
2. That PC's network is a **Public** profile — change it to **Private**.
3. Multi-homed PC (VirtualBox / Hyper-V / VPN adapters): Callbooker aims
   the broadcast at `255.255.255.255` **and** each interface's `<net>.255`.
   If your LAN is not a `/24`, set `lan_share_bcast=10.0.0.255` (comma-sep
   for several) in `Callbooker.cfg`.
4. The two PCs are on **different subnets / VLANs**, or one is on guest
   Wi-Fi with client isolation — broadcast does not cross those.

To prove whether the datagrams cross the network at all (independent of
Callbooker), run `python dev/lan_probe.py listen` on one PC and
`python dev/lan_probe.py send` on the other.

---

## 2. Running

```
        double-click:  Callbooker.exe      (standalone, no Python needed)
   or:  run:  pythonw Callbooker.py        (from source, no console window)
```

`Callbooker.exe` prompts for **UAC** once when VHFCtest4WIN is already
running (see section 1).

**Windows Defender / antivirus flags the exe?** Unsigned PyInstaller
executables are sometimes reported as `Trojan:Win32/Wacatac.B!ml` – a
machine-learning **false positive**, not a signature match. The released
`Callbooker.exe` is built in public by GitHub Actions
([workflow](.github/workflows/build-exe.yml)) with the PyInstaller
bootloader compiled from source, which avoids the detection; the build's
SHA-256 is in the run summary and on the release page, so you can check
your download. If your AV still complains, restore the file from Protection
history and add an exclusion, [report it as a false
positive](https://www.microsoft.com/wdsi/filesubmission), or run from
source (`pythonw Callbooker.py`) – the whole program is plain Python you can
read.

Arguments:

```
python Callbooker.py [--port 12060] [--config Callbooker.cfg]
```

- `--port` – N1MM / DXLog.net UDP port (default 12060).
- `--config` – path to the config file (defaults to `Callbooker.cfg` next
  to the exe/script).

---

## 3. Configuration

`Callbooker.cfg` next to the exe – **optional**, the app runs with
defaults when it is absent. Copy `Callbooker.cfg.template` and edit:

```
[settings]
udp_port=12060
cache_days=3                      # freshness window; default and max 3
cache_file=Callbooker_cache.json
cache_persist=yes                 # no = in-memory only, never writes to disk

# Start-up self-test (query every source once on launch, show OK / time):
# selftest=yes
selftest_call=S53ZO               # call to probe (pick one on all three sites); blank / selftest=no disables

# Update check (GitHub, every 6 hours, title-bar / footer nudge). On by
# default; set to no to disable:
update_check=yes
# Download a found update by itself (the next launch installs it, the old
# exe stays as Callbooker_<old version>.exe). no = only when you click ?:
update_auto=yes

# Contest start countdown on the big display before this local date + time:
# the seconds from 60 down to 4 (yellow for the last 10), then READY /
# STEADY / GO (right-click menu does the same and wins over this line;
# empty = off):
# contest_start=2026-11-14 17:30

# Error log: unexpected errors go to Callbooker.log next to this file
# (only created when something goes wrong). no = off:
# log=yes

# HamQTH login (free account) - HamQTH column via its XML API:
# hamqth_username=S55OO
# hamqth_password=...

# QRZ.com login - the QRZ column uses the paid XML API when this is set
# and the subscription is live, otherwise the public page (locator only):
# qrz_username=S55OO
# qrz_password=YOUR_QRZ_PASSWORD

# VHFCtest4WIN pre-log feed, UDP 6767 (see section 1). On by default;
# set no to turn it - and the UAC prompt - off:
# vhfctest_share=no
# vhfctest_port=6767

# LAN cache sharing, UDP 6768 (see section 1). On by default; every
# Callbooker on the LAN shares resolved callsigns so each is fetched
# from the callbook sites only once for the whole network:
# lan_share=no
# lan_share_port=6768
```

There is **no HF/VHF-mode key** – Callbooker picks the view from the
frequency and remembers the last one between runs.

- `Callbooker.cfg` and its `cache_file` are read/written from the folder
  the exe/script lives in. Callbooker also writes `Callbooker_window.json`
  (last window position **and** last view) and `qrz_session.json` (the
  QRZ XML session key, so a restart skips the ~0.6 s re-login) – both are
  safe to delete and are gitignored.
- **`Callbooker.cfg` is gitignored** – it holds your QRZ login in plain
  text, so it is never committed. Only `Callbooker.cfg.template` (with a
  placeholder password) is in the repo.
- The `.exe` does **not** embed the `.cfg`; it reads it from disk at run
  time, so shipping the EXE never leaks your password.

### MQTT output (optional)

Callbooker can publish one JSON document after each completed lookup,
including cache hits. MQTT runs on its own network thread, reconnects in
the background, and **never blocks the lookup window** when the broker is
unavailable (results are held in a bounded offline queue). It is **off by
default**. Add this to `Callbooker.cfg` to enable it:

```ini
mqtt_enabled=yes
mqtt_server=192.168.1.10
mqtt_tls=yes
mqtt_port=8883
mqtt_topic=callbooker/results
# mqtt_qos may be 0, 1, or 2
mqtt_qos=1
mqtt_retain=no
# Blank client ID = random callbooker-XXXXXXXX each run
# mqtt_client_id=
# mqtt_username=
# mqtt_password=
# mqtt_password_env=CALLBOOKER_MQTT_PASSWORD
```

- **TLS** (`mqtt_tls=yes`) defaults to port 8883. `mqtt_ca_certs` may
  point to a custom CA file (relative paths resolve next to the config
  file); blank uses the OS CA store. `mqtt_tls_insecure=yes` disables
  certificate verification – diagnostic use only.
- Username/password **without** TLS sends credentials unencrypted, so use
  `mqtt_tls=yes` outside a trusted LAN. Prefer `mqtt_password_env` (names
  an environment variable) over a plaintext `mqtt_password`; either way it
  lives only in the gitignored local config, like the QRZ login.
- The publish topic is fixed and must not contain `+` or `#`.
- A blank/omitted `mqtt_client_id` uses a random `callbooker-XXXXXXXX`
  each launch so multiple stations don't collide; set it only if the
  broker needs a stable identity.
- Tuning (defaults): `mqtt_keepalive=60`, `mqtt_queue_max=100` (max
  1000), `mqtt_reconnect_min=1`, `mqtt_reconnect_max=30`.
- **From source**, install the dependency: `pip install -r
  requirements.txt`. The Windows `Callbooker.exe` already bundles it.
- Broker errors show in the footer beside the current callsign and clear
  on reconnect.

Each payload is **schema version 1**: `callsign`, `mode`, `feed`,
`frequency_mhz`, `cached`, a normalized `summary`, and the ordered
`sources` array (each with its source name, display value, and result
fields `name` / `grid` / `state` / `cqzone` / `country`; a failed source
has a `null` result). For N1MM the frequency is from the packet or the
last `RadioInfo`; it is `null` for VHFCtest4WIN.

```json
{
  "schema_version": 1,
  "published_at": "2026-09-02T18:30:00Z",
  "callsign": "S55OO",
  "mode": "vhf",
  "feed": "vhfctest4win",
  "frequency_mhz": null,
  "cached": false,
  "summary": {"name": "Goran", "values": ["JN76HD"], "agreement": false, "selected_value": null},
  "sources": [
    {"source": "QRZCQ", "value": "JN76HD", "result": {"name": "Goran", "grid": "JN76HD", "state": "", "cqzone": "15", "country": "Slovenia"}}
  ]
}
```

---

## 4. Behavior

- When a `LookupInfo` (call + Space) or `ContactInfo` (QSO logged) packet
  arrives, the window shows the worked callsign in the footer
  **immediately** and starts the lookup. **All sources are queried in
  parallel** and **each slot fills the moment that source answers** – `…`
  marks a slot still running. You might see `FRED - MA/5 … …` first, then
  the rest fill in.
- **The footer is an info line:** it shows the worked callsign and, once
  the lookup resolves, where the data came from – `K1KI · local` (already
  in this PC's cache), `K1KI · LAN` (a peer answered over 6768), or
  `K1KI · online` (a fresh QRZ / QRZCQ / HamQTH fetch).
- **Colours:** **green** = three sources agree, **yellow** = two agree and
  one differs (or only two sources exist and both match), **white** = all
  differ.

- **When every source that answered agrees**, the repeated token
  **collapses to one** – `FRED - MA/5 MA/5 MA/5`
  shows as **`FRED - MA/5`**. A disagreement (`FRED - MA/5 MA/4 MA/5`), or
  a source that returned only part (`MA` vs `MA/5`), keeps every slot
  visible so the odd one out is obvious.
- **The font is as large as the line allows** – measured, not guessed:
  the collapsed token, a `name - zone` DX line and a short two-source
  disagreement all get the big font; a long side-by-side row steps down
  until it fits the window.
- The **name** is the operator's **first word only** (`Goran Andric` →
  `Goran`, `ARRL HQ OPERATORS CLUB` → `ARRL`), printed once in front.
- **HF view:** `first name - state/zone` per source. A slot shows just
  the state when that source has no CQ zone, just the zone for a non-US
  station, or `·` when it returned neither.
- **VHF view:** `first name - locator` per source, separated by ` - `.
- **Local computer only:** the app only reacts to packets from *this* PC
  (identified by its local interface IPs), so only the local operator's
  callsign triggers a lookup.
- **Cache** (`Callbooker_cache.json`): a re-worked call resolves instantly
  and the servers aren't hit twice. Written **at most once a minute** (and
  once on close), stores only the displayed fields, prunes expired entries
  on load. `cache_days` is the freshness window – **default and maximum
  3** (callbook data drifts, so a stale entry is re-fetched within a few
  days); a lower `cache_days` is honoured, a higher one is clamped to 3.
  `cache_persist=no` keeps it in memory only. The cache carries a schema
  version, so after an upgrade that changes the stored shape older entries
  re-fetch automatically.
- If the lookup fails the main area shows `lookup failed`; a callsign with
  no record shows `no data`.
- **Start-up self-test.** On launch, before the first callsign, each
  source is queried once and the window lists them one per line with the
  result and round-trip time:

  ```
  QRZ·xml OK       521 ms
  QRZCQ   OK       152 ms
  HamQTH  OK       236 ms
  ```

  `OK` = answered and parsed · `no data` = reachable, no record for the
  test call · `FAIL` = network/HTTP error. The **QRZ** line shows which
  path it took – `QRZ·xml` (paid API) or `QRZ·web` (public-page
  fall-back) – and the footer summary adds the subscription expiry, e.g.
  `self-test: 3/3 sources OK · QRZ XML sub to 2027`. All-green when every
  source is `OK`. Holds a few seconds, then the window goes idle (the
  footer summary stays until the first lookup). Test callsign defaults to
  **S55OO**; set `selftest_call=` to another, or `selftest=no` to skip.
- **Fast lookups:** one kept-alive HTTPS connection per host, gzip'd
  responses – the ~90 ms TLS handshake isn't paid every QSO. Time to fill
  all slots is ~155 ms (median) in testing.
- **Right-click the window** to choose what the output shows: *Name*,
  *CQ zone*, *State*, *Locator* (tick any combination, at least one stays
  on) or *Automatic (default)* for the HF/VHF view per callsign. The
  choice is remembered in `Callbooker_window.json`.
- **Contest start countdown:** right-click → *Contest start...* (or
  `contest_start=` in the .cfg) – counts the last **60 seconds** before the
  start on the big display (60, 59 … 4; yellow for the last 10), then
  READY / STEADY / GO (local time, full date + time). Lookups show again one
  second after the start.
- **Test sources now** (right-click): checks QRZ / QRZCQ / HamQTH right
  away; see `Callbooker_sources.log` for the history.
- **Check update** (title row, also in the right-click menu) asks GitHub
  right now – see *Update check* below.
- The small **help icon** (top-right) opens the project page in your
  browser – **or drives an update** when one is available (below).

### Update check

On start-up (at most every 6 hours, and again while the window stays open) Callbooker asks GitHub whether a newer
release is out.

- **standalone exe:** the new `Callbooker.exe` is **downloaded
  automatically** next to the current one (`Callbooker.exe.new`) and
  checked against the SHA-256 GitHub publishes for it. The title bar shows
  `downloading…` then `vX.Y downloaded – restart Callbooker to install`.
  **Restart Callbooker once** and it swaps itself to the new version (a
  running `.exe` can't be overwritten, only renamed, so the swap happens on
  the next launch). **The previous version is kept** beside it as
  `Callbooker_<old version>.exe` (e.g. `Callbooker_1.13.exe`) – start that
  one to go back, delete it when you don't need it. Nothing is installed
  while you are mid-contest: the swap only happens when *you* restart.
  `update_auto=no` in `Callbooker.cfg` makes it wait for a click on the
  **? icon** instead.
- **Check update button (1.18):** the **Check update** link in the title
  row (or *Check for update now* in the right-click menu) skips the
  6-hour wait and asks GitHub immediately. If a newer exe exists it is
  downloaded (even with `update_auto=no`) and the button turns into
  **Restart to install** – one click relaunches Callbooker onto the new
  version. The footer reports the outcome: `up to date (v1.18, latest
  v1.18)`, `v1.19 found – downloading ...`, or `update check failed – no
  network?`.
- **running from source:** the title bar shows `· update vX.Y available –
  click ?`, and clicking the **? icon** opens
  [the releases page](https://github.com/s55oo/N1MM_callbook/releases/) –
  update with `git pull`.

The check is one HTTPS request to GitHub (no account; your IP is visible
to GitHub, nothing else). It never interrupts a lookup. Set
`update_check=no` in `Callbooker.cfg` to turn it off.

---

## 5. Building the standalone EXE (for PCs without Python)

**Releases** are built by the **Build Callbooker.exe** GitHub Actions
workflow (`.github/workflows/build-exe.yml`, run from the *Actions* tab):
a clean Windows runner, PyInstaller with its bootloader **compiled from
source** (this is what stops the antivirus false positive), the exe
uploaded as a run artifact with its SHA-256.

To build **locally** you need Python + PyInstaller + the runtime
dependency (`paho-mqtt`, for the optional MQTT output – bundled into the
EXE). A local build uses PyInstaller's prebuilt bootloader, which some
antivirus engines flag; to compile the bootloader yourself as well, install
a C compiler (Visual Studio Build Tools) and
`pip install --force-reinstall --no-binary pyinstaller --no-deps pyinstaller`
first.

```bat
python -m pip install -r requirements.txt pyinstaller
python -m PyInstaller --onefile --windowed --name Callbooker --manifest manifest.xml --hidden-import paho.mqtt.client Callbooker.py
copy /Y dist\Callbooker.exe Callbooker.exe
```

(or just `python -m PyInstaller Callbooker.spec` – the spec already
carries the `--manifest` and `--hidden-import`.)

`manifest.xml` makes the window use modern common controls. The result is
a single standalone EXE (no Python required) – copy it to the other
computers together with the (optional) `Callbooker.cfg`.

---

## 6. Files

```
Callbooker.py           – the app (feeds, HF/VHF view switch, UAC self-relaunch)
Callbooker.exe          – standalone executable (built, no Python needed)
Callbooker.cfg.template – config template (copy to Callbooker.cfg, drop .template)
Callbooker.cfg          – live config (gitignored; holds the QRZ login in plain text)
n1mm_callbook.py        – the engine: CallbookApp window, run(), the source functions
mqtt_client.py          – optional reconnecting MQTT publisher (paho-mqtt)
updater.py              – GitHub-release update check + self-swap (stdlib)
requirements.txt        – Python runtime dependency (paho-mqtt)
Callbooker.spec         – PyInstaller build settings (embeds version info + icon)
callbooker.ico          – application icon of the exe
docs/Callbooker_quick_reference.pdf – one-page quick reference (colours, menu, ports, cfg)
.github/workflows/build-exe.yml – release build of the exe (GitHub Actions)
manifest.xml            – PyInstaller manifest (common controls)
Callbooker_cache.json   – local lookup cache          (auto-created, gitignored)
Callbooker_sources.log  – per-source self-test results and lookup tallies (gitignored)
Callbooker.log          – error log, only created when something goes wrong (gitignored)
Callbooker_window.json  – last window position, view, output-field choice and
                          menu-set contest start (auto-created, gitignored)
qrz_session.json        – cached QRZ XML session key   (auto-created, gitignored)
update_check.json       – last update-check result     (auto-created, gitignored)
LICENSE                 – The Unlicense (public domain)
CLAUDE.md               – developer notes (architecture, gotchas, release steps)
docs/*.png              – screenshots used in this README
dev/test_render.py      – headless display-logic tests (no network)
dev/test_lan_share.py   – headless LAN cache-sharing tests (no sockets)
dev/test_mqtt.py        – MQTT config/payload tests (no broker required)
dev/test_updater.py     – update-check / download / swap tests (no network)
dev/bench_latency.py    – lookup-latency benchmark
dev/*.py, dev/*.md      – logger-feed / VHFCtest4WIN notes and sniff tools
```

---

## 7. Changelog

Callbooker replaces the earlier separate apps (`n1mm_callbook` for HF,
`VHFcallbook` for VHF, and before that `n1mm_VHFcallbook` /
`VHFctest4WinCallbook`). All of their features are in `Callbooker` 1.25.

- **1.29** – **contest start countdown from 60 seconds.** The big display now
  counts the last minute before the contest start – 60, 59 … 4 (white, yellow
  for the last 10 seconds) – then READY / STEADY / GO as before. Set the start
  with right-click → *Contest start...* or `contest_start=` in the .cfg.
- **1.28** – **HamQTH via its official XML service.** With a (free) HamQTH
  account in `Callbooker.cfg` (`hamqth_username=` / `hamqth_password=`) the
  HamQTH column uses HamQTH's XML API - log in once, a session for an hour,
  then one XML lookup per call - instead of reading the web page, which was
  coming back empty ("HamQTH no data"). Without a login the web page is
  still used. The self-test line shows `HamQ·xml` when the API is in use.
  Same flow as [kevinhooke/HamQTHClient](https://github.com/kevinhooke/HamQTHClient).
- **1.27** – **see which source is not answering.**
  - The start-up footer now names any source that did not pass, e.g.
    `self-test: 2/3 sources OK (HamQTH no data)`.
  - New **`Callbooker_sources.log`** next to the .cfg: every self-test
    (`self-test S55OO: QRZ·xml OK 412ms | QRZCQ OK 301ms | HamQTH no data
    220ms`) and, every 15 minutes and on close, a tally of live lookups per
    source (`HamQTH 288/300 ok, 9 no data, 3 fail`). *no data* = the site
    answered but returned an empty record; *fail* = network / HTTP error.
  - Right-click → **Test sources now** runs the self-test on demand; the
    result shows in the footer and goes to the same log.
- **1.26** – **QRZ XML lookups work again.** QRZ moved its XML service to
  `xmldata.qrz.com`; the old host only redirects (Callbooker does not follow
  redirects) and the reply uses a new XML namespace, so logins and lookups
  silently failed. Callbooker now calls the new host, accepts both namespaces
  and reads errors from `Session/Error`, so an expired session is dropped
  and re-logged-in. Fix by S53ZO ([PR #3](https://github.com/s55oo/N1MM_callbook/pull/3)).
- **1.25** – icon redrawn in the same style as S55OO's other apps: a
  thick white **Q** on the navy-to-blue rounded square, with the orange dot
  and tan radio arcs.
- **1.24** – **new icon:** a white **Q** with a green tail on a blue
  rounded square (it doubles as a magnifying glass - a lookup). Used for
  the exe and now also the window's title bar and taskbar button.
  `dev/make_icon.py` regenerates `callbooker.ico`.
- **1.23** – **fixes and an error log.**
  - *Check update* now shows its answer ("checking ...", "up to date",
    "check failed") in the footer even while a callsign is on screen; the
    call's own line comes back after a few seconds.
  - A trailing `  # comment` after a value in `Callbooker.cfg` is ignored
    (before, `cache_persist=no   # ...` was silently read as *yes*).
    Password lines are taken verbatim.
  - New **`Callbooker.log`** next to the .cfg: unexpected errors are written
    there instead of vanishing (created only when something goes wrong, the
    same error at most once a minute, passwords blanked, `log=no` to turn
    it off). Attach it when reporting a problem.
  - The release build now runs the test suite first and refuses to build if
    a test fails. Dead code and stale notes removed.
- **1.22** – hovering the `?` shows a small comment: *S55OO software*, the
  version and what a click does.
- **1.21** – **new look.** Dark, flat window with a single blue accent: a
  quiet title bar (name, *Check update*, `?`), a taller result panel with a
  thin border, a softer footer line, hover highlights on the links and a
  matching dark right-click menu. Same layout and behaviour as before - only
  colours, spacing and fonts changed (the `?` is now a text glyph instead of
  a bitmap).
- **1.20** – **contest start countdown.** Set the local start date and time
  (`contest_start=2026-11-14 17:30` in `Callbooker.cfg`, or right-click →
  *Contest start (READY/STEADY/GO)...*, which is remembered and wins over
  the .cfg; *Clear contest start* turns it off). In the last three seconds
  the big display shows **READY** (red), **STEADY** (yellow), **GO** (green)
  one second each; GO stays until a second after the start, then the normal
  view returns. A full date and time is required so it can't fire a day late.
- **1.19** – **fewer antivirus false positives, again.** The exe now has a
  proper application icon (`callbooker.ico`, like N1MMPingPong) on top of
  the version info, and *Restart to install* relaunches the same way the
  start-up update swap does (no detached process). Build and release are
  unchanged: clean GitHub runner, bootloader from source, no UPX, Defender
  scan before publishing. Still unsigned - if Defender flags it, report a
  false positive at https://www.microsoft.com/wdsi/filesubmission.
- **1.18** – **"Check update" button.** A link in the title row (and
  *Check for update now* in the right-click menu) asks GitHub immediately.
  A newer `Callbooker.exe` is downloaded (SHA-256 verified); the button then
  reads **Restart to install** - one click relaunches, swaps the new exe in
  and keeps the old one as `Callbooker_<version>.exe`. The footer says
  what it found ("up to date", "downloading ...", "check failed").
- **1.17** – **choose what the output shows.** Right-click the window
  for a menu with *Name*, *CQ zone*, *State* and *Locator* check boxes;
  the display shows exactly the ticked fields (at least one stays on) and
  repaints the current call at once. *Automatic (default)* returns to the
  HF / VHF view per callsign. The choice is remembered in
  `Callbooker_window.json`.
- **1.16** – **fewer antivirus false positives.** `Callbooker.exe` now
  carries proper Windows version information (company, product, description,
  version) – an unsigned exe without it looks suspicious to Defender's
  machine-learning heuristics (`Trojan:Win32/Wacatac.B!ml`) – and the build
  refreshes Defender's signatures before scanning. No functional change.
- **1.15** – **see the version and update status.** The version now comes
  right after the name in the title bar (`Callbooker v1.15 - UDP 12060 ...`)
  so a narrow window never cuts it off, and the idle footer shows
  `v1.15 · up to date (latest v1.15, checked 13:52)` (or `update check
  failed` / `update check off`). The update check now runs every 6 hours
  (was daily) and again while the window stays open, so a new release is
  noticed during a long session.
- **1.14** – **automatic update.** A newer release is now downloaded in
  the background (SHA-256 verified); the next time you start Callbooker it
  swaps it in and **keeps the old exe as `Callbooker_<old version>.exe`**
  so you can go back. `update_auto=no` restores click-the-`?` behaviour.

- **1.13** – **works with N1MM set to `127.0.0.1:12060`.** The logger-feed
  listener now binds loopback as well as the wildcard address (so
  127.0.0.1 traffic is received even when another program shares the port
  or the wildcard bind fails), and shows a footer hint
  (`Cannot listen on UDP 12060 ...`) instead of silently staying empty when
  the port cannot be bound at all.

- **1.12** – **agreement colours.** The result text is now **green** when
  three sources return the same value (QRZ agrees too), **yellow** when two
  match and one differs (or only two sources exist and both match), and white
  when they all differ. Every source slot is still shown unless all agree.

- **1.11** – **antivirus false positive fixed + reliable self-update.** The
  release `Callbooker.exe` is now built by GitHub Actions with the
  PyInstaller bootloader compiled from source, which stops Windows Defender
  reporting it as `Trojan:Win32/Wacatac.B!ml` (a false positive on the
  prebuilt bootloader). Also fixes the updater's relaunch: after swapping in
  a downloaded update the new instance sometimes died silently (it inherited
  PyInstaller's temp folder from the exiting one) – it now starts cleanly
  every time. No behaviour change otherwise.
- **1.10** – the update state (available / downloading / downloaded –
  restart) now also shows in the footer while the window is idle, not
  only in the title bar.
- **1.9** – **update check.** On start-up (once a day) Callbooker checks
  GitHub for a newer release and shows a `· update vX.Y – click ?` nudge
  in the title bar. Clicking the **?** icon downloads the new
  `Callbooker.exe` next to the current one; the next launch swaps it in.
  From source it opens the releases page instead. `update_check=no` to
  disable.
- **1.8** – the local cache freshness window is now **3 days by default
  and capped at 3** (`cache_days` can shorten it but not extend it).
  Callbook data drifts, so an entry re-fetches within a few days;
  existing caches drop their older entries on the next launch.
- **1.7** – the footer is now a permanent **info line**: the worked
  callsign plus where its data came from once the lookup resolves –
  `· local` (this PC's cache), `· LAN` (a peer over 6768), or `· online`
  (a fresh fetch). (The 1.4/1.5 version of this was temporary; it's back
  for good, cleaned up.)
- **1.6** – removed the temporary LAN-sharing diagnostics from 1.4/1.5
  (the footer source tag and the `(N peers)` title). **Kept:** the
  multi-homed broadcast fix – the 6768 broadcast targets each interface's
  `<net>.255` as well as `255.255.255.255`, with a `lan_share_bcast=`
  override – and `dev/lan_probe.py`, the standalone two-PC "does 6768
  cross the network" test.
- **1.3** – optional **MQTT output**: one schema-versioned JSON document
  published after every completed lookup (cache hits included), with
  configurable broker, topic, QoS, retain, authentication, TLS, reconnect
  timing and a bounded offline queue. It runs on its own network thread
  and never blocks the lookup window; broker errors show in the footer.
  Off by default (`mqtt_enabled=yes` to turn on). `paho-mqtt` is bundled
  into `Callbooker.exe`; from source, `pip install -r requirements.txt`.
  Contributed by S53ZO.
- **1.2** – **LAN cache sharing** (UDP 6768, on by default). Every
  Callbooker on the LAN shares the callsigns it resolves, so in a
  multi-op each call is fetched from QRZ / QRZCQ / HamQTH **once for the
  whole network**. On a local cache miss Callbooker asks the LAN first
  and only queries the websites if no peer answers within ~50 ms; on
  start-up it pulls every peer's cache. Only the displayed fields go on
  the wire — never a QRZ login. Dedicated port, isolated from the
  loggers' own 12060 network (`dev/lan-cache-sharing.md`). Also documents
  DXLog.net (works on 12060 with no code change) and adds a dev note on
  adding further loggers.
- **1.1** – single-app release. One window, two feeds (N1MM 12060 +
  VHFCtest4WIN 6767), HF/VHF view chosen per callsign from the operating
  frequency (`rxfreq` in the packet, or the last `RadioInfo`), remembered
  between runs. QRZ is one column (paid XML API when the login/subscription
  works, else the public page for the locator – never queried twice), and
  the self-test shows which path it took. Agreed values collapse to one
  larger green token; the result line is drawn at the biggest font that
  fits. Names are trimmed to the first word; no country after the name.
  Public domain.

---

## 8. License

Released into the **public domain** under [The Unlicense](LICENSE) – do
whatever you want with it, no attribution required.

The standalone EXE bundles the Python runtime and Tcl/Tk, which keep their
own permissive licenses (PSF and BSD-style); PyInstaller's bootloader
carries an explicit exception that allows shipping the frozen app under
any license.
