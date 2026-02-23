# DOOM-Style Raycasting

A retro DOOM-style first-person shooter built from scratch in Python using **Pygame**. Features a full raycasting engine, textured walls, animated weapons, and **TCP-based LAN multiplayer** (1v1).
## Features

- **Raycasting engine** — classic DDA algorithm with fisheye correction and textured walls
- **Weapon system** — animated shotgun with frame-by-frame sprite animation
- **Multiplayer** — real-time 1v1 over TCP sockets (LAN)
- **Collision detection** — wall sliding and player-to-wall collision
- **Mouse look** — smooth horizontal aiming with mouse control
- **Death & respawn** — players respawn at random valid positions on the map

### Prerequisites

- Python 3.10+
- Pygame

### Installation

```bash
git clone https://github.com/Rojok-py/DOOM-Raycaster.git
cd DOOM-Raycaster
pip install pygame
```

---

## How to Play

### Singleplayer (quick test)

> **Note:** The game requires a network connection to run. To test locally, run two instances on the same machine — one as Server and one as Client.

### Multiplayer Setup

The game mode is configured in [`main.py`](main.py) inside the `new_game()` method. Edit the `Network(...)` constructor call:

#### 1. Host (Server)

Set the mode to `"SERVER"` and bind to all interfaces:

```python
self.network = Network(self.player, "0.0.0.0", "SERVER")
```

Run the game — it will wait for a client to connect before starting.

#### 2. Join (Client)

Set the server's IP address and use `"CLIENT"` mode (or omit the third argument, as `"CLIENT"` is the default):

```python
self.network = Network(self.player, "192.168.1.100")  # replace with server's IP
```

> **Tip:** Both players must be on the same local network. The default port is `5555`.


## Tech Stack

- **Python 3** — core language
- **Pygame** — rendering, input, window management
- **Socket + Pickle** — lightweight TCP networking with serialized game state
