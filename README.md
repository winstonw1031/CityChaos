# City Chaos

A GTA-style open-world browser game set in downtown Los Angeles, built with three.js in a single HTML file.

## Play
Download `city-chaos.html` and open it in Chrome or Edge (internet needed — it loads three.js and the character models when it starts).

## Features
- Downtown LA street grid (Figueroa, Grand, Broadway, Wilshire, 7th…), freeway ring, landmarks, shops, hotels and banks with interiors full of staff, bosses and customers
- GTA 5-style controls with always-on shift lock (Esc = help panel / controls list)
- Traffic with many car models, hold **F** to carjack, shoot or scare drivers
- Car dealerships — buy cars or fist-fight the owner for a free one
- Ammu-Nation gun shop (**M** menu), weapon wheel (**Tab**), grenades, wanted levels
- **Online bank heists**: every 3 minutes a robbery server opens (**J** to join). Everyone meets at the same bank, charges in, dodges lasers, drills the vault and splits the cash. AI crew fills empty spots.
- Realistic people with a 3D-scanned face, seated drivers in cars, natural voices and street conversations
- **Online accounts** (username + password) with cloud saves: cash, guns, ammo, cars, helicopter and stats
- **Everyone online, always** — no account needed: press START and you join the shared world as a guest. See and fight every other real player; kills pay $250
- **Helicopters**: buy one for $20,000 in the M menu, fly it (Space/Shift up/down) with a nose gun; other players press F to request a ride, and riders get a rocket launcher
- **Alliances** (M menu): allies can't hurt each other

## Controls
| Key | Action |
|---|---|
| WASD / mouse | Move / look |
| Shift | Sprint |
| Space | Jump / handbrake |
| Left click / right click | Shoot / aim |
| F (hold) | Enter vehicle / carjack |
| E | Use (doors, registers, vault, cash) |
| R | Reload |
| Tab (hold) | Weapon wheel |
| M | Interaction menu & gun shop |
| G | Throw grenade |
| Q / Ctrl | Cover / stealth |
| V / C | Camera view / look behind |
| J / N | Join / skip a bank heist |
| Y / U | Accept / decline ride & alliance requests |
| Esc | Help panel |

## Credits
- Face scan: Lee Perry-Smith (Infinite Realities), CC BY 3.0
- Characters and animations: three.js examples (Mixamo, Ready Player Me)
- Online play: Firebase (accounts, live world, saves) + PeerJS fallback

`database.rules.json` holds the Firebase security rules (players can only change their own save).
