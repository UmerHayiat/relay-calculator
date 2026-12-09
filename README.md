# Relay Calculator

Size the relay, wire, fuse and circuit for a DC accessory from load amps or watts, inrush type, duty cycle, mounting location and wire run length.

Free tool: [The Yield Grid](https://theyieldgrid.com/relay-calculator/)

## 1. Radiator fan: 15 A continuous, inductive motor, engine bay, 10 ft run

Rules from the tool: inrush = running current × 3.5 (inductive motor); relay requirement = (running × 1.25 continuous duty) / 0.80 engine-bay derating; relay = smallest standard tier meeting the requirement with rating × 2.5 ≥ inrush; wire drop limit 3% (critical loads); fuse = running × 1.25 rounded up.

- Inrush: 15 × 3.5 = 52.5 A.
- Relay requirement: (15 × 1.25) / 0.80 = 23.44 A → 30 A tier (30 × 2.5 = 75 ≥ 52.5 ✓). ISO Mini relay.
- Wire: round trip 20 ft. 8 AWG (r = 0.764 Ω/1000 ft): drop = 15 × (20 / 1000) × 0.764 = 0.23 V → 1.91% ✓ (10 AWG gives 3.04% — fails the 3% limit). Delivered: 11.77 V.
- Fuse: 15 × 1.25 = 18.75 A → 20 A.
- Coil draw: 12 V / 85 Ω = 141 mA.

Result: 30 A ISO Mini relay, 8 AWG wire, 20 A fuse, 0.23 V drop (1.91%).

## 2. LED light bar: 240 W, intermittent, cabin, 6 ft run

- Running current: 240 / 12 = 20 A.
- Inrush: 20 × 1.5 (LED) = 30 A.
- Relay requirement: (20 × 1.0) / 1.0 = 20 A → 20 A tier (20 × 2.5 = 50 ≥ 30 ✓). ISO Micro relay.
- Wire: round trip 12 ft. 10 AWG (r = 1.215 Ω/1000 ft): drop = 20 × (12 / 1000) × 1.215 = 0.29 V → 2.43% ✓ (12 AWG gives 3.86% — fails). Delivered: 11.71 V.
- Fuse: 20 × 1.25 = 25 A → 25 A.
- Coil draw: 141 mA.

Result: 20 A ISO Micro relay, 10 AWG wire, 25 A fuse, 0.29 V drop (2.43%).

## Try it

Run your own load, inrush type and wire run through the calculator for the exact figure.
