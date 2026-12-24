# Letters up the chimney

An interactive Christmas Eve fireplace that runs in the browser. Lay a fire from cold, light it with a match, then write a letter to Father Christmas and let the draught carry the words up the chimney.

Everything is in one file, `index.html`. There is nothing to install or build: download it and open it in a browser with WebGL2. The only thing it loads from elsewhere is two typefaces from Google Fonts, and it works without them. Letters stay in the page and are not saved or sent anywhere.

## What you can do

- **Start from cold**: rake out the grate, add paper, kindling, logs or a firelighter, and strike a match. Point at the grate to hold the match yourself. It can fail: a match will not light a bare log.
- **Burn a letter**: write one and send it up the chimney.
- **Time-lapse**: burn 30 times faster and watch the logs burn through and collapse.
- **Just the fire**: full screen, and it looks after itself.
- **Engineer's view**: slices of temperature, velocity and air through the opening, with heat release rate, flame height, flue temperature and draught.

## How it works

- The flames are a 2D fluid simulation in two planes, run on the graphics card.
- The chimney is a separate heat balance on 8 m of 14 by 9 inch flue. As the flue warms it pulls harder, and more room air comes in under the arch. From cold, some smoke spills into the room for a few seconds first.
- Logs, sticks and paper are rods that stack, roll, burn away slice by slice and break.
- Gas drawn up by a hot chimney is stretched long and thin, which steadies it. A flat simulation cannot do that by itself, so it is added as a sideways drag that grows with the draught.
- Each slice has to be heated enough to catch, and goes out if the fire around it fails.
- The sound is made in the browser: separate ticks, snaps and pops, busier when there is kindling or fresh wood.

## Limits

This is a toy, not a fire model. Flame height was tuned to follow Heskestad's correlation, so agreement with it proves nothing, and small fires run taller than it predicts. Please do not use it for design.

Made with Claude.
