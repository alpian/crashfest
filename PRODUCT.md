# CrashFest — Product Design Document

## Vision
A bright, chaotic demolition derby game for kids (ages 5–12). Simple to pick up, satisfying to crash things, impossible to get stressed about. Maximum carnage, minimum fuss.

## Target Audience
- **Primary**: Kids aged 5–12
- **Devices**: Browser (dev), iOS & Android (release)
- **Session length**: 3–10 minutes per round

## Core Game Loop
1. Drop into an arena with 4 enemy cars
2. Ram into them to deal damage (impact speed = damage)
3. Last car standing wins
4. Score tallied → instant restart

## Tech Stack
| Layer | Choice | Why |
|-------|--------|-----|
| Game engine | [Phaser 3](https://phaser.io) | HTML5, battle-tested, great 2D physics, runs in any browser |
| Physics | Phaser Arcade Physics | Fast AABB, no angular complexity needed for v1 |
| Mobile packaging | [Capacitor](https://capacitorjs.com) | Wraps the web app in a native iOS/Android shell with no code changes |
| Build | None (single `index.html`) | Zero friction for iteration; add bundler when asset count demands it |

### Phaser → Mobile Path (when ready)
```
npm init && npm install @capacitor/core @capacitor/cli @capacitor/ios @capacitor/android
npx cap init CrashFest com.yourname.crashfest --web-dir .
npx cap add ios && npx cap add android
npx cap sync
# then open ios/ in Xcode or android/ in Android Studio
```

---

## Current State — MVP v0.1
- [x] Top-down arena with dirt floor and tyre-mark decals
- [x] Player car (green) — WASD / arrow key controls
- [x] 4 AI cars with chase / flee / roam behaviour
- [x] Collision damage scaled to relative impact speed
- [x] HP bars above every car, colour-coded by health
- [x] Spark explosion on elimination + screen shake
- [x] Win / WRECKED end screen with score and restart

---

## Feature Backlog

### Controls
- [ ] Virtual joystick overlay for touch screens (Phaser Virtual Joystick plugin)
- [ ] Landscape-lock on mobile
- [ ] Gamepad support (browser Gamepad API)

### Gameplay
- [ ] Screen shake on all hits (scale with damage)
- [ ] Nitro boost — limited uses, recharges over time
- [ ] Ramming angle bonus — rear hits deal +50% damage
- [ ] Hazards — spinning blades, pit traps, electric fences
- [ ] Boss car — giant truck that takes 3× normal hits to destroy
- [ ] Multiple arenas — city block, muddy farm, space station

### Cars & Variety
- [ ] Small & fast archetype
- [ ] Big & slow / high-HP archetype
- [ ] Bouncy / rubber car archetype
- [ ] Unlockable paint jobs (stored in localStorage)

### Power-ups (drop in arena on timer)
- [ ] Speed boost (lightning bolt)
- [ ] Shield (one hit block)
- [ ] Oil slick (place behind you)
- [ ] Bumper (next hit bounces enemy harder)
- [ ] Repair (restore 25 HP)

### Progression
- [ ] Persistent high score (localStorage)
- [ ] Difficulty modes — Easy / Normal / Chaos
- [ ] Campaign — 10 arenas with escalating difficulty
- [ ] Unlockable car skins

### Multiplayer
- [ ] Local co-op — 2 players on one keyboard / one gamepad each
- [ ] Online — WebSocket server (future, post-mobile launch)

### Juice / Feel
- [ ] Sound effects — engine rev, crash crunch, explosion, win jingle (Web Audio API)
- [ ] Particle smoke trail behind each car
- [ ] Tyre skid marks on the floor
- [ ] Camera zoom-in on the final two-car showdown
- [ ] Slow-motion on the killing blow

### Technical
- [ ] Responsive canvas sizing for all screen sizes
- [ ] Sprite sheet / texture atlas for cars and particles
- [ ] Audio atlas (Web Audio with sprite sheet)
- [ ] CI / Capacitor build pipeline

---

## Controls (v0.1)
| Action     | Keyboard          |
|------------|-------------------|
| Accelerate | W / ↑             |
| Reverse    | S / ↓             |
| Turn left  | A / ←             |
| Turn right | D / →             |
| Restart    | Space / tap       |
