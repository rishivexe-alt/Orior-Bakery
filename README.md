# Orior Bakery

**Live: https://rishivexe-alt.github.io/Orior-Bakery/**

An interactive walk through a fictional Paris bakery. It opens on a dollhouse view with the roof off, then walks you in through the front door to the counter, window seat, dough room and ovens.

One HTML file: inline CSS and JavaScript, WebGL 1, no framework and no build step.

## Run it

Open `index.html` in a browser while online. Photos and clips load from their own hosts, and `mp4box.js` 0.5.2 loads from unpkg.

## Controls

| Input | Does |
|---|---|
| W / S, Up / Down, scroll | Walk forward and back |
| A / D, Left / Right, drag | Look around |
| Tap a dot | Open a product and add it to the box |
| Minimap | Open the plan |
| Escape | Close the box or card, then return to the 3D view |

Without `VideoDecoder`, or with reduced motion turned on, the view cuts between photos instead of playing the walk.

The bakery is fictional and the box is a demo: nothing is ordered.
