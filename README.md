# Communicate! (I-Intelligence)

**An adaptive, zero-cost AI communication agent designed for everyone—no expensive specialized hardware required.**

**I-Intelligence** stands for both **Intelligence** and **Individual**: rather than forcing people with speech or motor disabilities to adapt to rigid, $10,000+ hardware devices, the software adapts to whatever movement a person already has using a standard smartphone or tablet and a simple mount.

---

## Core Features

1. **Three Adaptive Input Modes**
   - **Touch & High-Contrast Core Grid:** Large, high-visibility yellow and white tiles on a pure black background (`YES`, `NO`, `HELP / PAIN`, `WATER / THIRSTY`, `ADJUST POSITION`, `TIRED / REST`) paired with quick context modifiers (`Cold`, `Hot`, `Head`, `Bathroom`, `Please`, `Thank You`, `More`, `Family`).
   - **Front-Camera Micro-Movement & Auto-Scan:** On-device camera tracking detects subtle repeatable movements (eyebrow raises, slow blinks, slight head tilts) alongside a **30-Second Calibration Wizard**, adjustable scan speeds, and single-switch / Bluetooth keyboard triggers.
   - **Forgiving Touch & Bluetooth Pad:** Smooths shaky strokes from fingers, styluses, or inexpensive Bluetooth trackpads/drawing tablets and supports simple directional swipe shortcuts.

2. **I-Intelligence Sentence Expansion & Fatigue Assist**
   - Expands minimal 1- or 2-tap selections (such as `WATER` + `Cold`) into complete, natural spoken sentences (*"Could I please have a glass of cold water?"*) using the device's built-in offline speech engine.
   - **Fatigue Assist** enlarges hit targets, slows auto-scan pacing, and lowers movement thresholds as energy levels dip throughout the day.

3. **100% Offline-First Progressive Web App (PWA)**
   - Runs in any modern mobile browser and installs directly to the home screen with zero app-store lock-in, subscriptions, or paywalls.
   - All camera frame processing stays strictly on the user's device for privacy and zero latency.

---

## Quick 5-Minute Deployment (Free HTTPS Hosting)

Mobile browsers require HTTPS before granting front-camera access. You can host this entire repository free from a phone or computer:

1. Create a new **Public** repository named `communicate-i-intelligence` on **GitHub** or **Codeberg**.
2. When creating the repository, select **GNU General Public License v3.0** in the **Add a license** menu so the project remains free and open-source forever.
3. Upload `index.html`, `manifest.json`, `sw.js`, `README.md`, and `CONTRIBUTING.md` to the main branch.
4. Open **Settings -> Pages**, choose the `main` branch as the source, and save. Your live HTTPS app link will be ready in under a minute.

---

## License

`SPDX-License-Identifier: GPL-3.0-or-later`

This project is free, open-source software released under the **GNU General Public License v3.0 (or later)**. Anyone is free to use, study, share, and improve it, provided all derivative versions remain free and open-source under the same terms.