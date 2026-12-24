# ABYSSAL RUN

A zero-dependency, photorealistic WebGL/GLSL underwater on-rail submarine shooter built for the **CRKD ATOM+** dual-TMR controller (plus 2P local co-op and full keyboard/mouse fallback).

## Features

* **Custom WebGL Underwater Optics:** Beer-Lambert depth absorption across *Sunlit Kelp Shelf → Twilight Basalt Canyon → Abyssal Trench*, Snell's Window overhead refraction, animated caustics, volumetric god rays, bloom, chromatic aberration, and ACES tone mapping.
* **Living Ocean Ecosystem:** GPU-animated schooling sardine baitballs, reef fish, pulsating bioluminescent jellyfish, sea turtles, manta rays, and a distant humpback whale.
* **DSV-09 "NAUTILUS":** Twin rail cannons with recoil, multi-lock homing torpedo salvos, deflection barrel rolls, cavitation boost, and active 3D bathymetric sonar.
* **Built-in CRKD ATOM+ Pad Lab (`−` / `G`):** Live TMR stick visualizers, deadzone & aim sensitivity tuning, AB/XY swap for X-Input firmware, three presets, custom click-to-rebind mapping saved in `localStorage`, and dual-rumble testing.

## Repository Files

* `index.html` — Complete self-contained game (HTML, CSS, WebGL/GLSL shaders, procedural textures, Web Audio SFX, and CRKD ATOM+ input engine).
* `README.md` — Project overview, controller pairing guide, and GitHub Pages instructions.

## CRKD ATOM+ Setup (Bluetooth)

1. **PC / Mac (Recommended — X-Input):** Power off the ATOM+, then hold **D-pad Up + Home** until the LED blinks **fast orange**. Pair **"Xbox Wireless Controller"** in Bluetooth settings.
2. **Switch Pro Mode:** Hold **Home** (fast white LED).
3. **Android:** Hold **D-pad Down + Home** (cyan LED).
4. Open the game over **HTTPS** (GitHub Pages works out of the box) and press any button on the ATOM+ to wake it up.

> **Tip:** If AB/XY feel flipped on PC in X-Input mode, open the **Pad Lab** (`−` or `G`) and toggle **SWAP AB/XY**, or hold **D-pad Down + −** for 5 seconds on the controller itself.

### Default Mapping (`STAR FOX` Preset)

| Action | ATOM+ (Switch Labels) | ATOM+ (Xbox Labels) | Keyboard / Mouse |
| :--- | :--- | :--- | :--- |
| Pilot Sub | Left Stick / D-Pad | Left Stick / D-Pad | `WASD` / Arrows |
| Precision Aim | Right Stick | Right Stick | Mouse |
| Twin Rail Cannons | `ZR` (or `B`) | `RT` (or `A`) | `LMB` / `Space` / `Z` / `J` |
| Lock-On Torpedoes | `X` (or `R3`) | `Y` (or `RS`) | `RMB` / `C` / `K` |
| Barrel Roll Left / Right | `L` / `R` | `LB` / `RB` | `Q` / `E` (or double-tap `A`/`D`) |
| Cavitation Boost | `ZL` (or `A`) | `LT` (or `B`) | `Shift` |
| Active 3D Sonar | `Y` (or `L3`) | `X` (or `LS`) | `F` |
| Pause / Confirm | `+` | `Menu` | `P` / `Esc` |
| Open Pad Lab | `−` | `View` | `G` |

*(Two extra presets — **TWIN-STICK** and **COMFORT** — plus full click-to-rebind customization are available inside the Pad Lab.)*

## Hosting on GitHub Pages

This game requires no build step, server, or external assets.

### Option 1: Upload via GitHub Web UI

1. Create a new public repository on GitHub (for example, `abyssal-run`).
2. Click **Add file → Upload files**, drag in `index.html` and `README.md`, and click **Commit changes**.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **`main`** and **`/ (root)`**, then click **Save**.
5. Wait about 30 seconds and open your live HTTPS link:
   `https://<YOUR-USERNAME>.github.io/abyssal-run/`

### Option 2: Push via Git

~~~bash
mkdir abyssal-run && cd abyssal-run
# Place index.html and README.md inside this folder
git init
git branch -M main
git add index.html README.md
git commit -m "Initial release: Abyssal Run with CRKD ATOM+ support"
git remote add origin https://github.com/<YOUR-USERNAME>/abyssal-run.git
git push -u origin main
~~~