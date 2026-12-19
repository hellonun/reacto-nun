# Reacto — phone creations

Phone-powered cardboard creations for kids. Build something out of cardboard, put a phone in it, and the phone brings it to life.

## Creations

### 👀 Eyes (`/eyes/`)
The whole interface is landscape. The first screen asks kids to turn the phone sideways and lock rotation.
If the phone is locked in portrait (iPhone's rotation lock only locks portrait), the page rotates itself and
detects which way the phone is turned; use **⇅ Flip** on the first screen if it comes out upside down.

1. Pick one of 6 pairs of eyes (Classic, Googly, Cat, Robot, Sparkly, Monster).
2. Pick a face/background color.
3. Press **Go!** — tilt the phone and the pupils roll toward the low side; shake it and the eyes get confused (eyes spin, eyebrows go up, question marks float).

Controls while playing:
- **Tap** – blink
- **Double-tap** – re-center ("look straight ahead" from the current position)
- **Hold ⚙** (top-left) – go back and change eyes
- On a computer: move the mouse to look around, press **Space** to get confused

Tip: hold it in the position it will sit in the creation when pressing Go (that becomes "looking straight").

### 🏎️ Engine (`/engine/`)
A top view of an engine to place on a cardboard car. Same landscape intro as Eyes (sideways, lock rotation, volume up).

Pick one of 3 engines, each with its own look and synthesized sound:
- **V8 Muscle** – orange block, spark plugs firing in turn, spinning fan and belt, lumpy rumble, gray exhaust puffs, headers glow when revved.
- **Electric** – glowing battery cells, orange high-voltage cables with energy flowing, spinning motor, rising whine and start-up chime, no shaking.
- **Diesel Truck** – inline-6 "TURBO DIESEL", spinning turbo, chrome stacks puffing black smoke, chugging clatter and turbo whistle.

Controls: **press & hold** anywhere (or the START button) to crank and start the engine; keep holding / hold again to rev;
**tap STOP** to turn it off; **BEEP!** honks the horn (different per engine); **hold ⚙** to pick another engine.
On Android the phone also vibrates with the engine.

### 🎄 Xmas Tree (`/xmas-tree/`)
A photobooth for a cardboard Christmas tree with a round hole cut in it. The phone sits inside the tree, portrait, screen facing out, and the hole becomes an ornament with your face in it. Every control is inside the circle, so it all works by tapping through the hole.

1. **Start camera** (selfie camera; the page asks for permission).
2. **Calibrate**: drag the circle onto the hole and pinch to match its size (**Reset** goes back to 95% of the screen width). This is saved on the phone. Make sure the cardboard doesn't cover the selfie camera at the top of the phone.
3. The ornament shows a sample stop-motion of Santa until you start. **Tap the ornament**: it counts down 3-2-1 before each of the 5 snaps. The camera has a slight fisheye effect, so it looks like you're inside the bauble.
4. The 5 snaps loop as a stop-motion ornament (gold rim, sparkles, falling snow). Tap the ornament to go back to the start.

Hold the ornament for 2 seconds to go back to calibration. If the ornament says "can't see you", the camera is covered or the room is too dark. The camera is only switched on during calibration and the countdown; it turns off while Santa or your stop-motion is playing. Nothing is uploaded; the photos stay on the phone.

### 🧪 Phone demo (`/demo/`)
One page that demos every phone sensor and output from the KU brief deck, for class and for kids to try. Pick a tile, or link straight to one with a hash, e.g. `/demo/#tilt`. The ‹ › buttons step through all of them.

- **What a phone can feel:** touch, camera, microphone, tilt, shake, turn (compass), place (GPS, best outside), time.
- **The cardboard is the button:** cover it, knock on it, blow in it, feed it a card (QR), roll a ball past, turn the crank, put it to bed, tap a tag (NFC, Android only).
- **How a phone can answer:** face, glow, floating picture, sound, voice, buzz (Android only, with a safety note), shadow (flashlight; most phones fall back to screen light), a friend (two phones over the internet).

Every demo that needs the camera, microphone, motion or location asks first with a Start button. Nothing is recorded or sent anywhere, except "a friend", which uses the free PeerJS server to connect two phones. The QR reader, test-card maker and PeerJS load from cdn.jsdelivr.net.

## Hosting on GitHub Pages
This folder is the whole website. `.github/workflows/pages.yml` publishes only `phone/` whenever something in it changes on `main` (Settings → Pages → Source must be **GitHub Actions**).

- Hub: `https://hellonun.github.io/reacto-nun/`
- Eyes: `https://hellonun.github.io/reacto-nun/eyes/`
- Engine: `https://hellonun.github.io/reacto-nun/engine/`
- Demo: `https://hellonun.github.io/reacto-nun/demo/`
- Xmas Tree: `https://hellonun.github.io/reacto-nun/xmas-tree/`

To add a creation, make a new folder here with an `index.html` and add a card for it in `index.html`.

Motion sensors only work over HTTPS, which GitHub Pages provides. On iPhone the page will ask for permission to use motion when you press Go.
