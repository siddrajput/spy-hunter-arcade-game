# Spy Hunter — Interceptor Protocol

A single-file HTML5 arcade vehicular-combat game inspired by the 1983 arcade
classic *Spy Hunter*, rebuilt with Three.js in a modern 2.5D style.

The G-6155 Interceptor is a silver-white supercar that transforms into an
armed hydrofoil speedboat: race the golden-hour highway, launch through the
boathouse onto the river, dock with the red-and-white Weapons Van / Supply
Barge for oil slicks, smoke screens and heat-seeking missiles, and take down
Road Lords, Switchblades, Enforcers and the Mad Bomber helicopter — without
hitting the civilians.

## Play

Open `index.html` in any modern browser (desktop or phone). The file is fully
self-contained — Three.js is bundled inline, so it works offline and even
when opened directly from a phone's file storage. No server, no build step.

## Controls

- **WASD / Arrow keys** — steer, accelerate, brake
- **Space** — machine guns
- **Shift / E / Enter** — special weapon
- **P** — pause
- **Touch** — on-screen steer, gas, brake, FIRE and SPEC buttons on phones

Audio is 100% procedural Web Audio (engine, weapons, explosions, and a
synth bassline soundtrack) — no audio files. High score is kept in
localStorage.
