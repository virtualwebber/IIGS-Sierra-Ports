# Space Quest I enhanced (IIGS) changelog

## Playable demo

- The game itself on the SCI1-IIGS engine, replacing the slideshow: the whole intro, then the Arcada's first
  rooms.
- Skip the introduction: click during the intro for Sierra's skip / watch / restore dialog.
- Walk Roger with the mouse, with Sierra's own path-finding.
- The icon bar (move the pointer to the top of the screen), the inventory and the control panel.
- Save and restore through Apple's Standard File dialogs; restart and quit.
- The intro's theme plays as the MT-32 plays it, streamed from disk in time with the game.
- Room 4's music and sound effects play (MT-32 renders and SQ1's own digital samples). Other rooms are silent for now.
- Faster: room 4 with Roger walking went from 114 to about 45 ms a game cycle at 12 MHz.
- Windows, dialogs, the inventory and the icon bar in their own greys on every screen; the pointer in black, white
  and grey.
- Roger's hair, face and shirt keep their colours wherever he walks in rooms 3-5.
- No more wrong-colour flashes between pictures, and no whole-screen blink when the countdown starts.
- No more ghosts or missing body parts as Roger walks past things, and no actors vanishing when the countdown box
  moves sides.
- The pointer no longer flickers.
- No more stops when loading a script after the intro or leaving room 4: the game kept too many files open.
- The game clock runs on the IIGS's sound chip timer, so timed scenes play at the right speed.

## Demo (slideshow)

- A slideshow demo of the SCI1 (VGA) work: the four intro pictures and a tour of twelve screens from the game,
  converted to the IIGS's super hi-res (16 palettes of 16 colours, chosen on the PC).
- SQ1's intro theme as the MT-32 plays it, rendered on the PC and streamed from disk, looping back to the song's
  own loop point as the game does.
- Any key or click shows the next picture; Esc quits. Runs on a 12 MHz IIGS with 4 MB.
