# Moonshot Golf

**Mini golf across the solar system, where every world has its own physics.**

**[Play the first world in your browser](https://aramis-lopez-resume.pages.dev/moonshot/)** · 30 holes, no download

<p>
  <img src="assets/title-screen.jpg" width="24%" alt="The title screen">
  <img src="assets/01-launch-pad.jpg" width="31.3%" alt="A hole on Launch Pad, above Earth">
  <img src="assets/09-pulsar.jpg" width="31.3%" alt="A hole on Pulsar, with a block of bumpers">
</p>

On February 6, 1971, Alan Shepard hit two golf balls on the Moon. A 2021 image analysis put them at about 24 and 40 yards, not his "miles and miles." This game lets you hit the next one further.

## Ten worlds

| | World | Gravity | What it does to your putt |
|---|---|---|---|
| 1 | Launch Pad | 1.0 g | Rolls the way you expect |
| 2 | Lunar Base | 0.35 g | Rolls three times as far, and jumps hang in the air |
| 3 | Mars Colony | 0.38 g | Jumps hang, but clinging dust stops putts short |
| 4 | Asteroid Belt | 0.6 g | Every asteroid pulls the ball |
| 5 | Europa | 0.4 g | The whole moon is ice |
| 6 | Cloud City | 0.9 g | Miss a jump and it's a long way down |
| 7 | Ring Station | 0.3 g | The ball floats, and moonlets pull it |
| 8 | Titan | 0.5 g | Thick air and dunes, so putts die fast |
| 9 | Pulsar | 1.6 g | Slopes bite, and jumps barely leave the ground |
| 10 | Event Horizon | 0.7 g | Black holes pull the ball off its line |

<p>
  <img src="assets/02-lunar-base.jpg" width="19%" alt="Lunar Base">
  <img src="assets/03-mars-colony.jpg" width="19%" alt="Mars Colony">
  <img src="assets/05-europa.jpg" width="19%" alt="Europa">
  <img src="assets/07-ring-station.jpg" width="19%" alt="Ring Station">
  <img src="assets/10-event-horizon.jpg" width="19%" alt="Event Horizon">
</p>

## How it's built

- **One engine does three jobs.** It steps the ball 240 times a second and always gives the same answer for the same putt. The app, the solver and the tests all run that one piece of code, so a putt that works in a test works on the phone.
- **No hole ships unproven.** A generator builds holes from designed parts and keeps one only if a solver can make par and the ball can't get stuck.
- **The paint rolls.** Each ball's pattern is drawn by a shader, so it turns with the ball instead of sliding over it.

| Holes | Balls and putters | Tests |
|---|---|---|
| 300 | 72 | 1,628 |

Built with Expo, React Native, react-three-fiber, three.js, GLSL and TypeScript.

## Status

In development. It runs in the browser and on an iPhone through Expo Go, and it isn't on the App Store yet. The other nine worlds are waiting for that release.

The source code is private.
