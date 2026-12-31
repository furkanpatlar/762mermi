# 762mermi · 7.62mm Sniper Oyunu

Browser-based sniper game. No install. Three.js (r128, CDN) + Web Audio API.

## Concept
Protect civilians, eliminate zombies. 10 campaign chapters (B1-B10) plus endless mode (B11+). 6 roguelite upgrade cards (max level 2).

## Modes
- B1-B10 campaign: classic, escort, crossroad, explosive, boss.
- B11+ endless mode.

## Controls
- Hold: scope (zoom) + drag to aim.
- ~0.4s steady: FOCUS ring fills, sway drops.
- Release: fire.
- Right click or drag to CANCEL zone: close without firing.

## Run (Live Server)
1. VS Code + Live Server: right-click index.html -> Open with Live Server.
2. Or serve D:\762mermi with any static server.

## Live link
https://furkanpatlar.github.io/762mermi/

## localStorage
Keys: 762mermi_best_chapter, 762mermi_best_score, 762mermi_achievements, 762mermi_upgrades, 762mermi_muted, 762mermi_firstShotDone, lang.

## Credits
License.txt: "Ultimate Platformer Pack by @Quaternius" — CC0 1.0 Universal (Public Domain Dedication). Commercial use allowed, modification allowed, attribution not required but credited here.

## Asset kit
The raw "Zombie Apocalypse Kit - March 2024/" asset kit is NOT included in the distribution; only the built index.html is shipped.

## itch.io HTML5 ZIP
Include only index.html (and optional README.md); exclude "Zombie Apocalypse Kit - March 2024/", "assets/", .git. PowerShell: Compress-Archive -Path index.html,README.md -DestinationPath 762mermi-itch.zip -Force