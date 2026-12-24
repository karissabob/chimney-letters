# Letters up the chimney

**See it here: https://karissabob.github.io/chimney-letters/**

[![A log fire burning in a Victorian fireplace, with a letter to Father Christmas beside it](images/fireplace.jpg)](https://karissabob.github.io/chimney-letters/)

An interactive Christmas Eve fireplace that runs in the browser. There is an old British custom of burning your letter to Father Christmas, so the draught can carry the words up to him. Here you can lay the fire from cold, light it with a match, write the letter and watch it go.

The flames are not a video or a loop. They are a small fluid simulation running live on your graphics card, so the fire responds to what you put on it.

## Lighting it from cold

The page opens with a fire already going. To build your own:

1. Press **Start from cold** to rake out the grate.
2. Put on two or three sheets of **Paper**, then **Kindling** once or twice, then a **Log** or two.
3. Press **Strike a match**. Point at the grate to hold the match where you want it, or leave it and it will find the paper.
4. The paper and kindling go up first, and the logs should catch in a minute or two. Some smoke comes into the room for a few seconds, until the chimney warms up and starts to pull.

It can fail, as a real one does. A match will not light a bare log, paper on its own burns out too soon, and one log alone will not last. A **Firelighter** makes it easier.

## What else it does

- **Burn the letter**: the page curls, chars and burns, and the words you wrote rise up the chimney.
- **Stir it**: a poke breaks up what is nearly burnt through and throws some sparks.
- **Time-lapse**: the wood burns 30 times faster, so you can watch logs thin, snap and collapse. At normal speed a log lasts about an hour.
- **Sound**: crackles, snaps, pops and the fizz of sap. It is off until you press the button.
- **Just the fire**: full screen with no controls, and it looks after itself. Press Esc to come back.
- **Engineer's view**: a slice through the fire showing temperature, velocity, or air moving in and out of the opening. It also gives the heat release rate, flame height, flue gas temperature, draught and wood left.

![The engineer's view: temperatures from 20 to 920 °C in a slice through the fire, with hot gas drawn up into the chimney](images/engineers-view.jpg)

## How it works

**The flames** are a 2D fluid simulation in two planes, one behind the logs and one in front. Hot gas rises, draws in air, and burns only where there is fuel and oxygen. The gas speed is worked out on a 192 by 256 grid, and heat, fuel and smoke on a finer 432 by 576 grid, 60 times a second.

**The chimney** is a separate heat balance on 8 m of 14 by 9 inch brick flue. As the flue warms it pulls harder, and more room air comes in under the arch. Gas drawn up by a hot chimney is stretched long and thin, which steadies it. A flat simulation cannot do that by itself, so it is added as a sideways drag that grows with the draught.

**The wood** is made of rods that stack, roll and lean on each other. Each log is divided into 15 slices. A slice has to be heated enough to catch, thins as it burns, and goes out if the fire around it fails. When one burns through, the log breaks there and the pile settles.

**The sound** is made in the browser, with no recordings. Every tick, snap and pop is its own event, and there are more of them when there is kindling or fresh wood on the fire.

## Limits

This is a toy, not a fire model. Please do not use it for design.

- Flame height was tuned to follow Heskestad's correlation, so agreement with it proves nothing. Small fires run taller than it predicts.
- The fire is flat. Two planes stand in for a fire that really has depth.
- The flue figures come from the simple heat balance, not from the simulated flames.

## Running your own copy

Everything is in one file, `index.html`, with no libraries and nothing to install or build. Download it and open it in a browser.

- It needs WebGL 2, which current versions of the main browsers have.
- It takes a few seconds to start the first time, while the graphics card prepares.
- On slower computers it lowers the picture quality, then drops to one plane of fire, to keep moving smoothly.
- If your device is set to reduce motion, it opens as a still picture with a button to start it.

The live page is served from the `gh-pages` branch, so changes need to go there as well as to `main`.

## Privacy

Letters stay in the page. They are not saved or sent anywhere. The only thing the page loads from elsewhere is two typefaces from Google Fonts, and it works without them.

Made with Claude.
