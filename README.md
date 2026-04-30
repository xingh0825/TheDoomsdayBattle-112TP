![project_game02](https://github.com/MaxWebb96/TheDoomsdayBattle-112TP/assets/59383384/7ed78d05-3c55-40ae-b90c-365e9a61f5d9)
# TheDoomsdayBattle-112TP
CMU 15112 Term Project &nbsp;|&nbsp; Youtube: https://youtu.be/8_NXaB3JFI0

---

## 1. Description

**The Doomsday Battle** is a 2D space escape game inspired by Liu Cixin's *The Three-Body Problem*.  
The entire human fleet was destroyed in the Doomsday Battle by a small alien probe called the **Droplet**. You pilot the last surviving spaceship across a scrolling starfield, dodging alien **Boids** and the relentless Droplet while collecting score through wormhole transits.

---

## 2. How to Run

```bash
python doomsdayBattle.py
```

No external libraries required — only the bundled `cmu_112_graphics.py`.

---

## 3. Controls

| Key / Input | Action |
|---|---|
| **Arrow Keys** | Apply thrust in that direction |
| **Q** | Increase thrust force |
| **E** | Decrease thrust force |
| **Space** | Brake (slow down) |
| **W** | Flash forward (3 s cooldown) |
| **Mouse Click** | Place a wormhole at cursor position (2 s cooldown, max 5) |
| **B** | Return to splash screen |

---

## 4. Gameplay Features

### Spaceship
- Physics-based movement with acceleration and velocity cap.
- **Flash (W):** Instantly dash forward; a cyan cooldown bar in the HUD shows when it's ready again.
- **Invincibility frames:** After taking damage the ship blinks and is briefly invulnerable.

### The Droplet
- Hunts the player using A* pathfinding on the grid, recalculated every 10 frames.
- Navigates around walls; speed increases each level.
- An **edge warning indicator** (pulsing orange diamond) appears when the Droplet is off-screen.

### Alien Boids
- Flock of alien eyes simulated with separation, alignment, and cohesion (Reynolds Boids).
- Count scales with level (capped at 80). Contact deals continuous damage.

### Wormholes
- Click to place a wormhole (max 5 active, 2 s cooldown).
- Flying through a wormhole **teleports** the ship to a random destination and **restores +80 HP**.
- Wormhole positions are shown as **cyan dots** on the minimap.

### Obstacles (Walls)
- Procedurally generated space-rock walls in four shapes: horizontal, vertical, L-right, L-down.
- Block both the player and the Droplet's pathfinding.
- Shown as **blue-grey blocks** on the minimap.

### HUD
- **Health bar** (top-left) — max 1000 HP.
- **Score & level** display.
- **Speed / force bars** showing current velocity and thrust level.
- **Flash cooldown bar** (cyan, left edge).
- **Minimap** (bottom-right): shows walls, wormholes, player (purple) and Droplet (orange) on a dark background.
- **Droplet warning** indicator at screen edge when Droplet is off-screen.

### Progression
- Reach the **score line** to advance to the next level.
- On level-up: walls and Boids regenerate, wormholes reset, all cooldowns clear, player movement resets, and **+300 HP** is restored.
- A centered **"LEVEL X"** notification fades in for 3 seconds.

---

## 5. Scoring

- Points accumulate over time while alive.
- Score threshold doubles each level.

