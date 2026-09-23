[← Back to plan](README.md)

# 03 — Safety subsystem

Wire the bumpers, tilt/lift cutoff, e-stop button and watchdog into the drive loop built in [02](02-drive-subsystem.md). This is the gate everything after it has to pass through — no autonomy and no blade until this holds.

Depends on: [02](02-drive-subsystem.md).

## BOM

| Part | Qty | Have | Notes |
|---|---|---|---|
| MPU-6050 (GY-521) breakout | 1 | buy | Roughly $2–3. Cheaper stand-in for the BNO085 — pitch/roll only |
| NC mushroom e-stop button | 1 | buy | Read by the ESP32-S3 as an input. Drops drive and blade PWM in software |
| Bumper microswitches | 2 | on hand | Already fitted in [00](00-chassis-redesign.md) |

## Tasks

- [ ] Wire the existing bumper microswitches to ESP32-S3 interrupts, confirm each side reports independently
- [ ] Mount the MPU-6050, run a complementary filter, confirm pitch/roll matches a phone-measured tilt
- [ ] Implement tilt/lift cutoff — drive motors stop above a threshold angle
- [ ] Wire the e-stop button to an ESP32-S3 input, confirm pressing it stops both drive motors immediately
- [ ] Implement a watchdog that stops drive if the control loop stalls, and verify it with a simulated hang

## Exit test

Tilting the chassis past the threshold angle stops the drive motors within a defined time budget. Either bumper triggers a stop. The e-stop button stops the drive motors immediately. A simulated control-loop stall trips the watchdog and stops motion.
