# City Chaos

A GTA-style open-world browser game set in downtown Los Angeles, built with three.js in a single HTML file.

## Play
**Online: https://citychaos.shifu.studio** — always the newest version of this repo (it updates about two minutes after a push to `main`).
On that site, pressing START first asks how long you want to play (5–30 minutes, 15 by default; each account can play up to 30 minutes a day), and the first visit asks your age: players under 13 play offline only, without an account.

**Offline copy:** download `city-chaos.html` and open it in Chrome or Edge (internet is still needed — it loads three.js and the character models when it starts). A file on its own has no `people/` folder next to it, and browsers don't let a local file load other files anyway, so it uses the simpler built-in people instead of the realistic street people, drawn textures instead of the photo ones, and a lobby without pictures. To get everything offline, download the whole repo and serve the folder with any small web server.

**Content:** violence — guns, fighting, blood, robbing banks, stealing cars and fighting the police — and online play in a shared world with other real players (there is no chat). Recommended for ages 13+.

## Features
- **👑 The Palace of a Billion Stars (v11.4)**
  - **Zeus gets 1,000,000,000 stars**, once, on top of the ones he has. They are saved like all the others, and every kill still adds more
  - **From a million stars on, a gigantic palace stands behind his castle**: 230 by 160 metres, with towers and a spire more than 300 metres above the clouds. Walk to it from the terrace behind the castle, or press **M** → *Rooms of Zeus' Palace* and pick a room
  - Inside: the Hall of a Billion Stars, a vault with a mountain of stars, two galleries and twenty rooms: banquet hall, library, treasury, music hall, cinema, ballroom, trophy museum, armory, arcade, observatory, royal bedroom, baths, indoor jungle, aquarium, kitchen, Pegasus stable, chariot garage, training arena, bowling alley and a cloud playroom. **E** (USE on a phone) does something in every room. A cloud at the end of the hall takes you up to the garden on the roof
  - Zeus' guests on Olympus see the palace and can walk around in it. The castle in front of it, its throne and the way down to the Underworld are unchanged
  - To keep it fast, a room is only drawn when you are near it, and deep inside the palace the plants of Olympus aren't drawn
- **💀 The path to the Underworld (v11.3)**
  - Beside the throne in **Zeus' castle** a flight of stairs goes down to a gate of violet light. Walk through it and you are in the Underworld: a dark cave with a winding path of skull lanterns over the river Styx, the Fields of Asphodel half-way, lost souls, Charon in his boat, and **Hades' castle** at the end
  - Hades' castle moved: it isn't on Olympus any more. Everything in it is the same
  - Zeus and his allies can go down and come back up through the gate at the start of the path. Fall in the Styx and it washes you back to the shore. Gods can fly there; nobody can fight there
  - **needycinema (Hades)** doesn't need Zeus to get home: *Go home to the Underworld* in the **M** menu in Jailbreak City. The gate up to Zeus' castle only opens for Hades when he is Zeus' ally
- **⏳ Cronus serves Zeus, and stars that stay saved (v11.2)**
  - In Jailbreak City, Zeus presses **K** (or *Call my servant Cronus* in the **M** menu) and Cronus rises out of the ground, then raises an army of six Titans of fire, ice and earth (four on a phone). Nothing can hurt them and every blow kills. **K** again sends them away
  - They hunt people in the street, police on foot, tanks and normal players around Zeus, and travel through the earth to reach them. Every kill is a star for Zeus and doesn't raise the wanted level
  - They leave alone: allies, gods, demi-gods, caged players, and anyone indoors, flying or riding along. Players get a 12-second head start when they arrive or come back from the hospital, and are warned when the army is called. Everyone sees the Titans, as red dots on the map
  - The Cronus of the third Titan trial on Olympus is unchanged. The army stays in the city while Zeus is up there, and isn't in Sky Drop
  - **Saving**: nothing is written to an account before its save has loaded, so reloading at a bad moment or a lost connection can't wipe it any more. Stars are saved about a second after they are earned, in a second place as well (`profiles/<uid>/zs`), where the number only goes up. No database rules changed
- **🚗 Cars that turn (v11.1)**
  - Hold the wheel over and the car makes a street corner at any speed: going too fast, it slows itself to what the corner allows instead of sliding wide into the buildings. In the rain it slows more
  - A quick tap still changes lane without losing speed, and **Space** (BRAKE on a phone) still drifts
