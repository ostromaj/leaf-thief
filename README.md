# The Leaf Thief

A first-person 3D steal-and-hide game, dreamed up by a kid and built for the browser.

Pluck a leaf from one of three trees across the street. The tree tears itself out of the ground and comes after you. Cross the road (cars hit trees too!), get inside, and make it to your bed upstairs. Branches reach through the windows, the door and the chimney. Slam the shutters, hide in a closet, and press your leaf into your leaf book. Every day the trees get angrier.

**Play:** open `index.html` through GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).

## Controls
- **Laptop:** WASD to move, mouse to look, Shift to run, C to sneak, E (or Space) to grab, slam, hide, and get in bed, Q to use a power-up, F for the flashlight, V to switch 1st/3rd person
- **Phone/tablet:** left thumb moves (push gently to sneak), drag the right side to look, Run button to sprint, Grab button for everything else, power-up button when you're holding one

## The trees
| Tree | Personality |
|---|---|
| Oak | Slow, but its arms reach really far |
| Maple | Fast. Do not look back |
| Ginkgo | Grabs again and again |

One tree has a rare golden leaf each day.

## Every day adds something new
- Day 1: one street and the original two-story house
- Day 2: a busy second road (faster cars) + a new east wing. Your bed moves to the far end
- Day 3: railroad tracks with a freight train (watch the flashing crossing lights) + a third-floor attic. Your bed moves to the top
- Day 4+: a creek (wading is slow, use the footbridges) + a second wing

Trains and cars knock trees around too.

## Power-ups (found inside the house)
- Juice box: full energy and endless running for 8 seconds
- Sneaky socks: silent footsteps for 14 seconds, even when running
- Toy robot: drop it and it beeps for 10 seconds, luring trees away
- Leaf blower: blasts nearby trees back and stuns them

## Sneaking
The trees hunt by sound once you're inside. Running, creaky floorboards, squeaky toys and slammed shutters all make noise (you'll see the sound rings). Sneak to stay quiet. If the tree loses you, it searches window by window.

## Golden leaf rewards
1. Flashlight: scare away a branch while a window rattles (3 per night)
2. Strong latches: slammed shutters stay shut twice as long
3. Quiet sneakers: run longer and quieter

## The Last Night
Collect an Oak, a Maple and a Ginkgo leaf to unlock it. Under a red moon, steal a leaf from all three trees and get to bed while all three hunt you.

Built with three.js. Everything (trees, faces, house, sounds) is generated in code, with no image or sound files.
