<p align="center">
  <img src="assets/salty_dart_mk1_banner.png" alt="Salty Dart Mk1 — Code Name Hot Tamale" width="760">
</p>

# Salty Dart Mk1

Open-source 3D-printed model rocket airframe designed in **[SolidCraft](https://solidcraft.io)** — a free, open-source parametric CAD app written in Rust.

> **[Launch Interactive 3D Viewer](https://thesaltyengineer.github.io/salty-dart-mk1/)** — Inspect every `.sc` file directly in your browser (orbit, part tree, exploded view, wireframe, X-ray, and dimensions) with zero `.stl` duplicates.

---

## Why Strictly `.sc` Files?

This repository intentionally contains **only native SolidCraft (`.sc`) source files** — no dead STL exports. With `.sc` files, anyone can open the full parametric feature tree in [SolidCraft](https://solidcraft.io), tweak tolerances or dimensions for their own printer/motor, and export STL/3MF/STEP on demand.

The bundled web viewer reads the `.sc` archive format directly in the browser (and lets you drag-and-drop your own `.sc` files to preview them in 3D).

---

## Parts Catalog

| Part | SolidCraft File | Description | Interactive 3D |
|---|---|---|---|
| **Full Rocket Assembly** | [`models/rocket_assembly.sc`](models/rocket_assembly.sc) | Complete 6-part airframe stack | [View in 3D](https://thesaltyengineer.github.io/salty-dart-mk1/?model=rocket_assembly) |
| **Nose Cone** | [`models/nose_cone.sc`](models/nose_cone.sc) | Two-piece nose cone (base + tip) with avionics bay | [View in 3D](https://thesaltyengineer.github.io/salty-dart-mk1/?model=nose_cone) |
| **Body Tube** | [`models/body_tube.sc`](models/body_tube.sc) | 37.7 mm OD × 36.0 mm ID × 420 mm airframe tube | [View in 3D](https://thesaltyengineer.github.io/salty-dart-mk1/?model=body_tube) |
| **Fin Can** | [`models/fin_can.sc`](models/fin_can.sc) | Integrated fin can & motor shroud | [View in 3D](https://thesaltyengineer.github.io/salty-dart-mk1/?model=fin_can) |
| **Motor Case** | [`models/motor_case.sc`](models/motor_case.sc) | 24 mm D/E-class slotted motor retainer | [View in 3D](https://thesaltyengineer.github.io/salty-dart-mk1/?model=motor_case) |
| **Flight Computer Mount** | [`models/flight_computer_mount.sc`](models/flight_computer_mount.sc) | Avionics sled for Lawn Dart OS | [View in 3D](https://thesaltyengineer.github.io/salty-dart-mk1/?model=flight_computer_mount) |
| **Fly-Away Rail Guide** | [`models/fly_away_rail_guide.sc`](models/fly_away_rail_guide.sc) | Two-half clam-shell launch guide | [View in 3D](https://thesaltyengineer.github.io/salty-dart-mk1/?model=fly_away_rail_guide) |

---

## Companion Avionics

Pair this airframe with **[Lawn Dart OS](https://github.com/TheSaltyEngineer/lawn-dart-os)** — the open-source flight computer firmware, 915 MHz LoRa ground receiver, and real-time mission-control dashboard designed for the `flight_computer_mount.sc` bay.

## Opening & Editing

1. Download or launch **[SolidCraft](https://solidcraft.io)** (macOS, Windows, Linux, or Web).
2. Open any `.sc` file from [`models/`](models/) to inspect or modify sketches, extrusions, and assemblies.
3. Export directly to `.3mf` or `.stl` from SolidCraft when you're ready to slice and print.

## License

MIT License — see [LICENSE](LICENSE).