- **⭐ Two games, the stars of Zeus and demi-gods (v11.0)**
  - **Open City and Jailbreak are one game now: Jailbreak City.** You start free downtown. Get arrested and you wake up in Eastgate Prison, with a fine and without the gun you were holding; then break out. Wasted = the hospital downtown. *Start a jailbreak* in the **M** menu takes you to prison whenever you like. The lobby has two games: Jailbreak City and Sky Drop
  - **Hades' cage can't hold Zeus**
  - **Zeus one-hits everybody**: every god, Hades and his own allies too, through shields and in helicopters and jets, in both games. Only allies riding on his cloud with him are safe
  - **Stars of Zeus**: everything Zeus kills gives him a star, saved with his account. Each star adds a piece to his castle: first a terrace behind it, then towers that grow and get golden roofs (up to 182 pieces), and a star in the sky over it. He also earns things to wear: a chest star (1), golden shoulder plates (3), the Crown of Stars (6), a night-sky cape (10), circling stars (15), golden wings (25), a golden eagle (40), a halo of sunbeams (60) and a storm around him (100). Other players see them too
  - **Demi-gods**: beat WINSTON, the 60-metre boss at 10★, and you are a demi-god for good: 500,000 health, a lightning bolt every 3 seconds (**T**, or BOLT on a phone), no damage from falls, a golden cape and a halo. It works in Jailbreak City, not in Sky Drop or in the cage
- **👁 Shorter view, smoother game (v10.7)**
  - On the ground you see about 240 m. Whatever is further away isn't drawn at all, so the game has far less to do. There is no fog: far streets and towers simply fade into the real sky
  - The higher you fly, the further you see. Jets and Mount Olympus keep their long view, and quest markers still show from anywhere
  - To change the distance, edit `VIEW.ground` in `index.html`
- **🐦‍⬛ Hades' wand: ravens and a giant laser (v10.6)**
  - With the wand in hand (the fists slot), next to the skeleton soldiers on click. On a phone the COVER and RELOAD buttons become BIRDS and LASER
  - **Q** calls six giant ravens with glowing eyes (12 at most, they stay 45 seconds). They circle over Hades and swoop on people in the street, police, enemy players and bosses. Their kills don't raise the wanted level
  - Hold **R** for a giant purple laser from the tip of the wand. It has no cooldown and goes through people, cars, police, aircraft and bosses until it meets a wall or the ground
  - Allies, and players up on Olympus, are never hurt; the ravens also leave players in the cage alone. Everyone online sees both
- **⛓ The cage of Hades (v10.5, needycinema account only, Jailbreak City only)**
  - **T** (the CAGE button on a phone) lists everyone else in the city. Click a name and that player is brought to you in a cage for one minute. There is no cooldown, and several players can be caged at once
  - In the cage every god power, flight and the jetpack are off, and health is a plain 100. Powers come back when the minute is over. Going to the lobby or reloading doesn't end it
  - `database.rules.json` changed: it must be published in Firebase, so that nobody else can send a cage
- **🏰 Three castles on Olympus (v10.4)**
  - **Zeus** has a white marble castle with blue spires behind the temple: take the stairs behind the temple. **Apollo** has a golden-domed one to the east, over a bridge from the plaza. **Hades**' black castle with violet fire is in the Underworld since v11.3
  - Walk through the open gates into the halls: thrones, fires and chandeliers, Hades' treasure and three-headed dog, Apollo's harp, sun chariot and moving model of the planets
  - Everyone who is up there can visit all three. *Go to my castle* in the **M** menu takes Zeus, Hades and Apollo to their own. Gods who fly can land on the roofs
- **🌸 A more beautiful Olympus (v10.3)**
  - Golden light, a rose-coloured horizon, a sea of clouds, snowy mountains and a rainbow
  - The temple has a painted ceiling with golden stars, a polished floor, a red carpet, drapes, lanterns and grander thrones
  - A ring of shallow water with lilies, blossom trees, roses, wisteria, floating gardens and white doves
  - Every bedroom has its own rug, tapestry, curtains, garlands and lights in its god's colours; servants wear long robes and wreaths; gods have a halo
  - Nothing about how it plays changed. The city isn't drawn while you are up there, and phones get fewer plants
