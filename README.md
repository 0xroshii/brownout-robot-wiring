# Brownout - Robot Wiring

**Play Live:** https://0xroshii.github.io/brownout-robot-wiring/

Robot power-electronics and wiring puzzle game - build power circuits with batteries, fuses, wire gauges, drivers, and regulators, then test on a live scope.

## Highlights
- Wire batteries, fuses, wire gauges, motor drivers, regulators, and resistors onto a PCB
- Watch the robot run a test course with a live battery voltage, logic voltage, and motor current scope
- Experience real hardware failure modes: brownout resets, blown fuses, melted wire, and cooked drivers
- Single-file zero-dependency browser game

## Run Locally
Single self-contained HTML browser game — no build step or backend required.

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser (or open `index.html` directly).

## License
[MIT License](LICENSE)
