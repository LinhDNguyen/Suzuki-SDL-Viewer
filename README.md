# Suzuki-SDL-Viewer

**SDLView** is a lightweight, portable Windows tool that reads live data and fault codes from older Suzuki engine ECUs over the **SDL** (Serial Data Line) diagnostic protocol, using a cheap FTDI-based KKL USB cable.

It is built for and tested on a **1997 Suzuki Swift 1.0 (G10A, TBI, automatic) with SDL ECU ID `1453`**.

The app reads the ECU ID when it connects and picks the matching profile:

| ECU ID | Car | Status |
|---|---|---|
| `1453` | Swift 1.0 G10A | verified on the car |
| `1202` | Vitara / Sidekick / Tracker 1.6 16V | main readings checked on a Vitara JLX G16B 16V (ECU `33920-71EG0`). Fault codes and the idle command are **not yet tested** |
| other | – | shown with the `1453` formulas, so values may be wrong; use the Raw tab. The idle command is disabled |


## Features

| | |
|---|---|
| **Dashboard** | Engine speed, target idle, coolant and intake air temperature, MAP and barometric pressure, throttle, ISC position, injector pulse, ignition advance, battery voltage, closed-throttle switch, radiator fan, O2 sensor (amber = rich, blue = lean), short- and long-term fuel trim, A/T throttle level, and an **RPM glitch** counter (spikes in the engine speed signal, amber at 3 or more per minute; a wrong distributor rotor caused this on the test car). Values whose formula is not yet confirmed are marked ⚠ |
| **Graph** | Four stacked live line charts. Each channel shows any converted value (including the unfiltered engine speed) or any raw address `0x00`–`0x2F`. Time window 10 s – 5 min, auto scale, pause |
| **Fault codes** | Current and stored codes with descriptions |
| **Raw** | All addresses of the profile (48 for `1453`, 30 for `1202`) as decimal, hex and bits; changes are highlighted |
| **Logging** | CSV with every raw byte plus the converted values |
| **Idle command** | Temporarily sets the ECU's target idle speed (600–1600 rpm). It is restored automatically on disconnect, on closing, above 2500 rpm, or when the engine stalls. Unconfirmed restores are retried and reported |

## Hardware

- **Cable:** "VAG KKL 409.1" USB cable with a genuine **FTDI FT232R** chip (needed for the non-standard 7812 baud).
- **Connector:** on this car the SDL line is on **pin 9** of the 16-pin diagnostic connector, while the KKL cable reads its K-line on **pin 7**. Bridge pin 9 to pin 7 (for example with an OBD2 breakout box).

### Replies stop when the engine starts

A KKL cable pulls the data line up to its supply voltage (pin 16), while SDL is a 5 V signal. On the Vitara (`1202`) this worked with the engine off, but once the alternator raised the voltage the replies became garbled and then stopped. Powering the cable from a separate 12 V battery pack fixed it:

- Disconnect the cable's pin 16 from the car and connect it to the battery pack's **+**. Never connect the pack to the car's own 12 V.
- Connect the pack's **−** to the cable ground, and keep that ground connected to the car.

An interface with a 5 V data line avoids the problem altogether.

## Usage

1. Download `SDLView.exe` from the [Releases](../../releases) page (no installation needed).
2. Plug in the cable and switch the ignition on. Close any other program that uses the cable.
3. Start `SDLView.exe`.
4. Click **Connect**.

## Protocol summary (SDL, ECU 1453)

**Serial:** 7812 baud, 8N1. Some ECUs use 15625 baud; the app tries both. The cable is half-duplex, so every transmitted byte is echoed back before the ECU replies.

**Frame:** `[header] [length] [data …] [checksum]`, with `length = 3 + len(data)` and `checksum = (-sum(header … data)) & 0xFF`. The reply uses the same header.

| Header | Request data | Reply data | Use |
|---|---|---|---|
| `0x10` | – | 2 bytes | ECU ID (`14 53` → `1453`) |
| `0x13` | list of addresses (max 37) | 1 byte per address | Read live data (`0x00`–`0x2F` respond) |
| `0x15` | 8 bytes | – (ack `15 03 E8`) | Actuator. Idle target: `C0 <rpm/7.84375> 00 00 00 00 00 00`. Restore: eight `00` bytes |

| Address | Value | Formula | Status |
|---|---|---|---|
| `0x00` / `0x01` | Current fault bits | see fault table | confirmed |
| `0x02` / `0x03` | Stored fault bits | same layout as `0x00` / `0x01` | confirmed |
| `0x04` / `0x05` | Engine speed | `((hi & 0x3F)·256 + lo) · 0.195`; skip samples with `hi & 0xC0` set | confirmed |
| `0x06` | Target idle | `x · 7.84375` rpm | confirmed |
| `0x07` | Vehicle speed | `x` km/h | |
| `0x08` / `0x09` | Coolant / intake air temp | `x · 0.625 − 40` °C | confirmed |
| `0x0A` / `0x0B` | Throttle angle / voltage | raw / `x · 5/256` V | confirmed |
| `0x0C` | O2 sensor (bank 1) | `x · 5/256` V; switches ~0.1–0.9 V at ~1 Hz when warm and in closed loop | confirmed |
| `0x0D` / `0x0E` | Injector pulse | `(hi·256 + lo) · 0.002` ms; about 1 in 4 samples reads `0`, so use the maximum over ~1 s | confirmed |
| `0x0F` | Ignition advance | `x · 0.35 − 11.7` ° BTDC | confirmed |
| `0x10` / `0x11` | MAP / barometric | `x · 6.4844 − 193.33` mbar | confirmed |
| `0x12` | ISC position: actual throttle opening within the ISC actuator range | `x/255 · 100` %; follows the TPS, so it is a measured position, not a command | confirmed |
| `0x13` | Short-term fuel trim | `(x − 128)/128 · 100` %; rises when the O2 sensor reads lean, falls when it reads rich | address confirmed, scale unconfirmed |
| `0x14` | Long-term fuel trim | `(x − 128)/128 · 100` %; stayed at `128` in every capture so far | unconfirmed |
| `0x15` | Fuel trim (total?) | raw, 128 = neutral; follows `0x13` (equal in about half of the samples) | unconfirmed |
| `0x16` | Battery | `x · 20/256` V | confirmed |
| `0x18` | Status | bit 4 = closed-throttle switch | confirmed |
| `0x19` | Radiator fan | `128` = on; stayed `0` up to 84 °C coolant (fan switches on at 97.5 °C) | |
| `0x23` | Throttle opening level sent to the A/T | `0`–`7`; `0` at closed throttle, rises with throttle opening (`0`–`6` seen) | |