- **👑 The Queen of Olympus (v10.2)**
  - Aphrodite, goddess of love and beauty, marries Zeus. She stands by her own throne in the temple; Zeus starts the **royal wedding** with **E** next to her, or from the **M** menu up there. She walks up the aisle, the servants are the guests, and she is crowned Queen of Olympus. It takes 40 seconds, and allies who are up there see it too
  - She is always computer-controlled. A player who chooses Aphrodite at the altar still gets her powers and has no part in the wedding
  - The wedding is saved with Zeus' account, and he can celebrate it again. **E** next to the queen: her blessing, for full health and powers
- **🛏 Bedrooms on Olympus, and one-hit Zeus (v10.1)**
  - Every god has a bedroom on the island: five in the west wing, five in the east wing, and Zeus behind his throne. The board over the door shows who lives there now. **E** at your own bed: sleep, for full health and powers. *Go to my bedroom* is in the **M** menu
  - All gods can fly on Olympus (**B**). In the city only Zeus flies; helicopters, jets, parachutes and the jetpack work as before
  - Anything Zeus hits is beaten in one hit, in every mode: police, bosses, vehicles, all three Titans and other players. Since v11.0 that includes his allies, unless they ride on his cloud
  - The Will account is a normal player now, and Ares can be chosen by any ally of Zeus. His war-bike stays on the road
- **🤝 Allies in every mode, and allies who become gods (v10.0)**
  - **Make an ally**: stand next to another player and press **L** (USE on a phone), or pick them under *Alliances* in the **M** menu. They say yes with **Y**. Allies can't hurt each other (Zeus can, since v11.0), and an alliance counts in both games until one of you ends it
  - **Sky Drop teams**: allies who start a match together are a team, see each other's name and a green dot, and win together ($2,500 each, also if you were taken out before your team won). Teams are fixed when a match starts. If everybody in a match is allied, that match is everyone for themselves
  - **Ride with Zeus** (Jailbreak City): up to five allies can stand on the Cloud of Olympus. Walk up to it and press **F**, or Winston picks *Call my allies onto the cloud* in the M menu and you press **Y**; this even gets you out of prison. The cloud takes you along to Mount Olympus and home again. **F** steps off
  - **Servants of Olympus**: eight computer-controlled servants greet you, and give you ambrosia with **E**: full health, full armor and your power ready again
  - **Become a god**: walk up to an altar in the temple and press **E**, or use the M menu up there. Each god can be only one player at a time in each mode. A god has **1,000,000 health** (not infinite, like Zeus) and heals quickly
    - 🔱 Poseidon: tidal wave · 🦉 Athena: golden shield over you and allies beside you · ☀️ Apollo: sunbeam (hold) · 🏹 Artemis: five homing arrows · 👟 Hermes: super speed and a dash · 🔨 Hephaestus: falling fire hammer · 💖 Aphrodite: the police forget you, allies are healed · 🌾 Demeter: vines that hold enemies · 🗡️ Ares: spears and the war-bike · 💀 Hades: skeleton soldiers
    - Use the power with **T**, or attack with the fists slot (FIRE or the round button on a phone). Hades stays reserved for needycinema
    - You stay a god in the city too, until you go back to the lobby, log out, or your alliance with Zeus ends. You can go back up by yourself and switch to another free god
  - **Titan fights together**: when Zeus lights the Sacred Flame, allies up there see the Titan and can help beat it
