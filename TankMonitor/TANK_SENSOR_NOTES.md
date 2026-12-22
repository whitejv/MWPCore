# Tank Level Sensor – Findings and Test Plan

*Compiled 2026-12-16 from InfluxDB data (bucket `MWPWater`, org `Milano`), the TankMonitor code, and the ESP32 raw log `WellMonitor/welldatalogger.csv`. Updated later the same day with the idle-data analysis (§3.4), the capped-zone test (§3.5), ADS1115 notes (§3.6), the recommended input circuit (§8) and the flow-meter code review (§9).*

---

## 1. Summary

The tank level reading has three separate issues:

1. **Scale error (~8–9%)** – the tank reading rises 1.08–1.09 gal for every gallon the well flow meter counts. This is a calibration-constant problem, not noise.
2. **A "sinusoidal" wobble (±5–6 gal)** – **now confirmed electrical** (§3.4). It is present with **all pumps off and no water moving**, and it moves in lockstep with the house and well pressure channels on the same board. Hydraulic causes are ruled out as the main source.
3. **Logging gap** – the tank is only logged while the well pump **or irrigation pump** runs, so idle-tank behaviour (drift, leaks) has never been recorded in Influx.

A season water balance also suggests **~6–7% of pumped water is unaccounted for**, which could be a tank/plumbing leak or unmetered draw, or could be measurement error.

---

## 2. Calibration findings

### 2.1 Conversion chain (tankmonitor.c + ../include/water.h)

```
waterHeight (ft) = PresSensorValue * 3.6557 - 1.2205      // Excel fit, GallonsInTankPress()
tankGallons      = PI * Tank_Radius_sqd * waterHeight * VoltoGal
Tank_Radius_sqd  = 16          // 8 ft diameter tank
VoltoGal         = 7.048052    // <-- TYPO
```

- **`VoltoGal` should be 7.48052** (US gallons per cubic foot). As written it makes every tank reading **5.8% low**.
- Fixing `VoltoGal` alone makes things *worse* (tank would read ~15% above the well meter), which means the **height slope `ConstantX = 3.6557` is too steep by ~14–16%**.

### 2.2 Dec 9 2026 fill test (6:23 PM – 9:44 PM CST)

| Measure | Value |
|---|---|
| Well flow meter total | 1,857 gal |
| Tank sensor change | 210 → 2,234 gal (+2,025 gal) |
| Ratio (tank ÷ meter) | **1.082**, constant from bottom to top of the fill |
| Raw sensor change | 0.496 → 2.059 (adc_x5 units, ~volts) |
| Implied true scale | ~1,188 gal per unit (code uses ~1,295) |
| Residual scatter after removing the slope | ±5 gal, **no correlation with temperature** (6 °F swing, r = 0.07) |

A constant ratio across the whole tank height means a **scale (span) error**, not an offset, and not barometric or temperature drift.

- With `VoltoGal` fixed (376 gal/ft for an 8 ft tank), the well meter implies **ConstantX ≈ 3.16 ft/unit** (stopgap: `ConstantX ≈ 3.160`, `Constant ≈ 1.055`, which keeps the same zero point).
- If the irrigation meters are trusted instead, ConstantX ≈ 3.28.

### 2.3 Drawdown check (irrigation-only days, Sept 2026)

On 5 days with irrigation but no well run, the tank drop was **1.05×** what the irrigation zone meters counted (1,950 vs 1,857 gal).

| Comparison | Tank reads |
|---|---|
| vs well meter (fill) | ~9% high |
| vs irrigation meters (drawdown) | ~5% high |
| → irrigation meters vs well meter | irrigation meters read ~4% higher for the same water |

### 2.4 The 6-inch sensor offset

The offset is **handled correctly**. A constant offset cancels out of level *changes*, and on Dec 9 the reading started rising within the first minute, so the sensor was submerged. If the sensor outputs ~0.5 at zero pressure, the current formula places it ~7 in off the bottom, which is consistent with the stated 6 in.

### 2.5 4–20 mA → derive calibration from first principles

Because the sensor is 4–20 mA, the Excel fit can be replaced with:

```
height_ft = ((V / R_shunt) - 0.004) / 0.016 * sensor_full_scale_ft  + sensor_offset_ft
```

