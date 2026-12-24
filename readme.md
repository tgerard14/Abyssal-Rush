# Abyssal-Rush

A zero-dependency, photorealistic WebGL/GLSL underwater on-rail submarine shooter built for the **CRKD ATOM+** dual-TMR controller (plus 2P local co-op and full keyboard/mouse fallback).

## Files in This Repository

* `index.html` — The complete self-contained game (HTML, CSS, WebGL 2/1 auto-probing engine, procedural textures, Web Audio SFX, and CRKD ATOM+ input engine).
* `README.md` — Project overview, controller pairing guide, and GitHub Pages hosting instructions.

## How to Host on GitHub Pages

No build step, server, or external assets are required.

1. Go to your **Abyssal-Rush** repository on GitHub.
2. Click **Add file → Upload files**.
3. Drag and drop `index.html` and `README.md` into the uploader, then click **Commit changes**.
4. Open **Settings → Pages** in the left sidebar.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
6. Wait about 30 seconds and open your live game at:
   `https://tgerard14.github.io/Abyssal-Rush/`

> **Tip:** If your GitHub Pages site only shows the text `Abyssal-Rush`, make sure `index.html` is uploaded directly to the root of the repository (not inside a subfolder) and that it is named all lowercase (`index.html`).

## CRKD ATOM+ Setup (Bluetooth)

1. **PC / Mac (Recommended — X-Input):** Power off the ATOM+, then hold **D-pad Up + Home** until the LED blinks **fast orange**. Pair **"Xbox Wireless Controller"** in Bluetooth settings.
2. **Switch Pro Mode:** Hold **Home** (fast white LED).
3. **Android:** Hold **D-pad Down + Home** (cyan LED).
4. Open the game over **HTTPS** (GitHub Pages works out of the box) and press any button on the ATOM+ to wake it up.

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