- **🎮 The lobby: one city, two games (v9.0, two since v11.0)** — press START (logged in or as a guest) and pick a mode. Each card shows how many people are playing it, and you only meet players who picked the same one. *Back to the lobby* is in the Esc panel and the M menu. Your cash, guns and cars are shared by both
  - **⛓ Jailbreak City** — the GTA-style game: start downtown and do whatever you like, but if you are arrested you have to break out of Eastgate Prison (below)
  - **🪂 Sky Drop** — real players only, the last one (or the last team of allies) standing wins. No police, street people, traffic or cars
    - A match starts 20 seconds after two or more players are waiting. Until then you can practise alone, and nobody gets hurt
    - Everyone starts on a platform 420 m up, each at a different place around the ring. **Space** to jump, look down and go forward to dive, **Space** again for the parachute. Once more puts it away so you fall faster, and you can reopen it; it always opens by itself just above the ground (v9.1)
    - You land with your fists. Guns, ammo, shields, health and grenades lie on the sidewalks under light beams; walk over them to pick them up
    - The ring closes in over about five minutes and hurts anyone outside it. When you're out, you watch the players who are left
    - $250 for each player you take out and $2,500 for winning. Your own guns are put away during a match and come back afterwards
    - **Winston is Zeus here too (v9.2)**: infinite health, flying (B), thunderbolts (T) and the Cloud of Olympus (M menu). He can't be taken out, so the match ends without that: the last ordinary player left wins, unless Zeus takes everyone out first. Someone alone against Zeus wins by staying alive until the ring has closed, 4 minutes 45 seconds after the start. `ZEUS_IN_SKYDROP` in the code switches his powers off
- **⛓ Jailbreak (v8.0, part of Jailbreak City since v11.0)** — whoever is arrested, or picks *Start a jailbreak* in the **M** menu, is locked up in **Eastgate Prison**, at the end of Prison Road east of the city, in an orange jumpsuit and without weapons
  - **Three ways out** (green dots on the map): steal a **keycard** from behind a guard (or knock one out) and open the main gate; pull up the **sewer grate** in the last cell; or **dig a tunnel** by the south wall. Tap **E** for all of them
  - Guards who see you digging, or catch you stealing, chase you; if they reach you it's back to your cell. Hold still out of sight, or sneak with Ctrl
  - Escaping gives you your weapons back, $500, two wanted stars and a getaway car by the prison road. Then the whole city is yours: heists, races, shops, jets and quests
  - **Busted = back to prison.** Players are always criminals; every police officer and guard is computer-controlled
- **☁️ The Cloud of Olympus (winston account only)** — Winston is Zeus, in both games: infinite health, never locked up. **F** to ride, WASD to fly, Space / Shift up and down, B = boost, click = lightning. It can't be broken, rises over buildings, and other players see him standing on it. Bring it anywhere from the M menu
- **🏛 Mount Olympus (v9.3; Winston, and since v10.0 the allies he brings)** — a secret city above the clouds, in Jailbreak City. Winston sees a golden ring of cloud 330 m over downtown (gold dot on the radar): fly into it, or use the first lines of the **M** menu. Nobody else sees the ring or the menu lines, except allies who became gods up there
  - Press **E** at the Sacred Flame to face three Titans, one after the other: the **Cyclops**, the **Hydra** and **Cronus**. Since v10.1 one hit from Zeus beats each of them; allies who fight without him need many hits. If the flame goes out, try again
  - Powers up there: **T** thunderbolt, **G** storm, **Q** aegis (a shield over the flame), **B** fly. On a phone, RELOAD becomes STORM and COVER becomes AEGIS
  - Each Titan's statue turns to gold when he beats it, and it is saved with his account. After all three, the storm works in the city too
  - Go home through the golden arch, from the M menu, or by stepping off the edge
- **🌆 The real-life update (v7.0)** — a new look for the whole city, and a city that behaves more like one
  - **Real materials**: photographed building fronts, asphalt, concrete, grass, bark and leaves; shop windows with goods inside; worn road paint, cracks, repairs and manhole covers; puddles that reflect the city after rain
  - **Real light**: the sky lights the streets and shows up in glass, puddles and car paint; soft shadows where things touch the ground; lit offices, street lights and headlight beams at night
  - **New cars**: every model has a rounded body, wheel arches, door and hood seams, real headlights, alloy wheels and glossy paint
  - **Real driving**: tyres only grip so hard, and since v11.1 the car slows by itself for a corner; cars take time to speed up and stop, coast when you let go and lean on their springs
  - **Real traffic and people**: drivers brake smoothly, take corners in a curve, pull away at their own pace and honk when they're stuck; people keep their own line on the sidewalk and step aside for each other
  - **Sound of the city**: distant traffic, wind, tyres, passing cars, footsteps, birds by day and crickets at night
  - **Graphics setting** (M menu): Auto, High, Medium or Low. Auto turns itself down if the game runs slowly; phones start on Low
