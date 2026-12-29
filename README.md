# HeatRecoveryVentilator
Building a custom heat recovery ventilator system controllable in Apple Homekit over Matter over Thread
# Marley MEnV 180 ventilation retrofit

**Status:** design baseline for prototyping, 29 December 2026. This is a proposed retrofit, not a validated product. Distinguish confirmed observations, design decisions and open tests before changing hardware or firmware.

## 1. Objective and existing installation

Replace the deteriorating fan assemblies in a Marley regenerative heat-recovery ventilation installation while retaining the existing ducts, ceramic heat-storage cores and filters. The original fan developed bearing noise and corrosion-related electrical faults in a humid, temperature-cycling airstream.

The main new requirement is **acoustic continuity**: the periodic change of airflow direction must not create a conspicuous silence/noise/silence pattern. Minimize steady-state noise, motor tones, bearing noise and vibration, but also avoid a perceptible noise bump during handover.

The installation has **two ventilation tubes operating in complementary phases**. The planned system uses one local ESP32-C6 controller per tube, each controlling two fixed-direction fans. The longer-term purchase plan mentioned **eight fans**; the allocation of all eight across the installation is not yet specified. The immediate prototype uses **two fans in one tube**.

## 2. Physical and airflow constraints

| Parameter | Current baseline |
|---|---|
| Marley wall opening / tube outside diameter | 180 mm nominal; **not** the available fan diameter |
| Tube internal diameter | Less than 180 mm because of wall thickness; previously estimated at most ~160 mm, **not directly verified here** |
| Existing fan / desired replacement envelope | **Approximately 140 mm diameter**, based on a prior physical measurement |
| Ceramic heat exchanger and filters | Retain; substantial pressure resistance |
| Marley nominal installed airflow levels | **16 / 25 / 37 m³/h** (low / medium / high) |
| Original whole-unit electrical input | Approximately **3 / 4.5 / 7 W** at the three settings |
| Original reversal interval | Approximately **70 seconds** |

**Selection rule:** Compare fan pressure-flow curves at the installed duct resistance. Do **not** compare a candidate's free-air m³/h rating directly against Marley's installed-system airflow. Electrical input power is a useful first filter, but does not alone establish pressure capability, acoustic performance or efficiency.

A nominal 140 × 140 mm square frame has a ~198 mm diagonal and will not fit intact in the circular tube. Corner trimming is acceptable only if it does not compromise the circular shroud, structural supports, motor mount or electrical insulation. Check the **actual fan assembly envelope**, blade clearance and axial space for two opposing fans before cutting.

## 3. Selected prototype fans

**Planned prototype purchase:** two **Noctua NF-A14 industrialPPC-24V-3000 SP IP67 PWM** fans (exact **SP / IP67 / 24 V** variant; do not silently substitute the older non-SP or 12 V model).

Previously discussed manufacturer specifications, to verify against the actual delivered labels/datasheet:

- 24 V DC nominal; 12–26.4 V operating range.
- 140 × 140 × 25 mm nominal square frame.
- Maximum electrical input approximately **7.92 W (0.33 A)** per fan.
- Maximum speed approximately **3,000 rpm**; quoted maximum noise approximately **41.3 dB(A)** under manufacturer test conditions.
- IP67-rated construction; SSO2 bearing; integrated motor driver.
- Four-wire control: ground, +24 V, tachometer, PWM.
- Standard approximately **25 kHz PWM** speed command, **0% = stop** according to the previously located Noctua engineering specification. Nominal reference points: 25% ~1,050 rpm; 40% ~1,550; 60% ~2,150; 80% ~2,600; 100% ~3,000. Treat these as nominal, not a closed-loop calibration.
- Tachometer nominally **two pulses per revolution**.

**Why selected:** readily purchasable in small quantities in Europe, modest cost (roughly €40 each when previously checked), humidity protection, integrated quiet motor control, speed regulation and tach feedback. **Not yet validated:** fit after frame modification, acoustic behavior at installed operating points, static pressure/flow through the core, start/stop transients and long-term condensation performance.

Do not use the old ebm-papst 4314M or ECI-42.20 motor as the default design. Those were earlier alternatives, superseded by this prototype selection.

## 4. Airflow and make-before-break control

Per tube:

- **Fan A:** exhaust, house → outdoors.
- **Fan B:** intake, outdoors → house.
- Only **one fan is normally commanded on**. Both run briefly during handover, not continuously.
- At each approximately 70-second phase boundary, **start the incoming fan**, allow a nominal **2-second spin-up overlap**, then **command the outgoing fan off**. The outgoing rotor may coast for another 1–2 seconds.
- Make phase duration, acceleration ramp, commanded overlap and nominal fan speed configurable. Initial overlap target 2 s; support testing around 2–4 s.

Example timeline, assuming Fan A starts at t=0:

