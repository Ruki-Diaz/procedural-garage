# Procedural Garage

A 3D car showcase and driving game in a single HTML file. Every car, wheel, rock and landscape is generated in code with [Three.js](https://threejs.org/): no 3D models, no image textures, no audio files.

## The cars

| Car | What it is | Where it drives |
|---|---|---|
| **F1 W11 #44** | 2020 Formula 1 car with front and rear wings, Halo and hybrid V6 | Grand Prix circuit with lap timing |
| **Audi RS6 Avant** | Performance estate with quattro all-wheel drive | Snowy Alps, gravel trail, mountain road, rock crawl |
| **4x4 Crawler** | An original off-road concept on 37" tyres with long-travel suspension | Rock crawl course and every RS6 terrain |

## The showcase

- **Showcase** shows the paint, trim and lighting in a studio.
- **Wireframe** draws the car as a blueprint with its overall dimensions.
- **X-Ray** shows the engine, battery, axles, suspension and frame glowing through a see-through body.
- **Exploded View** pulls the car apart into its main parts, with labels.
- **Build Spec** lists dimensions, colours and parts, with ASCII side and top sketches.

## Drive mode

Tap **Drive** to take the selected car out.

- **Handling** (Easy, Normal or Hard) changes grip, traction control, ABS and how easily the car slides or rolls over.
- **Engine sound** is synthesised from speed, gear and throttle, with tyre squeal on tarmac and crunch on loose ground.
- **HUD:** a speedometer with gear, a minimap you can fold away, and lap or course timing.

### Events

Every terrain has a challenge with bronze, silver and gold targets:

| Event | Terrain | Goal |
|---|---|---|
| Grand Prix Time Attack | F1 circuit | Fastest lap |
| Rock Crawl | Sandstone canyon | 8 gates in order. A roll-over adds 10 s |
| Dirt Rally | Gravel and dirt trail | 7 checkpoint gates against the clock |
| Mountain Time Attack | Mountain road | 7 gates. Each guardrail hit adds 1 s |
| Alpine Drift | Snowy Alps | Most drift points in 60 seconds |

The RS6 and the 4x4 can enter every terrain event, with their own targets. Low cars scrape on the rocks, so the 4x4 is the tool for that job.

### Ghost, style and rewards

- **Ghost car:** your best run replays as a see-through car to race against, with split times at every gate.
- **Style points:** big air, drifts, two-wheel moments and near misses score points, and chaining them builds a combo up to ×5. Big jumps go into slow motion.
- **Medals and the Garage:** medals unlock paint colours for the RS6 and the 4x4, and 6 medals unlock night driving with headlights. Open **Garage** to see every medal, best time and unlock.
- **Results card:** after each run, see your time, medal and ghost gap. **Share** sends an image of the moment, and **Save image** downloads it.
- **Speed feel:** speed streaks, skid marks and ruts, dust that hangs in the air, exhaust backfires and a turbo blow-off.

Bests, ghosts and medals are saved in your browser.

## Controls

| Action | Keyboard | Phone |
|---|---|---|
| Throttle | W or ↑ | GAS |
| Brake and reverse | S or ↓ | BRAKE |
| Steer | A D or ← → | Tilt the phone, or the arrow buttons |
| Handbrake | Space | HB |
| Reset car | R | R |
| Handling level | H | Handling button |
| Sound on or off | M | Speaker button |

On phones, Drive goes full screen in landscape. **Tilt** switches between tilt steering and arrow buttons, and **Center** sets the current angle as straight ahead. On iPhone, add the site to your Home Screen to get full screen.

Tilt steering needs the page to be served over **https**. Opening the file directly or from a plain `http://` address falls back to the arrow buttons.

## Run it locally

There's no build step. Serve the folder and open `index.html`:

```bash
python3 -m http.server 8000
```

Then go to <http://localhost:8000>. An internet connection is needed, because Three.js loads from a CDN.

## How it's made

Everything is in [`index.html`](index.html):

- **Geometry helpers:** extruded profiles, lofted cross-sections, lathes, tubes and surface patches that wrap onto the body.
- **Car builders:** `buildF1()`, `buildRS6()` and `buildCrawler()`, each split into Cab, Body, Engine, Battery, Frame, Axles, Suspension and Wheels.
- **Terrain builders:** height maps from layered noise, plus scattered rocks, trees and props.
- **Vehicle physics:** a simplified car model with grip limits, a spring and damper at each wheel, body pitch and roll, slopes and collisions.

## Note

This is a personal fan project, not affiliated with or endorsed by Mercedes-AMG, Formula 1 or Audi. The real-world cars are approximate models for visualisation, and the 4x4 Crawler is an original design.
