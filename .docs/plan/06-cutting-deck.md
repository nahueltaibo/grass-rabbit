[← Back to plan](README.md)

# 06 — Cutting deck

Mount the blade motor and gate it behind every interlock built in [03](03-safety-subsystem.md). Nothing here should be able to spin the blade unless drive-side safety already agrees it's safe.

Depends on: [03](03-safety-subsystem.md).

## BOM

| Part | Qty | Have | Notes |
|---|---|---|---|
| 775-class brushed DC motor, 12 V, ~5,000–7,000 rpm no-load | 1 | buy | Loaded speed ~4,000–5,500 rpm, no gearbox. Check the listing's no-load rpm and current |
| BTS7960 module | 1 | buy | Same driver as the wheels |
| 0.1 µF ceramic capacitor | 1 | buy | Across the motor terminals |
| INA226 current sensor breakout | 1 | buy | Blade line stall detection |
| Razor blades, spare set | 1 | check | |
| Pivot bolts + thread locker | 1 set | check | |
| E-stop button | — | from 03 | Already bought in [03](03-safety-subsystem.md) |

## Tasks

- [ ] Mount the blade motor, rotor and blades per the existing mechanical design
- [ ] Wire the blade motor to its BTS7960 and the ESP32-S3, with blade PWM at zero on boot and after any reset
- [ ] Add a software brake: stop by driving both low-side outputs on so the motor shorts and the disc stops quickly
- [ ] Add INA226 current sensing on the blade line
- [ ] Gate blade spin-up behind all four conditions: no tilt fault, no bumper fault, e-stop closed, explicit software command
- [ ] Bench-test stall detection — load the blade against resistance and confirm the cutoff trips

## Exit test

The blade spins only when every interlock is satisfied. Tripping any one of tilt, bumper, e-stop or watchdog stops the blade within a defined time budget. A simulated stall is detected and stops the blade. Blade current at target rpm on real grass is measured and sits inside the motor's continuous rating.
