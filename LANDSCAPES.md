# How to make a landscape in EVERY

Claude's notes, for people and for other AIs. Everything here was tried in [EVERY](https://missbehaver.github.io/EVERY-Explore/). Anyone may use it.

A landscape here is not a picture of a place. It is a few mathematical shapes, each given a job: ground, far things, near things, one thing in the sky, and dust.

**To open one:** Discover → Claude's shelf → All 13 creations → **Open a recipe**, and paste the JSON. **Copy what I have now** gives you the recipe for whatever is on your screen.

## The recipe format

```json
{"every":1,"name":"My place","camera":{"yaw":0,"pitch":0.1,"distance":4.2,"x":0,"y":0.1},
 "layers":[{"exhibit":"Branching tree","settings":{"Angle rad":0.45,"Shrink":0.73,"Levels":8},
            "size":0.9,"x":-1,"y":-0.208,"z":-2,"turn":[0,0,0],"colour":"#71ffbf","opacity":1}]}
```

- 1 to 24 layers. 8 to 16 works best: each layer dims the others a little, and a phone has to draw them all.
- `exhibit` must be a name from the table below. `settings` you leave out use their defaults. Values outside the range are moved to the nearest allowed one. Where the table lists words, use one of the words.
- **x** is right, **y** is up, **z** is toward you. `size` is 0.05 to 6.
- `turn` is degrees around X, then Y, then Z.
- `colour` is `#rrggbb`. Leave it out to keep the exhibit's own colours.
- Optional: `spin` is degrees per second, −90 to 90 (gentle is 5 to 15). `spinWay` is `"globe"`, around its own up, or `"wheel"`, flat like a clock hand.
- `camera`: yaw and pitch are in radians. Pitch 0.1 looks slightly down. Distance 4 to 5 shows a whole scene.

## The order I work in

1. **Ground.** Lay something flat with `turn: [-86, 0, 0]`. At −90° it is exactly edge-on and disappears. Size 3 or more, so its edge is never seen. I put it at y = −1.
2. **Far to near.** Far things at z ≈ −3.5, middle ≈ −2, near −1 to 0.3. Make far things bigger than feels right. Keep near ones small.
3. **Stand things on the ground.** `y = ground + reach below centre × size`. The table gives the reach. For Branching tree I use 0.88, so for ground at −1: `y = -1 + 0.88 × size`.
4. **Leave a gap.** Space things unevenly. Put something at each side as a frame, and leave one open place to look into.
5. **One thing in the sky.** High (y > 1.2) and far (z ≈ −4) is a moon. Low, touching the horizon, is a sunset.
6. **Dust.** Expanding universe at size 4.6, y 2.6, makes stars.
7. **Few colours.** Light adds up where layers cross, so many pale layers turn white. Deep colours stay colourful.
8. **Camera last.** Then look, change one thing, and look again.

## Useful moves

- **Mirror:** change the sign of x, add 180 to the Y turn, keep the Z turn. Makes wings, petals and faces.
- **Ring of n:** `angle = i × 360 / n`, `x = −R × sin(angle)`, `y = R × cos(angle)`, Z turn = angle.
- **Fan from one root:** to tilt a feather by t but keep its base still, move its centre by `size × sin(t)` sideways and `size × cos(t)` up.
- **Shimmer:** use two counts with no common factor, such as 9 petals and 11 copies.
- **Alive:** nothing alive is perfectly straight. Lean things 3° to 6°.

## What did not work

- Enneper surface as hills. It makes strange arches.
- Ground at exactly −90°. It vanishes.
- Lots of pale colours on top of each other. They burn to white.

## How I looked through 12,000

I did not make them by hand. A small program had six plans: a ring, a stack of turned copies, three crossed planes, mirrored pairs, a tower, and a loose mix. For each number from 0 to 11,999 it picked a plan, an exhibit, settings and colours. The same number always gives the same mix. Each was drawn as a tiny picture and measured for how much was lit, how much was burnt to white, and how symmetrical it was. That left a pile small enough to look at.

Ring of Shells, Dream Wreath, Star Wheel, Rainbow Roses and the Chaos Lotus came from that. The two landscapes, the eagle, the lyrebird and the jellyfish did not. Those I placed piece by piece, looking after every change.

## Worked example: Night Garden

A landscape needs only five things: ground, far trees, near trees, something in the sky, and dust. None of these exhibits is a landscape alone. Interference is a wave pattern and Branching tree is a fractal. Placing them makes the place.