**Needed:** shunt resistor value (Ω) and sensor range (e.g. 0–5 psi = 11.54 ft water; 0–3 m = 9.84 ft). Compare the resulting ft/volt against the ~3.16 measured above.

---

## 3. The ~2-minute wobble

### 3.1 What the data shows (Dec 9 fill, 01:00–01:20 UTC, 1 Hz raw)

- Raw tank signal (logged in the tank series as **`amperage`** = `adc_x5`), detrended: **sd ±5.7 gal, ~19 gal peak-to-peak**, dominant period **~100–130 s**.
- The **well-line pressure** (`pressurePSI` from the well3 device, ~2.5–2.7) cycles on the same ~120–150 s period.
- Correlation between the two: **r = −0.87 at ~0 s lag** (opposite direction, simultaneous).
- Regressing out the well-pressure signal cuts the tank noise **from ±5.7 to ±2.8 gal**.
- Raw values step in exact **0.1875 mV** increments, the LSB of an **ADS1115 at the ±6.144 V gain setting**. The tank sensor is read via `wellSens_.well.adc_x5`, so it is on the **same sensor board/ADC as the well pressure sensor**.
- No coherent 60 Hz mains aliasing found (fit R² ≈ 0.04, same as noise controls).

The tank cannot physically swing ~19 gal every 2 minutes while filling at a steady 9 GPM, so something is moving both readings.

### 3.2 Candidate causes

| # | Cause | Fits the data? |
|---|---|---|
| A | **Shared ground/return crosstalk.** The well sensor's loop current flowing through a shared return conductor or ground path shifts the tank shunt voltage seen by the ADC: simultaneous and opposite in sign. | ✅ Best fit |
| B | **Hydraulic.** Fill pipe discharging near the sensor: higher line pressure → faster jet → lower static pressure at the sensor (Bernoulli). Also simultaneous and opposite. | ✅ Possible; only during fills |
| C | **Loop supply sag below compliance** when the pump runs. 4–20 mA is immune to supply changes only while the loop has enough voltage headroom. | ⚠️ Possible |
| D | Plain supply/reference drift (ratiometric) | ❌ Unlikely with 4–20 mA |
| E | Barometric or temperature effects on the sensor | ❌ Too slow; no temperature correlation |

**Separately:** the well-line pressure itself cycles every ~2 minutes at steady flow. That is worth understanding too (pressure regulator or pressure switch hunting?).

> **Update:** the idle data in §3.4 rules out B (no water moving) and makes A, a common-mode disturbance on the shared ADC front end, the leading explanation.

### 3.3 Current smoothing

`moving_average` with `window_size = 40` at ~1 Hz averages ~40 s, **shorter than one wobble cycle**, so much of the wobble passes through. Use an average of **≥ 120 s** (one full cycle), or subtract the well-pressure-correlated term, until the root cause is fixed.

### 3.4 Idle data from the ESP32 raw log (welldatalogger.csv, Sept 2025)

The ESP32 sends one message per second, and the CSV holds every analog channel sampled together (layout per `WELLSENS_` in `include/water.h`):

| CSV column | Field | Meaning |
|---|---|---|
| 13 | `adc_x2` | Well 3 pump amperage |
| 12 | `adc_x1` | Pump amperage (irrigation pump in this file) |
| **16** | **`adc_x5`** | **Tank hydrostatic pressure** |
| 17 | `adc_x6` | House water pressure |
| 18 | `adc_x7` | Irrigation water pressure |
| 19 | `adc_x8` | Well 3 water pressure |
| 21 | `pressurex` | Atmospheric pressure (inHg) |

The file holds 257 unique seconds (~4.3 min; some messages were logged twice and were de-duplicated by `cycle_count`). The well pump was off throughout; the irrigation pump was off for the first 69 s, on for 175 s, then off.

**Idle stretch (first 69 s: all pumps off, irrigation pressure static 0.61–0.64):**

| Channel | Second-to-second jump size | Moves with the tank? (correlation of jumps) |
|---|---|---|
| **Tank** | **5.4 mV ≈ ±6 gal**, flipping between two levels (~1.796 / ~1.808) every few seconds (period ~6–8 s) | — |
| House pressure | 3.0 mV | **Same way, +0.58** |
| Well pressure | 2.2 mV | **Opposite way, −0.69** |
| Irrigation pressure | 3.1 mV | Weakly opposite, −0.24 |

