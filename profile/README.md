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
  <strong>Build Pins • Dependency Install • Launch Order • Mod Profiles</strong>
</p>

## 🔥 Overview

The port has no launcher of its own, so every session begins as a manual dance: check the build string, install the runtime pieces, open the game, wait for the menu, inject, load a mod. Get the order wrong and the mod opens to an empty menu; leave the old build in place and half the setup is broken anyway. A launcher exists to compress that sequence into one press and to keep it identical every time.

Build management is the core of it. A working build can be pinned by version string, so an update cannot silently change the ground under a setup that already works, and a rollback restores the pin over newer files with the list shown first. Dependencies are checked on every start and installed from their official installers rather than bundled, which keeps the archive small and the runtime current. The launch order is enforced by the launcher itself — game to the main menu, injector after it, mods last — and a failed step halts the chain instead of dropping you into a half-loaded session.

Profiles are what make it reusable. A photography run and a co-op run want different mods, and a profile keeps them apart with their own order and a lock against accidental edits. What the launcher cannot do is fix the port: a pinned build still crashes for the reasons any build does, and a broken mod is still broken. What it buys is a repeatable start rather than a remembered one.

## 🧩 Builds

- 🧩 **Build Pins** — A launchable build is pinned by its version string and kept after an update lands, so Thursday does not cost the setup. The pin is reapplied before each launch and shown in the title bar.
- ⏪ **One-Action Rollback** — A pin can be restored over newer files in a single action, with the changed paths listed for confirmation first. Rollback refuses if any file in the pin is missing.
- 🔍 **Integrity Check** — Game files are hashed against the pinned manifest and a mismatch is reported per path, name first, instead of a generic "corrupt install".

## 🚀 Launch

- 🚀 **Enforced Sequence** — The launcher holds each step until the previous one completes: menu reached, injector started, mods loaded. A failed step stops everything and opens the log at the failing line.
- 📦 **Dependency Install** — Runtimes are verified at start and installed from official sources when missing, with the download shown. Nothing is repackaged inside the archive.
- 🧾 **Session Log** — Every step, exit code and loaded module is timestamped into one file. It is the first thing to open when a launch dies and the first thing to send with a bug report.

## 🗂️ Profiles

- 🗂️ **Mod Profiles** — Profiles hold their own mod list and order, so a screenshot session does not drag a co-op loadout along with it.
- 🔁 **Profile Lock** — A profile can be locked read-only, which stops a stray toggle from editing a setup that already runs.
- 🧪 **Dry Run** — The full sequence can be simulated without launching, listing each step and the result it expects, which is how a new profile is validated.

## 🧩 Compatibility & Information

- **Related technology:** Grand Theft Auto VI (Rockstar Games) on the unofficial PC port — no official launcher exists for this configuration
- **Platform:** Windows 10 / 11, x64 against port build 1.0.2.1
- **Category:** Launcher — builds, sequence, profiles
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