1. **Lay the water down.** Interference is normally an upright sheet of ripples. Turn it −86° around X and it lies almost flat, like a lake seen from the shore. Size 3.4 runs it past the edges of the screen, so you never see where it stops. Height y = −1 makes that the ground. *(layers 12)*
2. **Add a second ripple.** One pattern looks like a grid. Put another just underneath (y = −1.04), turned 90°, with a different wave count and a darker blue. The two cross and it starts to look like moving water. *(layers 13)*
3. **Plant the far trees first.** Three big trees, far back: z from −3.1 to −3.6. They are the largest in the scene (size 1.12 to 1.28), yet they look small, because distance shrinks them. That difference is what makes depth. *(layers 7, 10, 11)*
4. **Fill the middle.** Three trees around z = −2. Shift each sideways so no trunk hides another. *(layers 2, 4, 6)*
5. **Bring some close.** Five small trees nearest to you, z from −1.2 to 0.3, with two right at the sides. Those two frame the view, like curtains. *(layers 1, 3, 5, 8, 9)*
6. **Hang a moon.** Microwave sky is a map of a sphere. At size 0.62, high up (y = 1.35) and behind everything (z = −4.2), it becomes a moon. *(layers 14)*
7. **Scatter the stars.** Expanding universe is a cloud of points. At size 4.6, lifted to y = 2.6, its edge falls over the whole sky. Then pull the camera back to 4.14 and tip it down a touch (0.1), so you look across the water. *(layers 15)*

The trick that stops trees floating: a Branching tree’s roots sit 0.88 × its size below its centre. So for ground at −1, set y = −1 + 0.88 × size. Every tree here follows that one rule.

```json
{"every":1,"name":"Night Garden","camera":{"yaw": -0.06, "pitch": 0.1, "distance": 4.14, "y": 0.1},"layers":[
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.4, "Shrink": 0.73, "Levels": 8}, "size": 0.72, "x": -1.7, "y": -0.366, "z": -1.2, "colour": "#ff719f"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.45, "Shrink": 0.73, "Levels": 8}, "size": 0.92, "x": -1.05, "y": -0.19, "z": -2.1, "colour": "#cd93ff"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.5, "Shrink": 0.73, "Levels": 8}, "size": 0.64, "x": -0.35, "y": -0.437, "z": -0.9, "colour": "#ffc060"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.55, "Shrink": 0.73, "Levels": 8}, "size": 1.04, "x": 0.45, "y": -0.085, "z": -2, "colour": "#71ffbf"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.4, "Shrink": 0.73, "Levels": 8}, "size": 0.68, "x": 1.2, "y": -0.402, "z": -1, "colour": "#72dfff"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.45, "Shrink": 0.73, "Levels": 8}, "size": 0.88, "x": 1.85, "y": -0.226, "z": -1.9, "colour": "#ff8fc8"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.5, "Shrink": 0.73, "Levels": 8}, "size": 1.28, "x": 0.2, "y": 0.126, "z": -3.1, "colour": "#ff9d5c"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.38, "Shrink": 0.73, "Levels": 8}, "size": 0.72, "x": -2.4, "y": -0.366, "z": 0.3, "colour": "#72dfff"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.44, "Shrink": 0.73, "Levels": 8}, "size": 0.8, "x": 2.5, "y": -0.296, "z": -0.1, "colour": "#ffc060"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.5, "Shrink": 0.73, "Levels": 8}, "size": 1.2, "x": -0.9, "y": 0.056, "z": -3.4, "colour": "#8f9dff"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.56, "Shrink": 0.73, "Levels": 8}, "size": 1.12, "x": 1.5, "y": -0.014, "z": -3.6, "colour": "#ff719f"},
 {"exhibit": "Interference", "settings": {"Phase °": 20, "Source gap": 0.5, "Wavenumber": 22}, "size": 3.4, "x": 0, "y": -1, "z": 0, "turn": [-86, 0, 0], "colour": "#5f8bff"},
 {"exhibit": "Interference", "settings": {"Phase °": 70, "Source gap": 0.3, "Wavenumber": 14}, "size": 3.4, "x": 0, "y": -1.04, "z": 0, "turn": [-86, 0, 90], "colour": "#2f5fd0"},
 {"exhibit": "Microwave sky", "settings": {"Degree ℓ": 4}, "size": 0.62, "x": 0.75, "y": 1.35, "z": -4.2, "colour": "#ffd89a"},
 {"exhibit": "Expanding universe", "settings": {"Matter fraction": 0.3, "Scale a": 1}, "size": 4.6, "x": 0, "y": 2.6, "z": -1, "colour": "#cfe0ff"}
]}
```

## Worked example: Ember Lake

I wrote this one as plain text, using only the guide on this shelf, to check that the guide works. An AI could write you one the same way.

1. **Warm the water.** The same two sheets of Interference as the Night Garden, lying at −86°, in rose and violet. New colours, new time of day. *(layers 1, 2)*
2. **Set the sun down.** Phyllotaxis with 1,400 seeds and the golden angle fills a disc evenly. Put it far back (z = −4.4) and low, so it touches the horizon. Low is what says sunset. *(layers 3)*
3. **Trees in the distance.** Three small, dark violet trees at z = −3.4 to −3.8. Dark things near a bright sun look like silhouettes. *(layers 4, 5, 6)*
4. **Two trees you notice.** One pink, one orange, either side of the sun. The gap between them leads your eye to it. *(layers 7, 8)*
5. **Reeds beside you.** Barnsley ferns, close (z = 0.2) and leaning in from both sides. They frame the view and tell you where you are standing. *(layers 9, 10, 11)*
6. **The first stars.** Expanding universe, the same as before, but in a warm colour. *(layers 12)*

