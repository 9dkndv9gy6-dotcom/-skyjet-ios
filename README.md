# Sky Jet Petakilan (iOS)

**Sky Jet Petakilan** is an open-source 3D tactical jet combat and flight simulation game for iOS. Built for lightweight mobile performance, it combines arcade accessibility with optional **War Thunder–style energy flight physics**, carrier operations, radar/missile combat, and multiple game modes.

---

## Features

### Game Modes
* **Dogfight 30:** Fast-paced 5v5 aerial combat—first team to 30 kills wins.
* **Attack / Defense:** 5v5 tactical carrier battles—destroy the enemy aircraft carrier while protecting your own.
* **PvE:** Solo wave survival in the desert—shoot down 5 enemy aircraft per wave up to Wave 10.
* **Free Flight:** Sandbox flying with zero enemies, selectable aircraft, custom time of day (`00:00 – 23:00`), mountains, forests, and a real-scale international airport.

### Flight & Combat Mechanics
* **Realistic Energy Mode (Toggleable):** Hard turns bleed speed, turn rates peak at corner speed, thin air at high altitude reduces thrust/control, and stall speed increases with altitude.
* **Controls:** Aim-to-fly drag targeting or manual stick/button flight controls, cockpit view, air brake, landing gear, and carrier repair/rearm zones.
* **Weapons & Avionics:** 6km radar, HUD lock-on indicator, flares, cannon (`GUN 500`), and multi-range missiles (**AIM-9X**, **AIM-7**, **AIM-260**).
* **Playable Aircraft & Liveries:** Includes **Su-57M**, **Su-27 Blue**, **MiG-29UB (Mongolia)**, **Rafale M**, **F-35C**, **F-22**, **F-15E**, and **ADF-02 Morgan**, plus cosmetic appearance skins.
* **Graphics & Performance Settings:** Adjustable cloud density, smoke/missile trail saver mode, real-time shadows, bloom/color effects, and an FPS counter.

---

## Building & Installation (iOS)

This repository includes a GitHub Actions workflow (`.github/workflows/build-ipa.yml`) to generate unsigned `.ipa` builds automatically without requiring a local Mac.

### Option 1: Download from GitHub Actions
1. Go to the **Actions** tab in this repository.
2. Open the latest successful **Build Unsigned IPA** / **Build IPA** workflow run.
3. Download the `.ipa` artifact from the **Artifacts** section.
4. Sideload the `.ipa` onto your iOS device using **AltStore**, **SideStore**, or **Sideloadly**.

### Option 2: Trigger a Manual Build
1. Fork or clone this repository.
2. Navigate to **Actions → Build IPA**.
3. Click **Run workflow** on the `main` branch.

---

## Contributing

Contributions are welcome—whether it's tuning flight physics, adding new aircraft liveries, improving AI behavior, or optimizing mobile FPS.

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes (`git commit -m "Add your feature"`).
4. Push to your branch (`git push origin feature/your-feature`) and open a Pull Request.

---

## Credits & License

* **Original Game:** Made by **NVM**
* **iOS Port & Modifications:** Modified by **UNUU** (`9dkndv9gy6-dotcom`)
* **License:** Add your chosen open-source license (e.g., `MIT` or `GPL-3.0`) in a `LICENSE` file at the root of the repo.