| Time | Fan A (exhaust) | Fan B (intake) |
|---|---|---|
| 0–2 s | Ramp to nominal | Off |
| 2–70 s | Nominal | Off |
| 70–72 s | Nominal | Ramp to nominal |
| 72–74 s | Coasting to stop | Nominal |
| 74–140 s | Off | Nominal |
| 140–142 s | Ramp to nominal | Nominal |
| 142–144 s | Nominal | Coasting to stop |
| 144–210 s | Nominal | Off |

Repeat, with a new handover at ~210 s. The **70 s is between incoming-fan start events**, not necessarily between measured net-flow reversals. Opposing fans may reduce or temporarily cancel net airflow during overlap; measure this rather than assume smooth airflow reversal. Fan shrouds and the inactive fan add pressure loss.

**Acoustic acceptance is not equivalent to constant RPM or electrical power.** Evaluate perceived loudness, tonal content, turbulence and any beating during the overlap. Tune the ramps using measurements and listening tests in the real installation.

## 5. Electrical architecture

Per tube:

- Retain the existing **24 V DC Marley supply** if its measured rating, protection and wiring can support the retrofit.
- Supply both Noctua fans with continuous 24 V; command speed/stop via their PWM control pins.
- Use a suitable fused/protected **24 V → 5 V (or 3.3 V)** converter for the ESP32-C6, with appropriate regulation for the actual development board.
- Common signal ground where required, with careful wiring, strain relief and condensation protection.
- Drive each fan's PWM input via an **open-drain/open-collector level-compatible interface** (for example a small transistor), not by applying 24 V or assuming direct GPIO connection is safe. Confirm input pull-up voltage and polarity from the exact Noctua specification.
- Read each tachometer through a correctly rated pull-up/interface to **3.3 V**; never expose ESP32 GPIO to 24 V. Verify tach output electrical characteristics before wiring.
- Use separate PWM and tach channels for A and B. ESP32-C6 LEDC and PCNT peripherals are preferred.
- During handover, **both fans may draw power at once**. At nominal maximum ratings, two fans can require approximately **15.84 W / 0.66 A at 24 V**, plus controller power and startup margin. The supply must be qualified for this overlap even though only one fan accelerates at a time.
- Do not assume the original fan's 0.19 A rating represents the power supply's maximum output.

**Original Marley motor interface (historical only):** black ground, red continuous +24 V, yellow ~150 Hz signed duty-cycle command with ~50% stop, blue unknown. The new controller does **not** need to emulate that protocol.

## 6. Firmware architecture and requirements

**Hardware in hand:** ESP32-C6 N4R2 dual-USB-C development board; CH343 USB-UART port used for initial flashing. Verify board pinout, flash size and GPIO assignments on the actual board. Do not hardcode an unverified pin map.

**Toolchain:** Visual Studio Code, Git/GitHub, GitHub Copilot, **Espressif ESP-IDF in C/C++**. ESP-IDF is installed; Hello World build/flash is the current milestone. Add **ESP-Matter** only after the local control path works. Pin compatible ESP-IDF and ESP-Matter versions in the repository; do not assume arbitrary latest versions are compatible.

Suggested modules:

| Module | Responsibility |
|---|---|
| `fan_driver` | Two independent ~25 kHz PWM outputs; fan stop, ramps and duty limits |
| `tachometer` | Two pulse counters, RPM estimates, stale-signal detection |
| `ventilation_controller` | Non-blocking state machine for the 70 s phases and make-before-break overlap |
| `configuration` | Speeds, ramp time, overlap, phase interval, unit identity, persisted settings |
| `synchronization` | Complementary tube phases, shared epoch, reconnect/recovery behavior |
| `matter_interface` | Apple Home commands and status, isolated from real-time motor scheduling |
| `diagnostics` | Startup/stall faults, supply monitoring if hardware supports it, event logs |

Functional requirements:

1. Run local ventilation autonomously without Apple Home, cloud or Internet access.
2. Use hardware PWM at approximately 25 kHz; map requested ventilation speed to experimentally calibrated duty/RPM values.
3. Control two fans independently, including 0% stop, configurable startup ramp and commanded overlap.
4. Measure both fan speeds via tachometers; detect failure to start, unexpected motion and stalled operation using configurable thresholds/timeouts.
5. Implement a **non-blocking**, deterministic phase scheduler; no long blocking delays in the control loop.
6. Store safe settings and resume predictably after power loss or watchdog reset; avoid unsafe simultaneous high-speed operation on startup.
7. Keep timing, hardware access, networking and Matter code modular so the control algorithm can be unit-tested without fans.
8. Define a safe degraded mode for a failed fan or lost peer synchronization; do not assume balanced ventilation if one unit fails.
9. Expose diagnostic logs and firmware version; plan OTA only after flash size and partition budget are verified.

## 7. Matter over Thread and Apple Home