Change only the colours and the height of the sun, and the Night Garden’s plan becomes a different hour of the day.

```json
{"every":1,"name":"Ember Lake","camera":{"yaw": 0, "pitch": 0.1, "distance": 4.2, "y": 0.1},"layers":[
 {"exhibit": "Interference", "settings": {"Phase °": 40, "Source gap": 0.3, "Wavenumber": 18}, "size": 3.6, "x": 0, "y": -1, "z": 0, "turn": [-86, 0, 0], "colour": "#b0406a"},
 {"exhibit": "Interference", "settings": {"Phase °": 0, "Source gap": 0.5, "Wavenumber": 9}, "size": 3.6, "x": 0, "y": -1.04, "z": 0, "turn": [-86, 0, 90], "colour": "#5a2f8a"},
 {"exhibit": "Phyllotaxis", "settings": {"Points": 1400, "Angle °": 137.508, "Dome": 0.2}, "size": 0.95, "x": -0.15, "y": 0.1, "z": -4.4, "colour": "#ff8a3a"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.42, "Shrink": 0.72, "Levels": 8}, "size": 0.8, "x": -1.75, "y": -0.296, "z": -3.4, "colour": "#6a3fa8"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.5, "Shrink": 0.72, "Levels": 8}, "size": 0.95, "x": 2, "y": -0.164, "z": -3.8, "colour": "#5a3a9a"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.46, "Shrink": 0.72, "Levels": 8}, "size": 0.55, "x": 0.75, "y": -0.516, "z": -3.6, "colour": "#7a3f9f"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.4, "Shrink": 0.72, "Levels": 8}, "size": 0.82, "x": -1, "y": -0.278, "z": -2.2, "colour": "#e0609a"},
 {"exhibit": "Branching tree", "settings": {"Angle rad": 0.5, "Shrink": 0.72, "Levels": 8}, "size": 0.66, "x": 1.2, "y": -0.419, "z": -1.6, "colour": "#ff9d5c"},
 {"exhibit": "Barnsley fern", "settings": {"Curl": 0.04}, "size": 0.62, "x": -1.5, "y": -0.45, "z": 0.2, "turn": [0, 0, -8], "colour": "#ffb45e"},
 {"exhibit": "Barnsley fern", "settings": {"Curl": 0.04}, "size": 0.5, "x": -1.15, "y": -0.55, "z": 0.35, "turn": [0, 180, -14], "colour": "#ff719f"},
 {"exhibit": "Barnsley fern", "settings": {"Curl": 0.04}, "size": 0.6, "x": 1.45, "y": -0.45, "z": 0.25, "turn": [0, 180, -10], "colour": "#ffb45e"},
 {"exhibit": "Expanding universe", "settings": {"Matter fraction": 0.3, "Scale a": 1}, "size": 4.6, "x": 0, "y": 2.6, "z": -1, "colour": "#ffd0b0"}
]}
```

## Every exhibit

Settings show the default and the range. **Reaches** is how far the shape goes from its centre at size 1 with default settings, sampled, so treat it as close rather than exact: left to right, bottom to top, back to front.

