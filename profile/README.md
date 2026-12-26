# 🧭 GTA VI Port Launcher — Build Pins & Launch Order

### 🌴 Port Launcher | Dependencies, Profiles & Integrity | Windows PC (port build)

<p align="center">
  <strong>🧭 GTA VI PORT LAUNCHER 🧭</strong>
</p>

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="Download" width="420">
  </a>
</p>

<p align="center">
  <sub>Download count: 1 214+</sub>
</p>

<p align="center">
  <strong>Build Pins • Dependency Install • Launch Order • Mod Profiles</strong>
</p>

## 🔥 Overview

The port has no launcher of its own, so every session starts as a manual dance: check the build, install the runtime pieces, open the game, wait for the menu, inject, load the mod. Miss the order and the mod opens empty; keep an old build and half of it is broken. A launcher exists to make that sequence one button and to keep the sequence right.

The core of it is build management. A working build can be pinned so an update does not silently break the setup, and a rollback returns to the pin in one action. Dependencies are checked and installed from their official sources rather than bundled, so the launcher stays small and the runtime is current. Launch order is enforced by the launcher itself — game to the menu, injector after, mod last — and a profile stores which mods belong to a session at all.

What it does not do: fix the port. A pinned build still crashes for the reasons any build does, and the launcher cannot make a broken mod build work. It also will not touch an official install, since there is no official PC version to confuse it with. What it buys is a repeatable start instead of a remembered one.

## 🧩 Builds

- 🧩 **Build Pins** — A launchable build is pinned by version string and kept after an update drops, so the working setup survives a patch day. The pin is restored before every launch.
- ⏪ **One-Action Rollback** — A pin can be rolled back to over the newer files, with the file list shown first. Rollback refuses when a pin is incomplete.
- 🔍 **Integrity Check** — Games files are hashed against the pinned manifest, and a mismatch is named by path rather than summarised as "corrupt".

## 🚀 Launch

- 🚀 **Enforced Order** — The launcher waits for the main menu before starting the injector, then loads the selected mods. A failed step stops the chain instead of launching into an empty session.
- 📦 **Dependency Install** — Runtime pieces are checked on every start and installed from official installers when missing. Nothing is bundled in the archive.
- 🧾 **Session Log** — Every step, exit code and loaded mod is written with a timestamp, which is the first thing to open when a launch fails.

## 🗂️ Profiles

- 🗂️ **Mod Profiles** — Profiles group mods per session and per mode, so a photography run and a co-op run do not share a load order.
- 🔁 **Profile Lock** — A profile can be locked against edits, which stops a stray toggle from changing a setup that already works.
- 🧪 **Dry Run** — The sequence can be simulated without launching, listing every step and its expected result.

## 🧩 Compatibility & Information

- **Related technology:** Grand Theft Auto VI (Rockstar Games) on the unofficial PC port — no official launcher exists for this configuration
- **Platform:** Windows 10 / 11, x64 against port build 1.0.2.1
- **Category:** Launcher — builds, order, profiles
- **Release status:** Launcher build, port-build specific
- **Developer affiliation:** Unofficial — not affiliated with Rockstar Games or the port authors

## 🔗 Download

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="Download" width="420">
  </a>
</p>

gta vi port launcher, gta 6 port launcher, gta vi build pin, gta vi port rollback, gta vi mod order, gta vi dependency install, gta vi port profiles, gta vi launcher download

launch order automation, port integrity check, mod profile lock, dry run launch, session log, pinned build

gta vi port setup tool, gta 6 launcher windows, gta vi port stable build, gta vi port manager, gta vi mod profiles