### ECU 1202 (Vitara / Sidekick / Tracker 1.6 16V)

The readings marked "checked" gave correct values on a Vitara JLX G16B 16V. The frame format is the same as above.

| Address | Value | Formula | Status |
|---|---|---|---|
| `0x00` / `0x01` | Current fault bits | see fault table | |
| `0x02` / `0x03` | Stored fault bits | same layout | |
| `0x04` / `0x05` | Engine speed | `(hi·256 + lo) · 0.9766` rpm | checked |
| `0x06` | Target idle | `x · 7.84375` rpm | checked |
| `0x07` | Vehicle speed | `x · 1.17` km/h | |
| `0x08` | Coolant temp | `x · 0.9375 − 75` °C | checked |
| `0x09` | EGR temperature (some markets) | `x · 0.95` °C | constant `235` on the test car, probably not fitted |
| `0x0A` / `0x0B` | Throttle opening / voltage | `x · 0.49` % / `x · 0.02` V | checked |
| `0x0C` | O2 sensor | `x / 205` V | checked |
| `0x0D` | Ignition advance | `60.7 − x · 0.352` ° BTDC | checked |
| `0x0E` / `0x0F` | Injector pulse | `(hi·256 + lo) · 0.004` ms | checked |
| `0x10` / `0x11` | Airflow (MAF; there is no MAP sensor) | `(hi·256 + lo) · 0.0101` g/s | checked |
| `0x12` | IAC flow | `x` l/min | checked |
| `0x13` | IAC adjust monitor (only valid in IAC calibration mode) | not shown | |
| `0x14` / `0x15` / `0x16` | Fuel trim short / long / total | `(x − 128)/128 · 100` % (scale unconfirmed) | |
| `0x17` | Battery | `x / 13.64` V | checked |
| `0x18` | Canister purge | `x` % | |
| `0x19` | Volumetric efficiency | `x · 0.78 − 0.55` % | |
| `0x1A` | Status 1 | bit 2 fuel pump, bit 1 EGR valve, bit 0 rich/lean | fuel pump checked |
| `0x1B` | Status 2 | bit 5 O2 sensor active, bit 4 closed throttle, bit 3 A/T in D, bit 2 A/C pressure switch, bit 1 power steering switch | closed throttle checked |
| `0x1D` | Intake air temp | `x · 0.625 − 40` °C | no sensor on the test car: constant `6`, shown as "no signal" |

IAC calibration and EGR solenoid control for this ECU, plus a `0x14` request that erases the parameters stored in the ECU. This app sends none of these; only the idle command is available.

"Confirmed" means checked on the car against measurements, a multimeter or a reference scan tool.

| Byte / bit | Code | Fault |
|---|---|---|
| 0 / 0 | 13 | Oxygen (lambda) sensor |
| 0 / 1, 0 / 2 | 14, 15 | Coolant temperature sensor high / low |
| 0 / 3, 0 / 4 | 21, 22 | Throttle position sensor high / low |
| 0 / 5, 0 / 7 | 23, 25 | Intake air temperature sensor high / low |
| 0 / 6 | 24 | Vehicle speed sensor |
| 1 / 0, 1 / 1 | 31, 32 | MAP sensor high / low |
| 1 / 2 | 41 | Ignition fail-safe signal |
| 1 / 3 | 42 | Crank angle sensor (in the distributor) |
| 1 / 4 | 51 | EGR system |

ECU `1202` has the same byte 0. Its byte 1 is:

| Byte / bit | Code | Fault |
|---|---|---|
| 1 / 0, 1 / 1 | 33, 34 | Airflow meter (MAF) high / low |
| 1 / 2 | 41 | Ignition fail-safe signal |
| 1 / 3 | 42 | Crank angle sensor |
| 1 / 4, 1 / 5 | 44, 45 | Idle switch open / shorted, or TPS badly adjusted |
| 1 / 6 | 51 | EGR system |
| 1 / 7 | 53 | Ground circuit |

## Credits

- [thatdevsherry/suzuki_sdl](https://github.com/thatdevsherry/suzuki_sdl): the initial SDL address map and frame format (Suzuki Baleno).
- Suzuki Vitara JLX 5 doors G16B ECU ID 1202.
- Suzuki Swift SF310/SF413 service manual: idle control, CTP switch and ignition specifications.

## AI Disclaimer

The code is completely built by Claude Code

## License

[MIT](LICENSE)