- **🎉 Races, aliens, tacos and an ending (v6.0)** — all under the first line of the **M** menu
  - **🏁 Street races**: Downtown Dash ($2,000), Wilshire Grand Prix ($3,000) and Freeway 480 ($4,000) against Rosa, Dex and Milo. Drive to a blue flag and press **B** (or start one from the M menu — you get a loaner car). Your best times are saved
  - **🚗 10 stunt ramps** (orange on the radar): jump them for cash; the longer the jump, the more it pays
  - **👽 Alien invasion**: three waves of flying saucers and then the mothership. Saucers kidnap people with green beams — shoot them down to save the person. Get out of the green circles
  - **🌮 20 golden tacos** hidden around the city, $500 each. Find them all to unlock a **jetpack** (B on foot)
  - **🏅 14 trophies**: get them all to see the ending and become the CITY LEGEND
  - Races and aliens happen in your own game; other online players don't see them
- Downtown LA street grid (Figueroa, Grand, Broadway, Wilshire, 7th…), freeway ring, landmarks, shops, hotels and banks with interiors full of staff, bosses and customers
- GTA 5-style controls with always-on shift lock (Esc = help panel / controls list)
- Traffic with many car models, hold **F** to carjack, shoot or scare drivers
- Car dealerships — buy cars or fist-fight the owner for a free one
- Ammu-Nation gun shop (**M** menu), weapon wheel (**Tab**), grenades, wanted levels
- **Online bank heists**: every 3 minutes a robbery server opens (**J** to join). Everyone meets at the same bank, charges in, dodges lasers, drills the vault and splits the cash. AI crew fills empty spots.
- **Realistic street people**: the 84 pedestrians are Microsoft Rocketbox avatars (scanned faces and clothes) with their own motion capture for standing around, talking, laughing, checking the phone and looking around. Shop staff, police and drivers use the three.js models (some with a 3D-scanned face); natural voices and street conversations
- **Online accounts** (username + password) with cloud saves: cash, guns, ammo, cars, helicopter and stats
- **Everyone online, always** (ages 13+ on citychaos.shifu.studio) — no account needed: press START and you join the shared world as a guest. See and fight every other real player; kills pay $250
- **Helicopters**: buy one for $20,000 in the M menu, fly it (Space/Shift up/down) with a nose gun; other players press F to request a ride, and riders get a rocket launcher
- **Mobile (phones & iPads)**: after loading, pick 💻 COMPUTER or 📱 MOBILE. Mobile gives you a thumb-stick on the left (walk, drive, fly — push it all the way to run), drag anywhere to look, and buttons for FIRE (drag it to aim while shooting), AIM, JUMP, USE, CAR, RELOAD, RUN, WEAPON and COVER; ☰ opens the menu and the gun shop. Buttons change with what you're doing (HORN/BRAKE in a car, UP/DOWN in the helicopter, NUKE/MISSILE/BOOST in the jet)
- **Skydiving & landing**: jump out of a helicopter high up or eject from the jet (F) to freefall — Space / JUMP opens a steerable parachute (it opens by itself near the ground), Space again puts it away so you fall faster, and Space just before touching down flares for a soft landing. Jets can land on any runway: come in slow (under ~320 km/h), with a gentle descent and wings level — an on-screen landing guide helps, the jet levels itself out on final approach, and S at idle throttle is the speed brake / wheel brakes
- **Wanted levels 6–10★**: 6★ army tanks shell you and two enemy fighter jets make strafing runs with cannons and homing missiles (break line of sight to dodge them, shoot them down for $3,000). At 7★, 22 police helicopters swarm you with machine guns and rockets (each one shot down pays $400 and another takes its place; hide under cover — they need a clear shot). From 7★ it's also a boss ladder — crimes can only take you up to 7★, where GRANITE (a living-stone brawler who leaps across the city) hunts you. Beat him to unlock 8★ and VOLT (a flying hero who throws lightning); beat Volt for 9★ and AURORA (heat-vision, rams aircraft); beat Aurora for 10★ and WINSTON, a 60-metre giant whose footsteps crush cars. Beat Winston and the city gives up the chase, and you become a demi-god (v11.0). Each boss has a health bar and pays cash; jet missiles lock onto them; an original heroic score plays from 7★
- **🏆 Leaderboard** (M menu): richest players, most kills and most heists — signed-up accounts only, money checked against the cloud save so it can't be faked
- **LAX airport** southwest of downtown, laid out like the real one: 4 runways (6L/24R, 6R/24L, 7L/25R, 7R/25L), Terminals 1–8 around the horseshoe, Tom Bradley International, the Theme Building, the control tower, the glowing Gateway pylons and the LAX letters on Century Blvd, parked airliners and planes taking off. Drive there down Sepulveda/Century Blvd or take a $48 rideshare from the M menu
- **✈️ Jet panel** (M menu, or E at the LAX jet pad): summon a **RAPTOR** (balanced) or a **STRIKER** (60% faster, red, but its cannon and missiles do much less damage). At the hangar it starts on the runway; anywhere else it arrives in the sky and you take over at 180 m
- **⚡ Zeus (winston account only)** — looks like Zeus (curly white beard and swept-back hair like a marble statue, golden laurel wreath, white robes and a cloak hanging in folds with a Greek-key hem, a sash, gold clasps, belt and bracers, and a glowing, crackling thunderbolt in hand; other online players see it too) and has his powers: B = fly anywhere (WASD where you look, Space up, Ctrl down, Shift = fast), T = throw a thunderbolt — lightning from your hand and the sky at whatever you aim at, and it kills anything it hits (infinite damage)
- **💀 Hades, god of the underworld (needycinema account only, Jailbreak City only)** — can't be hurt, except by Zeus; black robes and a cloak with glowing purple trim, a spiked iron crown with soul-gems, a long dark beard, and a wand with a glowing purple orb (other online players see the look). His attack (the fists slot, 🪄 WAND) raises a 5.5-metre skeleton soldier of the underworld from a portal in the ground — black bronze armour, a purple-crested helmet, burning eyes, a glowing sword and a sigil shield. Up to 6 at a time (a 7th makes the oldest crumble). They follow Hades, can't be hurt, and kill anything they hit: cops, SWAT, tanks and bosses with the sword; jets and helicopters with thrown soul-fire javelins.
- **⚡ OLYMPUS — Winston's own jet**: Winston's jet panel has only one plane, OLYMPUS, a polished-gold fighter that is indestructible (it bounces off buildings and the ground), with unlimited missiles and unlimited nukes (E, a 3-second re-arm between drops). Other accounts can't summon it; their panel still has RAPTOR and STRIKER.
- **🔱 Ares, god of war (an ally of Zeus who chooses him on Olympus; until v10.1 the Will account)** — a bronze Corinthian helmet with a red horsehair crest, bronze armour, a red cape, a leather war-skirt, greaves, a round shield and a spear on his back (other online players see it too). He has 1,000,000 health and his attack (the fists slot) **throws spears that do 5,000 damage** — they arc through the air and stick in walls and the ground. His other weapons and his money work normally.
  - **🏍️ Ares' war-bike**: from the M menu Ares summons a red-and-bronze motorcycle with rocket boosters and missile pods. He rides it on the road (W/S, A/D or the mouse to steer, B = turbo up to ~340 km/h), click fires homing missiles (unlimited) and F gets off. On a phone, hold the TURBO button. Other online players see him riding it. It can't be broken — it bounces off walls and shrugs off missiles.
