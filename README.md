# ASCENSION – Power Unleashed

An original anime-inspired 3D power-progression game prototype built with **Godot 4**. It is inspired by the broad idea of training, powering up, transformations and arena combat, but uses an original title and simple original prototype visuals.

## Current prototype features

- 3D training arena and original placeholder hero/training bot
- Power level, XP, levels and Ki energy
- Training button that increases power and XP
- Energy blast combat against a training bot
- Level-gated awakening form with a different aura and stronger blasts
- Ki regeneration
- Android export preset and GitHub Actions workflow

## Controls

The prototype currently uses on-screen buttons for the core loop. The player can also be moved with the keyboard arrow keys when running on desktop.

## Run in Godot

1. Install **Godot 4.3 or newer**.
2. Download or clone this repository.
3. Open Godot Project Manager and choose **Import**.
4. Select this folder's `project.godot`.
5. Press **F6** or **F5** to run.

## Build an APK with GitHub

1. Create a new empty GitHub repository.
2. Upload the contents of this project folder to the repository root (not the ZIP itself).
3. Ensure the workflow exists at `.github/workflows/build-android.yml`.
4. Open the repository's **Actions** tab.
5. Select **Build Android APK** and press **Run workflow** (or push to `main`).
6. When the workflow finishes, open its run and download the `Ascension-Android-APK` artifact.
7. Extract the artifact ZIP to get `Ascension.apk`.

### Android export note

The workflow uses the Godot CI container and the Android export preset in `export_presets.cfg`. If the export reports that Android SDK or export templates are missing, check the container's Godot/Android toolchain version and configure Android export templates for the same Godot version. The APK produced by this workflow is a debug build for testing, not a Play Store release.

## Project structure

```text
.
├── project.godot
├── export_presets.cfg
├── scenes/
│   └── Main.tscn
├── scripts/
│   ├── main.gd
│   └── player.gd
└── .github/
    └── workflows/
        └── build-android.yml
```

## Next development milestones

- Add proper touch joystick and camera controls
- Add 3D character models, animation, and sound effects
- Add multiple training zones, quests, enemies and bosses
- Add save/load progression
- Add skill tree, unlockable abilities and balanced transformation tiers
- Add optimized mobile settings and device testing

## Originality

This is a starter prototype, not a copy of Burst to Power. Do not use another game's characters, logos, models, music, UI artwork or other protected assets.
