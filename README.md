# Tap Rally

A one-tap padel rally game for the browser. It is one HTML file, about 18 KB, with no libraries and no build step.

![Tap Rally: two players on a padel court with glass back walls](screenshot.png)

## Play

Open `index.html` in any modern browser.

| Action | Touch | Keyboard |
| --- | --- | --- |
| Swing | Tap the court or **Swing** | Space |
| Lob | **Lob** | L or Shift |

- Swing when the ring closes on the ball. Swing too early and you miss it.
- Deep balls come back off the glass behind you, so wait before you hit.
- If your opponent comes to the net, lob over them. If they stay back, just swing.
- You have three lives. The rally gets faster as it goes on.

## How it works

- **Fixed-step physics.** The ball moves in steps of 1/120 of a second, so it behaves the same on every screen.
- **Shots are planned.** `shoot()` works out the speed needed to clear the net and land on a chosen spot.
- **Looking ahead.** `planHit()` runs a copy of the ball forward to find the best moment to hit it. The ring and both players use that result.
- **Glass and mesh.** Glass returns most of the ball's speed. The mesh above it takes most of it away. Normal shots in this version rarely reach the mesh.
- **Sound** is generated with the Web Audio API, so there are no audio files.
- **Reduced motion.** The moving camera, trail and shake turn off if the player's device asks for less motion.

## Limits

This is a small demo. It keeps a rally score instead of 15-30-40, and leaves out doubles, side walls and faults on serve.

## Credits

Designed by Joe Mc Lien Florin. Built with AI coding tools.

MIT License. See `LICENSE`.
