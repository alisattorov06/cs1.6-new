<h1 align="center">Counter-Strike 1.6 · CS2 Physics</h1>

<p align="center">
  <em>The 2003 game. The 2023 bullets.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/release-1.6.3-111111?style=flat-square" alt="Release 1.6.3">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-111111?style=flat-square" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/Linux-amd64%20.deb-111111?style=flat-square" alt="Linux amd64 .deb">
  <img src="https://img.shields.io/badge/Wine-not%20needed-111111?style=flat-square" alt="Wine not needed">
</p>

<p align="center">
  <img src="assets/menu.jpg" width="880" alt="Main menu: two soldiers on a dark blue and amber background, four text items">
</p>

<p align="center">
  <strong>CS2 damage &middot; CS2 movement &middot; smarter bots &middot; new menu</strong><br>
  <sub>One installer for Windows, one for Linux. <a href="README.uz.md">O'zbekcha</a></sub>
</p>

<p align="center">
  <a href="https://github.com/alisattorov06/cs1.6-new/releases/download/v1.6.3/counter-strike-cs2_1.6.3_windows_setup.exe"><img src="assets/download-windows.svg" width="320" alt="Download for Windows"></a>
  <a href="https://github.com/alisattorov06/cs1.6-new/releases/download/v1.6.3/counter-strike-cs2_1.6.3_amd64.deb"><img src="assets/download-linux.svg" width="320" alt="Download for Linux"></a>
</p>

---

You know every corner of `de_dust2`. Your hands know CS2. This build puts the two together: old maps, new numbers.

## Install

Take the file for your system from the buttons above or from [Releases](https://github.com/alisattorov06/cs1.6-new/releases).

**Windows 10 / 11:** run `counter-strike-cs2_1.6.3_windows_setup.exe`. No administrator rights needed. The installer is not signed, so SmartScreen may warn: choose *More info → Run anyway*.

**Ubuntu / Debian (amd64):**

```bash
sudo apt install ./counter-strike-cs2_1.6.3_amd64.deb
```

Then open **Counter-Strike 1.6 (CS2)** from the applications menu. Compare your download with [`SHA256SUMS`](SHA256SUMS) if you want to be sure.

## Numbers

Bots fired, the game logged every hit, and a script compared each one with CS2's own weapon data.

| Check | Windows | Linux |
|---|---|---|
| Single-bullet hits compared | 164 | 275 |
| Match CS2 within 1 HP | 164 | 264 |
| Weaker because the bullet crossed a wall | – | 10 |
| Not usable (one shot hit two players) | – | 1 |
| Jump height (CS2: 57 units) | 54.2 | 57.0 |

On Linux the Scout never landed a hit in the test, so its damage is not confirmed there.

## What changed

<p align="center">
  <img src="assets/inferno.jpg" width="880" alt="de_inferno: an M4A1 firing, the tracer leaves the barrel and goes to the crosshair">
</p>

- **Damage:** base damage, falloff with distance, headshots and armor for 24 guns.
- **Movement:** acceleration, friction, jump and running speed per weapon. A hit slows you down.
- **Tracers:** they leave the barrel and go where the bullet goes, also while you run.
- **Bots:** they jump over obstacles and learn new maps on their own.
- **Menu:** new background, clean text, no clutter.
- **Starting money:** set it in *New game*, the default is $16000.

## Snipers

<p align="center">
  <img src="assets/awp.jpg" width="436" alt="AWP without the scope, a green crosshair in the middle">
  <img src="assets/scope.jpg" width="436" alt="The same AWP through the scope">
</p>

On Linux, sniper rifles have a crosshair without the scope. On Windows, the AWP and the Scout show a centre dot instead. Unscoped shots still spread.

## Maps

<p align="center">
  <img src="assets/dust2.jpg" width="436" alt="de_dust2 with an AK-47">
  <img src="assets/nuke.jpg" width="436" alt="de_nuke with an M4A1">
</p>

29 maps, all with bot navigation. Screenshots are from the Linux version.

## Windows and Linux

| | Windows | Linux |
|---|---|---|
| Engine | original | Xash3D FWGS, native 64-bit |
| CS2 physics | game DLL + AMX Mod X plugin | built into the game |
| AMX Mod X plugins | yes | no |
| Your settings | game folder | `~/.local/share/counter-strike-cs2` |

## FAQ

**Does it need Wine?**
No. The Linux version is a normal Linux program.

**I set the starting money and still see $800.**
On Windows that is the amount before you pick a team. It changes when the round starts.

**How do I remove it?**
Windows: *Settings → Apps*. Linux: `sudo apt remove counter-strike-cs2`.

## Rights

Counter-Strike, its maps, models and sounds belong to Valve. The installers contain them, so this repository is **private and for personal use only**. Do not make it public and do not pass the installers on.

The Linux version is built on [Xash3D FWGS](https://github.com/FWGS/xash3d-fwgs), [cs16-client](https://github.com/Velaron/cs16-client) and [ReGameDLL_CS](https://github.com/Vladislav4KZ/ReGameDLL_CS). Not affiliated with Valve.