- Use **ESP32-C6 + ESP-Matter**, with **Matter over Thread** as the target smart-home interface.
- Use the **HomePod mini as an Apple Home / Thread border-router ecosystem component**, not as a presumed NTP server.
- Expose each physical ventilation tube as **one logical fan accessory** with on/off, speed setting, mode and relevant status where supported by the chosen Matter device type and Apple Home UI.
- Internal Fan A/B switching must **not** appear as a user-facing reversal command every 70 seconds.
- Apple Home is for configuration and status, **not for real-time synchronization or the 70-second handover schedule**.
- Validate actual Apple Home support for desired Matter clusters, attributes and operating modes; avoid assuming every Matter feature is displayed in Apple's UI.
- Preserve local operation during Thread border-router or network outages.

## 8. Synchronization between tubes

Two controllers must run in **complementary phases**: when tube 1 exhausts, tube 2 intakes, and vice versa.

Preferred design: direct controller-to-controller synchronization with a shared cycle epoch and each unit scheduling its own future transitions. One unit may act as leader; the other tracks phase and timing, but **does not depend on receiving a command at each 70-second boundary**.

- Exchange cycle epoch/phase, cycle number, mode and speed periodically using a suitable local IP transport over Thread (or Wi-Fi during early prototyping).
- Start with an engineering synchronization target of roughly **100–200 ms**; validate against actual ventilation/acoustic needs.
- If connectivity drops, continue on local monotonic clocks and report degraded sync.
- On reconnection, correct phase gradually or at a controlled boundary rather than causing abrupt fan transitions.
- Define commissioning, leader election/identity, restart, peer failure and extended desynchronization behavior before production use.
- Do **not** rely on Apple Home automations or an undocumented HomePod mini NTP service.

## 9. Prototype plan and acceptance evidence

1. **Toolchain:** build, flash and monitor ESP-IDF Hello World through CH343; commit a reproducible build setup.
2. **Bench PWM:** verify two 25 kHz outputs and transistor-interface polarity with an oscilloscope before attaching fans.
3. **State-machine simulation:** test the full timing table, boundary conditions, stop/restart and fault paths without motors.
4. **Mechanical fit:** try both 140 mm fans in the actual tube; document exact inner clearance, shroud dimensions, permissible frame trimming, axial clearance, secure mounts and vibration isolation.
5. **Electrical:** measure original 24 V supply capacity, voltage sag, running and startup currents, and two-fan overlap current.
6. **Fan behavior:** characterize PWM duty versus tach RPM, startup time, stop/coast time, minimum stable speed and audible motor tones.
7. **Installed performance:** with ceramic core and filters installed, measure airflow direction and flow at low/medium/high settings, noise at a fixed listener position, and the transition acoustic envelope.
8. **Matter:** commission one tube in Apple Home through Thread, verify mode/speed/status and autonomous behavior during network loss.
9. **Pairing:** add the second controller; verify complementary operation, synchronization drift, peer outage and recovery.
10. **Durability:** inspect condensation paths, corrosion exposure, connector protection and maintenance access before permanent installation.

**Prototype pass criteria remain to be quantified:** acceptable perceived noise variation and tonal content, actual airflow at the three targets, acceptable power/temperature margins, and reliable starts/stops over repeated cycles. Do not declare the retrofit validated from fan datasheet values alone.

## 10. Instructions for GitHub Copilot contributors

- Treat this README as the current **design baseline**, not as proof that untested assumptions are true.
- First implement **ESP-IDF Hello World**, then hardware abstraction, PWM/tach, scheduler, tests, Matter, and finally peer synchronization.
- Before adding an ESP-IDF or ESP-Matter API, check the versions installed in this repository and use their matching documentation.
- Keep hardware GPIO assignments, fan calibration and timings in configuration, not scattered constants.
- Prefer small reviewable changes with a successful build and tests at each milestone.
- Do not introduce Arduino, MicroPython, cloud dependencies or a custom BLDC inverter unless the design is explicitly changed.
- Do not assume 180 mm is the available tube inner diameter or compare free-air fan airflow directly with Marley installed airflow.
- Clearly label measured results, manufacturer specifications, estimates and unresolved questions.

## 11. Open decisions

- Exact measured tube inner diameter, original fan mounting details, and available axial depth for two fans.
- Whether the Noctua shrouds can fit safely with limited corner trimming.
- Existing 24 V supply current rating and transient margin.
- Exact Noctua electrical interface behavior on delivered SP units.
- Pressure-flow and acoustic performance of two opposing installed fans.
- Actual installed fan RPM/duty settings and acceptable overlap duration.
- ESP32-C6 N4R2 flash capacity and final board/pin selection.
- Matter device model and Apple Home feature presentation.
- Final Thread peer synchronization transport and fail-safe behavior.
- Allocation of the eventual eight fans among the full installation.
