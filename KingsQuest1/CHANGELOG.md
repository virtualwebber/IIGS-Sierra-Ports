# King's Quest I (IIGS) changelog

## 0.2

- The game's volume setting and the Control Panel's are one: change either and both follow.
- Changing the volume in the Control Panel during the game works at once; 0 is silent.
- Music interrupted by a more important sound carries on after it, as in the DOS version.
- Music that stops, pauses or changes with the scene fades out in a hundredth of a second instead of being cut dead, which clicked on a real IIGS.
- Needs 1.25 MB for now: with less memory free it says so and quits, instead of stopping with a red bar.
- Typed commands work again: the parser's word list wasn't loading, so nothing typed was understood (shared engine fix; 0.1 is affected).

## 0.1

- First build: boots to its title screen (Introduction, Begin Game, Credits, Continue Game); the music is the AdLib version's for now, Sierra's own IIGS (AGI) music to come.
- Project started: King's Quest I SCI (1990 remake, version 1.000.051) on the SCI-IIGS engine.