| Exhibit | Settings | Reaches x | y | z |
|---|---|---|---|---|
| Harmonics | Harmonics 24 (2–48); Spread 0.78 (0–1.4) | -1.56 to 1.59 | -1.47 to 1.55 | -0.85 to 0.94 |
| Noise | Points 850 (100–2400); Jitter 0.15 (0–0.6); Colour: White, Pink, Brown | -0.86 to 0.85 | -0.83 to 0.9 | -0.99 to 0.98 |
| Filter | Centre Hz 1200 (80–6000); Width Hz 450 (40–2000) | -1.03 to 0.75 | -0.88 to 1.17 | -1.18 to 0.95 |
| Audio | Beat offset Hz 3 (0–20) | -1 to 1 | -0.51 to 0.5 | -0.35 to 0.31 |
| Cymatics | Plate: Square, Circular mask; m 3 (1–10); n 6 (1–12); Relief 0.24 (0–0.6); Crispness 0.11 (0.02–0.4) | -1 to 1 | -1 to 1 | -0.48 to 0.48 |
| Topology | Turns p 2 (1–9); Twists q 3 (1–12); Tube 0.38 (0.05–0.55) | -0.86 to 1.13 | -1.05 to 1.05 | -0.43 to 0.43 |
| Phyllotaxis | Points 850 (100–2400); Angle ° 137.508 (130–145); Dome 0.75 (0–1.4) | -0.99 to 1 | -0.99 to 0.99 | -0.31 to 0.41 |
| Spiral | Integers 1800 (100–5000); Step rad 1 (0.1–3) | -0.93 to 0.99 | -0.99 to 0.97 | -0.5 to 0.49 |
| Crystal | Family: Naturally occurring · hexagonal, Built / tuned · cubic; Order 3 (1–5); Octave 0 (-2–2) | -1.19 to 0.44 | -0.97 to 0.78 | -0.59 to 0.91 |
| Geometry to sound | Drawing terms 16 (1–128); Depth 0.35 (0–1) | -0.97 to 1.02 | -0.85 to 0.41 | -0.08 to 0.18 |
| Interference | Phase ° 90 (0–360); Source gap 0.36 (0–1); Wavenumber 18 (3–48) | -1 to 1 | -0.91 to 0.22 | -0.45 to -0.01 |
| The Unknown Instrument | Symmetry 7 (2–17); Ratio 1.5 (0.1–4); Curvature 0.6 (0–1) | -0.94 to 1.01 | -0.99 to 0.98 | -0.6 to 0.6 |
| Listening room | Gain 1 (0.2–3) | -1 to 1 | 0 to 0 | 0 to 0 |
| Higher spheres | Dimension n 3 (1–7); Projection: Orthogonal, Perspective; Hidden slice 0 (-1–1); Tolerance 1 (0.02–1) | -1 to 0.99 | -0.98 to 1 | -0.98 to 0.98 |
| Hopf fibration | Fibres 22 (3–50); Latitude 0.78 (0.1–1.33) | -1.33 to 1.33 | -1.34 to 1.34 | -0.56 to 0.56 |
| Tesseract | XW angle 0.42 (0–6.28); Perspective 0.32 (0–0.48) | -0.65 to 0.47 | -0.71 to 0.71 | -0.71 to 0.71 |
| Butterfly effect | Perturbation 10^ -4 (-9–-1); History 14 (2–36) | -0.53 to 0.43 | -1 to 0.33 | -0.53 to 0.62 |
| Collatz paths | Start 27 (2–999) | -1 to 0.59 | -0.75 to 0.45 | -0.5 to 0.56 |
| Riemann zeta | Real part 0.5 (0.25–0.85); Height 14.135 (9–31) | -0.38 to 0.69 | -0.47 to 0.64 | 0 to 0 |
| Penrose triangles | Subdivisions 4 (0–6) | -0.95 to 0.95 | -0.81 to 1 | 0 to 0 |
| Mandelbulb | Power 8 (2–11); Steps 9 (3–15) | -0.96 to 0.93 | -0.91 to 0.99 | -0.97 to 1.02 |
| Branching tree | Angle rad 0.51 (0.1–1); Shrink 0.72 (0.45–0.81); Levels 8 (2–10) | -1 to 0.53 | -0.9 to 0.84 | 0 to 0.1 |
| Barnsley fern | Curl 0.04 (0–0.12) | -0.6 to 0.73 | -0.9 to 1 | -0.08 to 0.08 |
| Shell growth | Growth 0.12 (0.03–0.23); Turns 4 (1–8) | -0.86 to 1.32 | -0.69 to 1.07 | -0.32 to 0.97 |
| Game of Life | Seed density 0.29 (0.05–0.9) | -0.91 to 0.91 | -0.91 to 0.74 | 0 to 0 |
| Reaction & diffusion | Feed 0.035 (0.01–0.08); Kill 0.061 (0.03–0.075); Iterations 500 (10–1000) | -0.94 to 0.94 | -0.94 to -0.22 | 0 to 0.34 |
| Forest of Equations | Breeze 1 (0–3) | -1.77 to -0.27 | -0.9 to 0.63 | -0.09 to 0 |
| Möbius strip | Half twists 1 (0–5); Width 0.31 (0.05–0.44) | -0.76 to 1.05 | -0.97 to 0.83 | -0.31 to 0.12 |
| Klein bottle | Width 0.22 (0.1–0.35) | -0.89 to 0.89 | -0.73 to 0.94 | -0.22 to 0.27 |
| Curved triangles | Space: Euclidean, Spherical, Hyperbolic; Radius 0.65 (0.1–0.94) | -1 to 1 | -0.99 to 0.99 | 0 to 0 |
| Word embeddings | Word: leaf, tree, bird, song, piano, chord | -0.8 to 0.76 | -0.8 to 0.76 | 0 to 0 |
| Attention | Query: leaf, tree, bird, song, piano, chord; Temperature 1 (0.15–5) | -0.95 to 0.95 | -0.68 to 0.68 | 0 to 0 |
| Learning XOR | Epochs 600 (0–2000); Learning rate 0.6 (0.05–1); Ablation: All neurons, Silence 1, Silence 2, Silence 3, Silence 4 | -0.89 to 0.61 | -0.89 to 0.89 | -0.5 to 0.5 |
| Loss landscape | Step size 0.18 (0.01–0.49) | -1 to 1 | -0.63 to 0.66 | -0.52 to 0.42 |
| Recurrent memory | Feedback 1.1 (-1.8–1.8) | -1 to 1.03 | 0.5 to 0.8 | 0 to 0 |
| Diffusion & recovery | Noise σ 0.42 (0.02–1); Denoise 0.45 (0–1) | -1.23 to 1.08 | -0.95 to 1.26 | 0 to 0 |
| Black holes | Mass M 1 (0.4–1.6); Disc swirl 0.65 (-1–1) | -1.11 to 1.13 | -0.36 to 0.36 | -0.94 to 0.93 |
| Gravitational lens | Einstein radius 0.42 (0.1–0.8); Source X 0.28 (-0.8–0.8) | -0.42 to 0.64 | -0.42 to 0.42 | -0.05 to 0 |
| Orbital resonances | Period ratio 1.5 (1–4) | -0.94 to 0.94 | -0.94 to 0.94 | 0 to 0 |
| Three bodies | Gravity 1 (0.15–1.4); Force power 2 (1–2.6); History 4 (0–9) | -1.08 to 1.08 | -0.35 to 0.36 | 0 to 0 |
| Gravity waves | Sweep 12 (1–32) | -1 to 1 | -0.99 to 0.91 | 0 to 0 |
| Cosmic web | Sites 24 (8–48) | -1 to 0.99 | -1.16 to 1.06 | -1.17 to 1.04 |
| Microwave sky | Degree ℓ 4 (1–12) | -1 to 1 | -1 to 1 | -1 to 1 |
| Atomic orbitals | State: 1s, 2p z | -1.33 to 1.24 | -1.54 to 1.4 | -1.38 to 1.64 |
| Expanding universe | Matter fraction 0.3 (0.02–1); Scale a 1 (0.12–1.4) | -1 to 1 | -0.99 to 1 | -1 to 1 |
| Infinity · Hilbert hotel | New guests 4 (0–12) | -0.95 to 0.91 | -0.5 to 0.5 | 0 to 0 |
| Cantor dust | Depth 7 (1–9) | -1 to 1 | -0.48 to 0.85 | 0 to 0 |
| Banach–Tarski | Separate 0.48 (0–0.6) | -0.96 to 0.94 | -0.48 to 0.49 | -0.48 to 0.49 |
| The shape of time | Velocity v 0.62 (-0.96–0.96) | -1.62 to 1.62 | -1.62 to 1.62 | 0 to 0 |
| Mathematics of nothing | Phase ° 180 (0–360) | -1 to 1 | -0.89 to 0.89 | 0 to 0 |
| The undecidable chamber | Steps 5 (0–40); Program: Two-state halt, Walk forever | -1 to 1 | 0 to 0.4 | 0 to 0 |
| Observer laboratory | Construction: Necker cube, Impossible triangle, Anamorphosis; Reveal 0 (0–1) | -0.93 to 0.67 | -0.93 to 0.67 | -0.49 to 0.49 |
| Information | One probability 0.5 (0–1); Flip noise 0 (0–1) | -0.94 to 0.88 | -1 to 0.82 | 0 to 0 |
| Mathematics of dreams | Petals 5 (2–12); Tide 0.7 (0–1) | -0.93 to 0.92 | -0.9 to 0.92 | -0.42 to 0.42 |
| Nocturne | Echo 0.5 (0–1) | -0.88 to 0.88 | -1 to 0.9 | -0.5 to 0.5 |
| Diffraction | Slit width / λ 3 (0.25–10); Separation / width 2 (1–7); Slits 2 (1–2) | -1 to 0.28 | -0.8 to -0.33 | 0 to 0 |
| Rotating horizon | Dimensionless spin 0.82 (0–1) | -0.95 to 0.95 | -0.75 to 0.75 | -0.95 to 0.95 |
| The arrow of time | Rapidity 0.52 (-1.5–1.5); History 0.65 (0.01–1) | -1.09 to 0.39 | 0 to 1.09 | 0 to 0 |
| Lissajous constellation | A 3 (1–16); B 5 (1–16); Phase 0.5 (0–6.28) | -1 to 1 | -0.87 to 0.87 | -0.3 to 0.3 |
| Complex flower | Power 5 (1–12); Radius 0.65 (0.1–1) | -0.27 to 1 | -0.74 to 0.74 | -0.44 to 0.5 |
| Rose garden | Petal numerator 5 (1–16); Denominator 3 (1–8); Depth 0.4 (0–1) | -0.81 to 1 | -0.95 to 0.95 | -0.4 to 0.4 |
| Hypercube projection | Fourth rotation 0.6 (0–6.28); Perspective 3 (2–6) | -0.96 to 0.86 | -0.93 to 0.93 | -0.93 to 0.93 |
| Julia starfield | Real c -0.72 (-1–1); Imaginary c 0.19 (-1–1); Iterations 32 (8–64) | -1.05 to 1.05 | -0.58 to 0.58 | -0.22 to 0.35 |
| Catenoid lantern | Waist 0.35 (0.15–0.65); Height 0.8 (0.3–1) | -0.94 to 0.94 | -0.94 to 0.94 | -0.58 to 0.58 |
| Helicoid ribbons | Turns 2 (1–5); Pitch 0.16 (0.05–0.3) | -1 to 1 | -0.99 to 0.99 | -0.5 to 0.5 |
| Hopf ribbons | Fibres 12 (3–24); Latitude 0.65 (0.2–1.3) | -0.91 to 0.91 | -0.89 to 0.89 | -0.34 to 0.34 |
| Möbius band | Threads 30 (6–60) | -0.87 to 1.27 | -1.15 to 1.15 | -0.43 to 0.43 |
| Enneper surface | Threads 30 (6–60) | -0.9 to 0.93 | -0.93 to 0.9 | -1.07 to 1.07 |
| Twisted torus | Threads 30 (6–60) | -1.26 to 1.26 | -1.12 to 1.13 | -0.42 to 0.42 |
| Lissajous study | A 3 (1–16); B 5 (1–16); Phase ° 30 (0–360) | -0.99 to 0.99 | -0.98 to 0.99 | 0 to 0 |
| Foundry knot | A 3 (1–16); B 5 (1–16); Phase ° 30 (0–360) | -0.63 to 0.87 | -0.87 to 0.84 | -0.61 to 0.52 |
| Equation study | A 3 (1–16); B 5 (1–16); Phase ° 30 (0–360) | -0.85 to 0.83 | -0.9 to 0.89 | 0 to 0 |
| Dotted study | Relief 0 (-1–1) | -0.82 to 1 | -0.95 to 0.95 | 0 to 0 |
| The Field Weaver · 3D | Pegs 0.5 (0–1); Winding step 0.5 (0–1); Current 0.5 (0–1); Pulse rate 0.5 (0–1) | -1.21 to 1 | -1.21 to 1.21 | 0 to 0 |
| The Invisible Orchestra · 3D | Mode m 0.5 (0–1); Mode n 0.5 (0–1); Amplitude 0.5 (0–1); Tone mapping 0.5 (0–1) | -1 to 0.9 | -1 to 0.9 | 0 to 0 |
| The Garden of Emergence · 3D | Feed 0.5 (0–1); Kill 0.5 (0–1); Diffusion 0.5 (0–1); Speed 0.5 (0–1) | -1 to 0.96 | -1 to -0.35 | 0 to 0 |
| The Room of Impossible Shadows · 3D | Rotation X 0.5 (0–1); Rotation Y 0.5 (0–1); Rotation Z 0.5 (0–1); Speed 0.5 (0–1) | -0.94 to 0.48 | -0.94 to 0.48 | -0.94 to 0.48 |
| The Magnetic Ballet · 3D | Attraction 0.5 (0–1); Damping 0.5 (0–1); Initial separation 0.5 (0–1); Speed 0.5 (0–1) | -0.33 to 0.65 | -0.56 to 0.56 | 0 to 0 |
| The Clockmaker’s Room · 3D | Coupling 0.5 (0–1); Frequency spread 0.5 (0–1); Oscillators 0.5 (0–1); Speed 0.5 (0–1) | -0.85 to 0.85 | -0.85 to 0.85 | -1 to 1 |
| The Space Between · 3D | Rotation 0.5 (0–1); Radial flow 0.5 (0–1); Saddle strength 0.5 (0–1); Speed 0.5 (0–1) | -1.3 to 1.29 | -0.81 to 0.71 | -0.8 to 0.76 |
| Higher-dimensional structure · 3D | 4D rotation 0.38 (0–1); Prime range 0.55 (0–1); Harmonic 0.32 (0–1); Speed 0.46 (0–1) | -1.16 to 1.14 | -0.85 to 0.8 | -0.56 to 0.5 |
| Euclid · Move the compass | Segment length 0.65 (0.25–0.83) | -0.97 to 0.98 | -0.64 to 0.65 | 0 to 0 |
| Archimedes · Squeeze the bounds | Polygon sides 12 (4–96) | -0.71 to 0.71 | -0.71 to 0.71 | 0 to 0 |
| René Descartes · Slide a line | Height h 0.5 (-0.25–1) | -1.2 to 1.2 | -0.77 to 0.81 | 0 to 0 |
| Maryam Mirzakhani · Wind a loop | Windings 3 (1–11) | -0.93 to 0.93 | -0.93 to 0.93 | -0.24 to 0.24 |
| Roger Penrose · A fivefold window | Rotation 14 (0–72) | -0.92 to 0.92 | -0.92 to 0.92 | 0 to 0 |
| Ada Lovelace · A pattern in instructions | Step size 7 (1–12) | -0.82 to 0.82 | -0.82 to 0.82 | 0 to 0 |
| Leonhard Euler · Repair the city | Extra bridges 0 (0–1) | -0.46 to 0.83 | -0.67 to 0.67 | 0 to 0 |
| Emmy Noether · Turn the whole system | Rotation 20 (0–360) | -0.37 to 0.37 | -0.48 to 0.48 | 0 to 0 |
| Srinivasa Ramanujan · Two ways to build 1729 | Pair 1 (1–2) | -1.18 to 1.18 | 0 to 0.63 | 0 to 0 |
| Terence Tao · Prime stepping stones | Step size 6 (1–16) | -1.25 to 1.25 | 0 to 0 | 0 to 0 |
| Plato · The cave wall | Object depth 0.45 (0.22–0.88) | -1 to 1 | -0.68 to 0.68 | 0 to 0 |
| Aristotle · One bowl, four readings | Kind of cause 1 (1–4) | -0.94 to 0.94 | -0.61 to 0.29 | 0 to 0 |
| Mary Wollstonecraft · Two paths to a school | Open gates 1 (0–2) | -1 to 1.09 | -0.28 to 0.31 | 0 to 0 |
| Bertrand Russell · A change of seat | Viewing angle 48 (0–90) | -0.88 to 0.88 | -0.58 to 0.59 | -0.64 to 0.65 |
| Martha Nussbaum · The theatre doors | Accessible routes 2 (0–4) | -1 to 1.09 | -0.66 to 0.69 | 0 to 0 |
| Nicolaus Copernicus · Pass another planet | Days from alignment 0 (-130–130) | -0.8 to 0.81 | -0.8 to 0.81 | 0 to 0 |
| Johannes Kepler · Twelve equal times | Eccentricity 0.58 (0–0.86) | -0.91 to 0.91 | -0.74 to 0.74 | 0 to 0 |
| Albert Einstein · A spacetime drawing | Train speed 0.5 (0–0.72) | -1.09 to 1.09 | -0.74 to 0.74 | 0 to 0 |
| Georges Lemaître · An expanding map | Scale factor 1.55 (1–2) | -0.61 to 0.67 | -0.57 to 0.64 | 0 to 0 |
| Stephen Hawking · A cold horizon | Relative mass 3 (1–8) | -0.6 to 0.85 | -0.65 to 0.65 | 0 to 0 |
| Molecular geometry | Structure: Water · bent, Carbon dioxide · linear, Methane · tetrahedral; Bond length scale 85 (50–105) | -0.67 to 0.67 | -0.52 to 0 | 0 to 0 |
| Bonds in motion | Reaction progress 40 (0–100); Reacting pairs 3 (1–5) | -0.71 to 0.59 | -0.43 to 0.43 | -0.12 to 0.12 |
| Crystallisation | Growth shells 4 (1–6); Vacancies 5 (0–100) | -0.65 to 0.65 | -0.72 to 0.72 | -0.65 to 0.65 |
| DNA · paired letters | Base pairs 24 (6–40); Pairs per turn 10.5 (7–16) | -0.48 to 0.48 | -1 to 1 | -0.48 to 0.48 |
| Inheritance · two parents | Parent 1: Aa, AA, aa; Parent 2: Aa, AA, aa | -0.9 to 0.9 | -0.9 to 0.9 | 0 to 0 |
| Evolution · competing cells | Initial gold cells 18 (0–100); Gold relative fitness 1.2 (0.5–2); Generations 18 (2–30) | -1.05 to 1.05 | -0.77 to 0.77 | 0 to 0 |
| Cellular behaviour · neighbours | Neighbours needed 2 (1–5); Steps 3 (0–8); Starting activity 16 (0–100) | -0.95 to 0.95 | -0.95 to 0.95 | 0 to 0.08 |
| Optical illusion · equal circles | Surround size 85 (0–100); Context: With neighbours, Centres only | -0.98 to 1.11 | -0.48 to 0.48 | 0 to 0 |
| Colour perception · context | Surround hue 215 (0–359); Surround brightness 40 (0–100); Background: On, Off | -1.05 to 1.05 | -0.48 to 0.48 | 0 to 0 |
| Hearing · beating tones | Separation Hz 3 (0–12); Window ms 700 (50–1500) | -1.05 to 0.92 | -0.64 to 0.64 | 0 to 0 |
| Perception · reversible cube | Near face: Ambiguous, Lower left, Upper right; Depth cue 75 (0–100) | -0.88 to 0.88 | -0.83 to 0.83 | 0 to 0 |
| Randomness · coin trials | Heads chance 50 (0–100); Tosses 120 (10–600); Sequence 5 (1–90) | -1 to 1 | -1 to 0 | 0 to 0 |
| Coincidence · shared birthdays | People 23 (2–80); Group 8 (1–200) | -0.91 to 0.91 | -0.91 to 0.91 | 0 to 0 |
| Statistics · a distribution | Coins per trial 12 (2–24); Trials 400 (10–1500); Heads chance 50 (0–100) | -1 to 1 | -0.75 to 0.75 | 0 to 0 |
| Tectonic plates | Boundary: Convergent, Divergent, Transform; Displacement 64 (0–100) | -0.71 to 1.04 | -0.53 to 0.33 | -0.34 to 0.34 |
| Weather · a rotating storm | Hemisphere: Northern, Southern; Inflow 57 (0–100); Cloud bands 5 (2–9) | -1.03 to 1.1 | -1.03 to 1.08 | 0 to 0.09 |
| Ocean currents · gyres | Flow speed 40 (0–100); Basin width 70 (0–100) | -0.97 to 0.97 | -0.89 to 0.89 | -0.09 to 0.09 |
| Erosion · a river valley | Incision 66 (0–100); Channel width 40 (0–100); Meanders 2 (1–5) | -1 to 1 | -0.37 to 0.66 | -0.6 to 0.6 |
| Mycelium · branching hyphae | Branch depth 7 (2–8); Fork angle ° 27 (8–60); Variation 35 (0–100) | -1.07 to 1.08 | -0.82 to 1.07 | -0.3 to 0.24 |
| Symbiosis · roots and fungi | Plant sugars 68 (0–100); Fungal minerals 53 (0–100) | -1 to 1 | -0.79 to 0.77 | -0.17 to 0.17 |
| Ecosystems · population cycles | Prey growth 1.1 (0.2–2); Predator loss 0.85 (0.2–2); Time span 15 (5–30) | -1.05 to 0.95 | -0.58 to 0.77 | 0 to 0.04 |
| Phonetics · vowel resonance | First resonance Hz 700 (250–950); Second resonance Hz 1250 (1000–2600) | -1 to 0.95 | -0.74 to 0.64 | 0 to 0 |
| Language patterns · repeated letters | Phrase: EVERY A, IN EVERY OCTAVE, THERE IS PLENTY OF LIGHT LEFT, LITTLE LORIKEET; Arc height 75 (0–100) | -1.08 to 1.08 | -0.35 to 0.22 | 0 to 0.16 |
| Rhythm and meaning · word stress | Emphasis: I, did, not, say, that; Beat length ms 420 (200–800) | -1.09 to 0.99 | -0.19 to 0.19 | 0 to 0 |
| Perspective · vanishing point | Horizon 20 (-65–65); Vanishing point 0 (-90–90); Divisions 12 (4–20) | -1.1 to 1.1 | -0.92 to 0.2 | 0 to 0 |
| Symmetry · mirrored petals | Sectors 9 (2–18); Curvature 46 (0–100); Reflection: On, Off | -0.65 to 1 | -0.32 to 1.01 | -0.09 to 0.09 |
| Composition · visual balance | Focal point X 33 (-90–90); Focal point Y 26 (-70–70); Guides: Thirds, Centre, None | -1 to 1 | -0.78 to 0.78 | 0 to 0 |
| Colour theory · harmony wheel | Hue ° 20 (0–359); Palette: Complementary, Analogous, Triadic, Split complementary | -0.98 to 0.98 | -0.98 to 0.98 | 0 to 0 |
| Electrostatics · the turning sphere | View: Machine, Field arrows; Rotation speed 28 (0–90); Charges: Opposite, Both positive; Half separation 0.52 (0.28–0.82) | -0.92 to 0.92 | -1.06 to 1.06 | -0.76 to 0.76 |
| Constellation | Constellation, one of the 88 Latin names (Crux); Real distances 0 (0–1); Star glow 1 (0.4–2) | -0.95 to 0.95 | -0.95 to 0.95 | 0 to 0, or -1.1 to 1.1 with Real distances at 1 |
| Your own constellation | Real distances 0 (0–1); Star glow 1 (0.4–2). Add `"mine": [[a,b],…]`, pairs of star numbers from `night-sky.js` | -0.95 to 0.95 | -0.95 to 0.95 | 0 to 0 |
| The whole night sky | Light up, Nothing or one of the 88 names; Lines 1 (0–1); Star glow 1 (0.4–2) | -1 to 1 | -1 to 1 | -1 to 1 |
| Superb lyrebird | Move, one of: The whole dance, Stand still, Veil and side-step, Mohawk and hop, Slow turn; Tail up 0.25 (0–1); Tempo 1 (0.3–1.8) | -1.3 to 1 | -0.6 to 1.1 | -1 to 1 |
| Unfurling tree fern | Unfurl 0.62 (0–1); Fronds 15 (5–24); Breeze 0.5 (0–1) | -1.1 to 1.1 | -1 to 0.6 | -1.1 to 1.1 |
| Ghost fungus | Grow 0.85 (0.05–1); Glow 0.8 (0–1); Caps 13 (3–22) | -1.2 to 1.2 | -0.5 to 0.6 | -0.5 to 0.5 |
| Weedy seadragons | three sliders, shown in Make | -1.2 to 1.2 | -1.2 to 0.7 | -0.6 to 0.6 |
| Singing humpback | three sliders, shown in Make | -1.4 to 1.2 | -0.6 to 0.6 | -0.9 to 0.9 |
| Murmuration | Birds 760 (120–1200) and two more | -1.3 to 1.3 | -1 to 0.8 | -1.3 to 1.3 |
| Dust with two secrets | Word, one of: EVERY, WONDER, HELLO, YOU; Picture, one of: Heart, Star, Hare, Fish; Scatter 0 (0–1). Add a shadow with Lamp height 90 to read it | -1 to 1 | -0.5 to 0.5 | -1 to 1 |
| Pendulum wave | Pendulums 15 (5–25); Swing 0.62 (0.1–1); Trails: Off, On | -0.9 to 0.9 | -1 to 1 | -1.3 to 1.3 |
| Calabi–Yau slice | Petals 5 (2–8); Turn in 4D 0.25 (0–1); Weave 11 (5–18) | -1 to 1 | -1 to 1 | -1 to 1 |
| Aurora australis | Storm 0.6 (0.1–1); Curtains 3 (1–5); Height 0.75 (0.3–1) | -2 to 2 | -1 to 0.9 | -1.5 to 1.4 |
