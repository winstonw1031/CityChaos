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
- **LAX airport** southwest of downtown, laid out like the real one: 4 runways (6L/24R, 6R/24L, 7L/25R, 7R/25L), Terminals 1–8 around the horseshoe, Tom Bradley International, the Theme Building, the control tower, the glowing Gateway pylons and the LAX letters on Century Blvd, parked airliners and planes taking off. Drive there down Sepulveda/Century Blvd or take the $200 taxi from the M menu
- **Fighter jets**: step on the green ring at the LAX Jet Hangar and press E for a free jet. W/S throttle, Space afterburner, the mouse steers, pull up past 150 km/h to take off; left click = cannon, right click or Q = homing missiles (lock on to police helicopters, cop cars, SWAT and other players), F = eject with a parachute. Other online players see your jet and can shoot it down
- **Alliances** (M menu): allies can't hurt each other
- **Other real players show as blue dots** on the map (allies green) with blue name tags
- **Living streets**: 84 pedestrians who chat in pairs, take phone calls, sit on benches, wait at bus stops and go shopping; **witnesses** who see a crime call 911
- **Smarter police**: they only know where you are when they see you — flashing stars and a search circle on the map; escape the circle unseen to lose them; roadblocks at 3+ stars, flanking police cars, a police helicopter that searches with a spotlight
- **Weather**: clear, cloudy, rain and thunderstorms (same weather for every online player), wet shiny slippery roads, lightning and thunder, glowing street lights at night
- **Anti-cheat**: the server checks every save — money can only grow at a realistic rate, the helicopter must be paid for, and damage is capped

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
| **In a jet** | W/S throttle · Space afterburner · mouse steer · A/D roll · click cannon · right click / Q missile · F eject |
| Esc | Help panel |

## Credits
- Face scan: Lee Perry-Smith (Infinite Realities), CC BY 3.0
- Characters and animations: three.js examples (Mixamo, Ready Player Me)
- Street people: [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox) (MIT, see `people/LICENSE-Rocketbox.txt`), converted to GLB with their own idle, talking and phone motion capture
- Online play: Firebase (accounts, live world, saves) + PeerJS fallback

`database.rules.json` holds the Firebase security rules (players can only change their own save).
