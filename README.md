# Isotower

An endless isometric apartment tower that builds itself storey by storey, drawn live in WebGL 2.
[Open it](https://un1tz3r0.github.io/demos/isotower/), climb it, turn it, roll a new seed.

Each version is one self-contained HTML file with no build step and no dependencies. `isotower_v6.html` is the current one, and
the older versions stay so that old links keep working. `index.html` is the landing page and `media/` its pictures.

The website copies this repo's `main` branch into `demos/isotower/` each time its data is refreshed, once a day or on demand.

## How clashes are settled

The generator scatters things without looking at what is already there, so v6 sorts them out afterwards. The code is under
"clashes" in the file:

- `CLASH` is the rule table. The order of `types` says who gives way, the weights are the odds of each kind of move, and
  `pairs` holds the exceptions, such as scaffolding being allowed in front of anything on the wall.
- `Pieces` turns what is drawn into convex pieces and `Convex.meet` compares them with GJK.
- `Settled` places everything, most important first, in blocks of eight storeys. Each block is settled together with its
  neighbors, so a storey comes out the same however you got there.

Setting Tries to 0 turns all of it off, which gives v5's towers.