**Conclusion:** with nothing physically happening, the tank still swings ±6 gal, and the house and well channels jump at the same instants. The well channel moves the opposite way, **the same sign as on Dec 9 (−0.87)**. Water cannot do that, so the disturbance is entering through the **shared electronics** (ADC front end, shunt returns or ground).

**Ruled out:** inflow turbulence / fill pipe, well-pump current, a faulty tank sensor alone.

**Open question:** in this 2025 file the wobble is fast (~6–8 s, two-level jumps). In the Dec 9 Influx data, second-to-second changes are small with a slow ~2-minute wander. Either something in the path now smooths the reading (ESP32 firmware or pre-log averaging), or there are two different disturbances. A new raw log recorded alongside Influx will settle this (test #2 in §6).

### 3.5 Capped-zone test (2026-12-16, 7:47:39–7:48:46 AM CST)

Commanding the capped zone (Controller 1, zone 15) did trigger tank logging, but:

- **Water did leave the tank:** the irrigation pump pressurized the irrigation lines from **2 → 52 PSI** in ~55 s, and the irrigation meter counted **~21 gal** (25–28 GPM falling to 0). The raw tank reading fell 2.0319 → 2.0100 (~28 gal on the current code scale), so the sensor tracked a real draw.
- **Logging lasted only 67 s:** tankmonitor publishes the tank record only while `well_pump_3_on || irrigation_pump_on`. Once the line reached ~52 PSI the irrigation pump stopped, so logging stopped. With a capped zone this method is self-limiting.
- Only ~13 s of true idle was captured: flat to ±0.001 (≈ ±1.3 gal), too short to judge a wobble.
- Bonus: the irrigation pump draws ~2.0 A while flowing and ~1.57 A against a closed zone, which could be useful for alerts.

An optional always-log `-a` flag for tankmonitor was drafted and then reverted at your request. The ESP32 raw CSV is the better way to capture idle data.

### 3.6 ADS1115 notes (what the chip can and cannot do)

- **There is no separate filter to enable.** The only filtering is the built-in delta-sigma decimation filter, and its averaging is set by the **data rate (DR)**: 8, 16, 32, 64, 128, 250, 475, 860 SPS. Lower DR means more averaging and lower noise. Many libraries default to 128 SPS or higher.
  - **Recommendation: 8 SPS** (125 ms per conversion). With 4 channels per chip that is 0.5 s per sweep, which fits the 1 s reporting cycle.
  - At DR = 8 SPS the datasheet specifies 105 dB common-mode rejection at 50/60 Hz.
- **TI recommends a first-order RC filter at the inputs** in addition to the digital filter. For 4–20 mA loops, that means a capacitor across each shunt (~0.1–1 µF).
- **Gain:** raw data steps by 187.5 µV, so the ADC is on the **±6.144 V** range. If the tank signal stays below ~4 V, **±4.096 V** gives finer steps.
- **Channel-switching pitfall:** in continuous mode, a new MUX setting takes effect only after the conversion in progress completes. TI's guidance is to discard the first sample after a channel change, or use single-shot mode and wait for the conversion to finish. A stale read would give the *previous channel's* value. Your channels sit at quite different levels (0.57 / 1.8 / 2.8 V), so that would show as large jumps; it probably does not explain the small correlated wobble, but confirm the firmware handles it.
- **Limits:** ADS1115 noise is in the **microvolts**, while the observed disturbance is **~5 mV**, about 25× larger and shared across channels, so it is external to the chip.
  - A lower DR plus firmware averaging will suppress **fast** disturbances (Wi-Fi transmit bursts, 60 Hz hum, the 6–8 s jumps).
  - It **cannot** remove the **slow ~2-minute wander**, which needs a fix at the source (differential reads, separate loop returns) or ≥ 2-minute averaging in software.

---

## 4. Logging observations

- The tank series (Controller 5, topic `.../tank/`) **only publishes while the well pump or the irrigation pump runs** (`well_pump_3_on || irrigation_pump_on`). In the 30 days before Dec 15 it logged on just 3 days (Nov 23, Nov 28, Dec 9).
- In the tank series, field **`amperage` = raw sensor (`adc_x5`)** and **`pressurePSI` = computed water height in feet** (`log_.log.pressurePSI = water_height`). Rename these to avoid confusion (e.g. `rawSensor`, `waterHeightFt`).
- `gallonsTank` is also carried in irrigation and well records, so tank level is visible when the irrigation zones run, but smoothed.

---

## 5. Season water balance (June–Nov 2026)

- Well pumped **213,027 gal**; irrigation meters (Controllers 0+1+2) counted **206,529 gal** (97%); tank fell ~970 gal over the period.
- Correcting for the meter ratios in §2.3, **~6–7% (~14,000 gal, ~75–80 gal/day) is unaccounted for**: a tank/outlet leak, overflow, an unmetered draw, or non-constant meter error.
- The house does **not** draw from the tank.
- **Controller 0 / Zone 0 = unassigned irrigation water.** Any irrigation flow for which the routine cannot tell the controller and zone is logged as C0/Z0. It is real irrigation water, so it belongs in the irrigation total (as above). **There is no double counting:** a second-by-second check over Aug 1–14, 2026 found **0 seconds** where C0 and a C1/C2 zone both logged flow. Minutes containing both (1,094 min, Jun–Nov 2026) are hand-offs: C0 logs the first seconds of a run until the zone is identified, then the zone takes over (the capped-zone test showed 17 s on C0, then C1 zone 15).
- **So C0 does not change the ~6–7% unaccounted water.** It does change the zone-level picture:
  - The **October 2026** "gap" on Controllers 1 and 2 is not missing water: the 12,669 gal logged on C0 that month was zone water that could not be attributed.
  - The **August 2025** Controller 2 anomaly (all zones only ~200–500 gal) matches C0 jumping to 16,346 gal that month, so C2's water was logged as unassigned.
  - C0 fell from 28,204 gal (May–Sep 2025) to 8,710 gal (2026), meaning better zone attribution in 2026. Per-zone 2025 figures are therefore understated wherever C0 was large.

---

## 6. Prioritized test list (re-ranked 2026-12-16 after the idle analysis)

The wobble is electrical, so electronics fixes move to the top. Items 1–3 need no trip to the tank.

| # | What | Why | Effort |
|---|---|---|---|
| 1 | **Record the shunt resistor values and the sensor range/model**; confirm which loops share returns and ground on the ADS1115 board(s). | Needed for the first-principles calibration (§2.5) and to plan the wiring fix. | Minutes |
| 2 | **New ESP32 raw log (welldatalogger.csv)**: 10–15 min fully idle, then a few minutes of well fill. Note the start time so it can be lined up with Influx second by second. Optional: unplug the well pressure sensor briefly and note when. | Settles fast-vs-slow wobble (§3.4 open question), checks whether the data path smooths, and tests crosstalk directly. | Easy |
| 3 | **Review the ESP32 ADS1115 configuration**: data rate, gain, single-shot vs continuous, and channel-switch handling. | Quick wins: 8 SPS, single-shot with wait, ±4.096 V if headroom allows (§3.6). | Code review |
| 4 | **Set DR = 8 SPS, use single-shot mode, and average several readings per channel in firmware.** | Suppresses fast common-mode noise (Wi-Fi bursts, 60 Hz, the 6–8 s jumps). | Firmware |
| 5 | **Read each shunt differentially** (circuit in §8) (e.g. AIN0–AIN1 across the resistor) instead of single-ended to ground. | Removes ground-shift and common-mode error, the main suspect. | Wiring and firmware |
| 6 | **Give each 4–20 mA loop its own return conductor** to its own shunt, with a single-point (star) ground at the ADC. | Permanent fix for shared-return crosstalk. | Wiring |
| 7 | **Capacitor across each shunt** (~0.1–1 µF). | Datasheet-recommended RC input filter; kills fast pulses. | Small |
| 8 | **Check ESP32 / ADC power and ground**: separate or filtered analog supply, and whether Wi-Fi TX bursts line up with the jumps (if so, sample while the radio is idle). | A likely source of a disturbance shared by every channel. | Bench |
| 9 | **Measure the loop supply voltage** at each sensor while the pumps start and run. | Rules supply sag / compliance in or out. | Meter check |
| 10 | **Bucket-test the well and irrigation flow meters** (timed 5-gal fills), then set matching calibration factors (§9). | Anchors true volume for the calibration and the water balance. | 15 min |
| 11 | **Fix `VoltoGal` → 7.48052 and replace the Excel fit** with the 4–20 mA formula or a two-point tape fit (after #1 and #10). | Removes the ~8% scale error. | Code |
| 12 | **Two-point tape calibration and confirm the 8 ft inside diameter.** | Independent check of slope and tank area. | At tank |
| 13 | **Interim software smoothing**: average ≥ 120 s, or regress out the well-pressure term (halves the noise on Dec 9 data). | Stopgap until the electronics are fixed. | Code |
| 14 | **Leak / overflow check on the tank and outlet plumbing.** | Explains the ~6–7% unaccounted water (§5). | At tank |
| 15 | **Investigate the ~2-min well-line pressure cycle** (regulator or pressure-switch hunting); note it may itself be partly electrical given §3.4. | Separate issue to confirm. | At well |
| 16 | **Rename tank log fields** (`amperage` → raw sensor, `pressurePSI` → water height ft). | Avoids misreads. | Code |

**Deprioritized:** fill-pipe position / stilling well (hydraulic cause ruled out as the main source by idle data).

## 7. Data references

- Fill test: 2026-12-10 00:23–03:44 UTC (Dec 9 6:23–9:44 PM CST). Controller 3 Zone 1 = well, Controller 5 Zone 0 = tank.
- Wobble analysis window: 2026-12-10 01:00–01:20 UTC, 1 Hz raw (`MWPWater`).
- Drawdown days: Sept 4, 6, 12, 13, 20, 2026.
- Idle raw data: `WellMonitor/welldatalogger.csv` (Sept 2025, 1 msg/s, cycle_count 17675–17931).
- Capped-zone test: 2026-12-16 13:47:39–13:48:46 UTC (Controller 0 / Controller 1 zone 15 / Controller 5).
- Aggregates: `MWPWater_Aggregated` (minute/hourly/daily/weekly/monthly, rebuilt 2026-12-15, back to Nov 2024).
- **Caution:** data from roughly Aug 20 to Nov 13, 2025 comes from a leak and a hardware/software refactor. See §10 before using it, including the Sept 2025 idle log in §3.4.

---

## 8. Recommended input circuit (per 4–20 mA sensor)

![Differential shunt read with input filter](TANK_SENSOR_SCHEMATIC.svg)

*(Drawing: `TANK_SENSOR_SCHEMATIC.svg` in this folder. Text version below.)*

```
 +12 V ──────────────► Tank sensor (4–20 mA) ──────────┐
   │                                                   │  loop current
 12 V supply                                           │
   │                                                   ●─────[ 1 kΩ ]──●──────► AIN0 ┐
   │                                                   │                │             │
   │                                              [ Shunt R ]         ═══ 1 µF        │ ADS1115
   │                                              (e.g. 250 Ω)          │             │ reads
   │                                                   │                │             │ AIN0 − AIN1
   │                                                   ●─────[ 1 kΩ ]──●──────► AIN1 ┘
   │                                                   │                              │
  0 V ─────────────────────────────────────────────────● STAR GROUND ◄─────────── ADC GND
```

**Why each part:**

- **Differential read (AIN0 − AIN1)** measures the voltage *across* the shunt. Any shift in ground voltage appears equally on both inputs and cancels. This is the fix for the shared-ground disturbance in §3.4.
- **RC filter (2 × 1 kΩ + 1 µF across the inputs)** gives a cutoff of 1 / (2π × 2 kΩ × 1 µF) ≈ **80 Hz**, i.e. 10× the 8 SPS data rate, in line with TI's guideline (cutoff from the data rate up to 10× it). Use 10 µF (≈ 8 Hz) for heavier filtering. The error from the series resistors is negligible against the ADS1115 input impedance.
- **Star ground:** each loop's return wire, the supply 0 V and the ADC GND meet at **one point only**. Keep the ESP32's digital ground current off the loop return wires.
- **Shunt on the ground side** keeps both ADC inputs near 0 V, safely within the ADS1115 input range.
- Run the two shunt-to-ADC wires as a **short twisted pair**.

**Limits and checks:**

- **Each ADS1115 has only two differential pairs** (AIN0–AIN1, AIN2–AIN3). Reading all four pressure sensors (tank, house, irrigation, well) differentially needs **two ADS1115s**; otherwise do the **tank and well** first.
- **Loop voltage headroom:** a 250 Ω shunt drops 5 V at 20 mA. A dual-output Mean Well's 12 V rail is only loosely regulated (e.g. RD-35A: ±6% on the 12 V rail vs ±2% on the 5 V rail, and it shifts with 5 V load), so at the low end (~11.3 V) the sensor sees only ~6.3 V. Compare this with the sensor's minimum supply voltage. A smaller shunt (100–150 Ω → 0.4–2.0 V or 0.6–3.0 V) leaves more headroom and suits the ±2.048 V / ±4.096 V ADC ranges.
- **Power supply:** the Mean Well's switching ripple (up to ~80–120 mV p-p, at high frequency) is removed by the ADC filter and cannot cause a slow ~1–2 min wander. The supply is probably not the main cause but is not ruled out. To check, log the 12 V rail (through a divider) on a spare ADC channel alongside an idle recording; if it tracks the tank wobble, the supply or the loop headroom is involved.

---

## 9. Flow-meter code review: `mylib/flowmon.c` as used by Well3Monitor and IrrigationMonitor (2026-12-16)

Both monitors call the same library routine on the same ESP32 message (`wellSens_`: `flowData1` = well 3, `flowData2` = irrigation), unpacking a 32-bit word into pulses (12 bits), milliseconds (19 bits) and a new-data flag (1 bit). Gallons per pulse = 2/60 × calibration × 0.264172 (≈ 0.0088057 gal/pulse at cal 1.0).

### 9.1 Inconsistencies found

| # | Issue | Where | Effect on the water balance |
|---|---|---|---|
| 1 | **Different calibration factors** for what appear to be identical meters (same `LPM = 2 × Hz` formula, consistent pulse rates). An older `.935` for irrigation is commented out. | `well3monitor.c`: `flowmon(..., .98)`; `irrigationmonitor.c`: `flowmon(..., 1.0)` | Irrigation reads **~2% high relative to the well** for the same water, which is about half of the ~4% meter disagreement found in §2.3. If `.935` was a real measurement, irrigation over-reads further, making the true unaccounted water slightly **larger**. It affects which meter to trust, not whether water is missing. |
| 2 | **Flow logged only while the pump flag is on.** Pulses counted just before the flag turns on and just after it turns off are never written to Influx. | `if (wellMon_.well.irrigation_pump_on == 1)` / `if (wellMon_.well.well_pump_3_on == 1)` around `publishLogMessage` | The 2025 raw log shows ~0.5 gal before pump-on and ~0.3 gal after pump-off per cycle on the irrigation meter. Irrigation has ~13 runs/day (early July) versus a few well fills/week, so the loss falls almost entirely on irrigation: **≈ 0.8 gal × ~2,000 runs ≈ 1,500–2,000 gal/season (~1%)**. A real but small contributor to the missing water. |
| 3 | **Single-message buffer:** the MQTT callback `memcpy`s the latest message and the 1 s loop reads then clears it (`flowData = 0`), so two messages between reads lose one. | `msgarrvd.c` + both monitors' main loops | Measured on 3 days of July 2026: mid-run double-zeros 0.65% (irrigation) vs 0.76% (well), balanced by double-nonzeros 0.63% / 0.62%. These are phase slips, symmetric and **negligible**. |
| 4 | **Pulse-count cap does not match what is deployed.** Source rejects any interval with > 100 pulses (`PULSE_COUNT_THRESHOLD 100` → flow set to 0). Irrigation regularly exceeds 100 (up to 129 per message in the 2025 raw log, up to 121 in July 2026 Influx data, 1,610 intervals > 100 in two weeks), and those *were* recorded. | `mylib/flowmon.c` (Mac copy, Sept 2025) | The code built on the Pi must differ from this copy. **Check the deployed `flowmon.c`:** if its cap sits just above normal irrigation flow (~120), the highest-flow intervals could be silently zeroed. Set the cap well above the maximum real reading (e.g. 300) so it only rejects glitches. |

Other checks: the 12-bit pulse field (max 4095) and 19-bit milliseconds field have ample range; intervals ≥ 5,000 ms or with ms = 0 are also discarded as zero flow (rare in practice).

### 9.2 Conclusion

The code issues make the irrigation meter read somewhat **high** (#1) and lose roughly **1%** at pump starts/stops (#2). Neither comes close to explaining ~14,000 gal (~6–7%). **A physical cause (tank/outlet leak or overflow) remains the leading explanation**; confirm with several hours of idle tank data once the electrical noise is fixed.

### 9.3 Recommended code changes

1. **Calibrate both meters by bucket test** and use the measured factor for each (replace `.98` / `1.0`).
2. **Log flow whenever `newData` carries pulses**, not only while the pump flag is on (or keep logging for ~10 s after the flag drops), so start/stop flow is captured and attributed.
3. **Raise `PULSE_COUNT_THRESHOLD`** to well above the highest real reading (e.g. 300) and confirm the Pi's built copy matches source control.
4. Optional: count rejected intervals (cap, ms limits) and publish that count, so silent drops become visible.

---

## 10. Unreliable data window: late Aug to mid-Nov 2025 (leak plus refactor)

**Treat data from roughly Aug 20 to Nov 13, 2025 with caution.** Don't use it for trends, calibration or before/after comparisons unless the result holds up outside this window.

### 10.1 What was going on

- During this period the data showed inconsistencies. These were first blamed on the electronics and were eventually traced to a **real leak** in the system.
- The search for the cause led to a **hardware and software refactor**: ESP-IDF, an ESP32 Feather, FreeRTOS, and PCNT for counting pulses. The goal was a more deterministic system.
- So in this window the plumbing was faulty (the leak) and the monitoring system was changing at the same time.

### 10.2 Signatures of the window in the data (C3Z1 well, found 2026-12-16)

| Date (2025) | What changes in the data |
|---|---|
| Aug 28–30 | Very long well runs (12.3 h, 10.5 h). Flow of 6.2 GPM on Aug 29. The well pumped ~7,000 gal more than irrigation logged, but the tank didn't rise to match (the leak and/or work on the system). |
| Aug 31 – Sep 9 | Data gap. Only brief well starts, with high current and almost no flow. |
| **Sep 10** | Well pump `avg_amperage` steps from ~1.56 to ~2.02 A and stays there; irrigation and house pump currents don't change. The stream timing changes too: average nonzero `intervalFlow` 0.298 → 0.263 gal, nonzero fraction 55% → 60%. |
| Sep 30 – Oct 1 | Another brief timing change (the `wellmonitor` binary is dated Sep 30, 2025). |
| Oct 25 – Nov 6 | Data gap. Afterward, well-line `pressurePSI` is a full step higher (~2.6 → ~3.6). This is almost certainly a scaling change, not physical. |
| **Nov 13** | PCNT goes live. `intervalFlow` falls into fixed 2 s windows with just 2 values one pulse apart (0.3082 and 0.3170 gal), instead of 4 values with irregular timing. Std dev of nonzero intervals ~0.007 → ~0.004. Daily GPM is unchanged (~9.3). |

### 10.3 Consequences for analysis

- **Well amperage:** it is unresolved whether the Sep 10 current step is real or a scaling change from the new hardware. Check with a clamp meter on the well pump while it runs. A reading of ~1.5 A means the logged values are a scaling change; ~2.0 A means the increase is real. Before resolving this, don't compare 2025 well current with 2026.
- **Well GPM:** the drop from ~9.9 (spring 2025) to ~9.3–9.4 (after Sep 2025) straddles the window, so part of it may be measurement.
- **Well pressure:** don't compare values from before Nov 6, 2025 with later ones.
- **Water balance:** the Aug–Oct 2025 "missing water" includes the real leak. Don't fold it into seasonal leak estimates for other years.
- **The Sept 2025 raw log** (`welldatalogger.csv`, §3.4) was recorded under the old firmware and hardware. Its wobble conclusions were confirmed by the Dec 2026 idle log, but don't rely on its absolute ADC values.
- **The May–Sep 2025 vs 2026 comparison sheet:** September 2025 falls inside this window.
- **Clean baselines:** before Aug 20, 2025 (old system), and from Nov 13, 2025 on (PCNT system).

