# Super Galaxy Squadron EX Turbo — Local Co-op Mod

A local 2-player co-op mod for **[Super Galaxy Squadron EX Turbo](https://store.steampowered.com/app/345860/Super_Galaxy_Squadron_EX_Turbo)**, by **Synset** and published by **[New Blood Interactive](https://store.steampowered.com/publisher/NewBlood)**.

## Why

It's a really fun shmup, and my friend enjoys this too. Since the original game is single-player only, I decided to mod it and add local 2-player co-op so we can play together.

## Gameplay Demo

<div align="center">

https://github.com/user-attachments/assets/701f3fcb-7e49-47fd-9538-c7873d34da55

</div>

## What This Mod Adds

- **1P / 2P Switch:** Turn co-op on or off on the Title or Ship Select screen (`Tab` or Player 2 `Start`). When set to `1P SOLO`, the game works just like the original.
- **Ship Select for Two Players:** P1 picks a ship first, then P2 picks a ship (both players can pick the same ship too).
- **Separate Controls:** P1 and P2 each have their own controls. Using a second controller for P2 is recommended, and a second keyboard layout (`WASD` + `F/G/H`) also works.
- **Separate Stats & Meters:** Each player has their own health (HP), Hyper meter, Focus meter, score, combo, and ship stats. Slow-motion Focus works for both players.
- **Revive System (3s / 5s / 10s / OFF):** On the Title or Ship Select screen, press `R` (or `RB`) to choose how long it takes for a downed player to come back (`3s`, `5s`, or `10s`). They respawn next to their partner with 2 seconds of invincibility. If you set Revive to `OFF`, both players lose when either one dies.
- **Clean Co-op HUD:** P1's HUD stays in its normal place. P2 gets a matching panel on the far right with Score, Combo, HP, Hyper, Focus, and Revive timer.
- **Co-op Results Screen:** Shows P1 and P2 side by side (Score, Best Combo, Deaths), the Team Total, and an `*MVP*` tag for the higher score.
- **Smart Enemy Targeting:** Enemies, bosses, and item drops target the closest player.
- **Both Players Can Pause:** Both P1 and P2 can open the pause menu, move through it, resume, or quit to the main menu.
- **Steam-Safe:** Steam leaderboards and achievements are turned off while `2P CO-OP` is active so modded scores are never uploaded.

## Controls

> **Note:** Using **Gamepad 2** for P2 is recommended because it uses the exact same controller buttons shown on screen for P1. You can still use `WASD` + `F/G/H` on the keyboard if needed.

| Action | P1 (Keyboard) | P1 (Gamepad 1) | P2 (Gamepad 2 — Recommended) | P2 (Keyboard Backup) |
|---|---|---|---|---|
| **Move** | Arrow Keys | Left Stick / D-Pad | Left Stick / D-Pad | `W A S D` |
| **Fire** | `Z` | Face Buttons (A/B/X/Y) | Face Buttons (A/B/X/Y) | `F` |
| **Focus (Slow-Mo)** | `X` | `LB` / `LT` | `LB` / `LT` | `G` |
| **Hyper** | `Space` / `C` | `RB` / `RT` | `RB` / `RT` | `H` |
| **Pause** | `Shift` / `Esc` | `Start` | `Start` | — |
| **Switch 1P / 2P** | `Tab` (Title / Select) | — | `Start` / `A` (Title) | `Tab` |
| **Revive Timer / OFF** | `R` (Title / Select) | `RB` (Title / Select) | `RB` (Title / Select) | `R` |

## How to Install (For Players)

> **You need:** A legal Steam copy of *[Super Galaxy Squadron EX Turbo](https://store.steampowered.com/app/345860/Super_Galaxy_Squadron_EX_Turbo)* on Windows.

1. Download the latest release ZIP (`SGS_EX_Coop_v1.0.zip`) from the Releases page and unzip it anywhere.
2. Run `Install_Coop_Mod.bat`.
3. When it asks, select your `Super Galaxy Squadron` folder (the one with `Super Galaxy Squadron EX.exe`).
   - The installer creates a separate folder called `SGS_EX_Coop\` and patches a copy of `data.win` using `xdelta3`. Your original Steam files are **not changed**.
4. Make sure Steam is open, then run **`SGS_EX_Coop\Super Galaxy Squadron EX Turbo.exe`** directly.
   - Do **not** launch through `Super Galaxy Squadron EX.exe`, because Steam's launcher unpacks a fresh unmodded copy every time.

#### How to Uninstall
Just delete the `SGS_EX_Coop\` folder.

## Bugs & Requests

If you find any bugs, crashes, or have an idea for a feature, feel free to open an issue.

## Credits

- **Original Game:** [Super Galaxy Squadron EX Turbo](https://store.steampowered.com/app/345860/Super_Galaxy_Squadron_EX_Turbo) by **Synset**, published by **[New Blood Interactive](https://store.steampowered.com/publisher/NewBlood)**.
- **Modding & Patching Tools:** The mod was made with [UndertaleModTool](https://github.com/UnderminersTeam/UndertaleModTool) and is installed with [xdelta](https://github.com/jmacd/xdelta). `xdelta3.exe` is included in the release ZIP under its own license.

## License

The documentation and other original files in this repository are released under the **MIT License**.

> **Note:** This is an unofficial fan mod and is not affiliated with or endorsed by **Synset** or **New Blood Interactive**. It is shared as an `xdelta` patch that contains only the changes and needs your own copy of the game to work. No game files are included. All original game assets, characters, music, and code belong to **Synset** and **New Blood Interactive**, and the MIT License does not cover them.
