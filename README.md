# Hollow Manor — Multi-Room Haunting & Panic Simulation
An interactive 2.5D HTML5 Canvas simulation of **Hollow Manor**, where articulated people roam through six interconnected rooms, react to paranormal phenomena, and sprint through doorways away from ghostly events.
## Features
- **6 Interconnected Rooms Running Live**: The Study, Grand Foyer, Conservatory, Victorian Parlor, Dining Hall, and Wine Cellar—each tracking temperature, haunting intensity, swinging doors, and animated furniture/props.
- **Articulated People & Panic AI**: Characters (**Victor Hollow**, **Lena Hollow**, **Dr. Arun Patel**, plus optional guests and staff) carry flashlight beams, freeze when startled, glance back over their shoulders, sprint through doorways via room-graph pathfinding, leave footprints/dust puffs, breathe mist in freezing rooms, and blurt out confessions.
- **Room Camera Controls**: View **All 6 Rooms** at once or smoothly zoom into any individual room.
- **5 Ghost Powers & Auto-Haunt**:
  1. `1` **Cold Draft** — chills the room and drops temperatures
  2. `2` **Poltergeist** — levitates and hurls furniture/objects
  3. `3` **Apparition** — manifests Elias to chase occupants
  4. `4` **Possess** — swings the chandelier, rattles props, and plays the grand piano
  5. `5` **Shadow Surge** — plunges the room into darkness and slams doors
- **Controls**: Click any room to trigger a power, press `1`–`5` to switch powers, steer Elias with `WASD` or Arrow keys, and toggle Auto-Haunt, speed (`0.6x`–`2.0x`), Pause/Resume, or procedural Web Audio sound effects.
## Running Locally
Open `index.html` directly in any modern browser, or serve the folder with any static server:
