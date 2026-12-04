# Bike light controller

Adafruit KB2040 (RP2040, arduino-pico core) running a bike's headlight, rear brake/turn lamp, HUD turn LEDs and battery bar off an M12 12V pack.

## Commands
- Build (kb2040 is the default env): `~/.platformio/penv/Scripts/pio.exe run`
- Upload: `pio run -t upload`
- Logic tests (host, Unity): `pio test -e native`
- Serial monitor (115200): `pio device monitor`, prints vbat/brake/turn/head/bright/strobe once a second
- Schematic SVGs: `python docs/schematic/schematic.py` (schemdraw)

## Layout
- `lib/BikeLogic/BikeLogic.h`: all behaviour as pure, Arduino-free logic. Every tunable (timings, duty levels, battery thresholds) is a constant at its top.
- `src/main.cpp`: pins, debouncing, ADC, PWM and EEPROM only. Keep logic out of it so it stays testable.
- `test/test_logic/test_main.cpp`: Unity tests for BikeLogic. Add a test with every behaviour change.
- `docs/wiring-diagram.html`: block diagram, pin table and design notes. `docs/datasheets/`: part datasheets.

## Hardware facts the code relies on
- Inputs use internal pull-ups and are active-LOW, with no external pull-ups or caps; firmware debounces at 20ms.
- The brake levers are NC to GND, so HIGH = squeezed, and a broken wire reads as braking.
- Headlight: low-side IRLB3813 on GP0, PWM at 1kHz with `PWM_RANGE` 1000. Bench-tested: 25kHz left the slow-switching FET half-on (MED drew more than HIGH, FET heated); 200, 300, 500 and 750Hz buzzed on LOW or MED. The lamp's input cap stretches every pulse, so duty-to-brightness shifts with frequency: retune `DUTY_*` if it changes.
- The rear lamp outputs (GP29 brake, GP28/GP27 turns, GP18 tail) drive TLP241A photorelays. These switch on/off only, never PWM (up to 5ms to switch).
  - The lamp flashes its own turn signal, so hold turn outputs steady.
  - The tail (runner) is on in every mode except a daytime strobe; the brake output flashes with any strobe, and real braking always overrides with solid on.
  - The lamp takes ~200ms to light its brake and misses short pulses, so in daytime strobes the brake output starts `REAR_LEAD_MS` early and holds `REAR_FLASH_MS` (single) or `REAR_DOUBLE_MS` (double flash: the lamp plays its own double flash). Bench-tuned by eye.
- The HUD LEDs (GP4/GP5 turns, GP6/7/8/9 battery bar) are PWM-dimmed at night via `hudDuty`.
- RP2040 PWM pins share hardware in pairs (GPn and GPn+16 drive the same output, e.g. GP2/GP18, GP10/GP26). Before moving a PWM output (headlight, HUD LEDs), check its partner is unused or an input.
- VSENSE (A0/GP26) has no filter cap; average many ADC reads. Calibrate with `VBAT_CAL`.
- The low-voltage cutoff latches until a power cycle. On the bench, jumper A0 (VSENSE) to 3V3 and GP2/GP3 to GND, or it trips.

## Conventions
- Prefer firmware over extra parts, and through-hole, hand-solderable parts (perfboard build).