- **Fighter jets** (modeled on the F-22 Raptor at real size — diamond wings, canted twin tails, gold canopy, panel lines and two-tone grey paint; ailerons, flaperons, stabilators, rudders and thrust-vectoring nozzles move as you fly, the landing gear retracts, afterburner shock diamonds, wingtip vapour in hard turns, contrails up high, navigation lights and strobe): step on the green ring at the LAX Jet Hangar and press E ($8,500 per flight for fuel, maintenance and missiles). W/S throttle, Space afterburner, the mouse steers, pull up past 150 km/h to take off; left click = cannon, right click or Q = homing missiles (lock on to police helicopters, cop cars, SWAT and other players), E = drop a nuke (destroys everything within 150 m — including you if you're too close; 30 s to re-arm), F = eject with a parachute. Other online players see your jet and can shoot it down
- **Real-world logic**:
  - *Physics*: real gravity (9.81 m/s²) and a ~1 m jump; falls over ~3 m hurt and big falls can kill; hard crashes injure the driver; bullets lose damage at long range; police can barely hit a fast jet in the air
  - *Police*: cops who see you run a red light or speed (130+ km/h) come after you; firing from a fighter jet triggers a 4-star response; you can't be arrested while flying; busted = a fine ($1,000 per star), the gun you were holding is confiscated; and you wake up in Eastgate Prison; wasted = a medical bill
  - *Money*: guns, ammo and cars at roughly real US prices
  - *Traffic & people*: cars stop at red lights and yellow lights they can stop for; pedestrians wait at the curb for the walk signal; people and cars no longer appear out of nowhere in front of you
- **Alliances** (**L** next to a player, or M menu): allies can't hurt each other, in both games. Zeus is the exception
- **Other real players show as blue dots** on the map (allies green) with blue name tags
- **Living streets**: 84 pedestrians who chat in pairs, take phone calls, sit on benches, wait at bus stops and go shopping; **witnesses** who see a crime call 911
- **Smarter police**: they only know where you are when they see you — flashing stars and a search circle on the map; escape the circle unseen to lose them; roadblocks at 3+ stars, flanking police cars, a police helicopter that searches with a spotlight
- **Weather**: clear, cloudy, rain and thunderstorms (same weather for every online player), wet shiny slippery roads, lightning and thunder, glowing street lights at night
- **Anti-cheat**: the server checks every save — money can only grow at a realistic rate, the helicopter must be paid for, and damage is capped
- **🌆 Real-world look & feel (v4.6)**
  - A real sky: a sun with a glow, drifting clouds, sunsets, a moon at night; the camera's eyes adjust to the dark
  - Fuller, leafier trees and a soft cinematic vignette
  - Crash damage: car panels dent where they're hit, windows crack, explosions crumple cars
  - Drivers flash their turn signals before they turn; people open umbrellas when it rains
  - Bullets leave holes in walls and the street
  - Badly hurt: you limp, hear your heartbeat and the screen edges go red
  - Police radio: dispatch calls out your street, which way you're heading and what you're driving

## Controls
The same list is on the start menu and in the help panel (Esc).

| Key | Action |
|---|---|
| W A S D | Move / drive |
| Mouse | Look around (always) |
| L-Shift | Sprint |
| Space | Jump / handbrake |
| L-Ctrl | Stealth (crouch) |
| Q | Take cover |
| F | Enter / exit vehicle (hold to carjack) |
| E | Enter building / rob · horn |
| Left click | Shoot / punch |
| Right click | Aim (over the shoulder) |
| R | Reload · punch (fists) |
| G | Throw grenade |
| Tab (hold) | Weapon wheel |
| Wheel / 1–9 | Switch weapon |
| C | Look behind |
| V | Camera view |
| Caps Lock | Special ability (slow-mo) |
| Z (hold) | Expand radar |
| H | Headlights |
| X | Duck (in car) |
| M | Interaction menu · gun shop · buy / spawn helicopter ($20,000) · rideshare to LAX ($48) · 🏆 leaderboard · alliances |
| B | Start a race (in a car at a blue flag) · jetpack (after finding all 20 tacos) |
| J / N | Join / skip a bank heist |
| F (near a helicopter) | Fly it / ask for a ride |
| Space / Shift | Helicopter up / down |
| Y / U | Accept / decline ride & alliance requests |
| **In a jet** | W/S throttle · Space afterburner · mouse steer · A/D roll · click cannon · right click / Q missile · **E nuke** · F eject |
| Space (Sky Drop) | Jump off the platform · open the parachute · put it away again · next player while watching |
| E (in prison) | Steal a keycard · open the gate · dig · pull the grate |
| F (winston) | Ride the Cloud of Olympus |
| Esc / P | Help panel (frees the mouse) — press again to go back |

## Credits
- Face scan: Lee Perry-Smith (Infinite Realities), CC BY 3.0
- Characters and animations: three.js examples (Mixamo, Ready Player Me)
- Street people: [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox) (MIT, see `people/LICENSE-Rocketbox.txt`), converted to GLB with their own idle, talking and phone motion capture
- Photo textures: [ambientCG](https://ambientcg.com) (public domain, CC0 — see `textures/CREDITS.txt`)
- Online play: Firebase (accounts, live world, saves) + PeerJS fallback

`database.rules.json` holds the Firebase security rules (players can only change their own save).
