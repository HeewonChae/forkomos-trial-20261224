## Tools

Claude Code with Claude Fable 5.2 and Claude Opus 5.6; headless Chrome for testing and for capturing the cover image and preview video.

## Concept

Snowflake Catch is a one-screen winter arcade game. A red mitten slides along the snow and catches whatever falls from a night sky: snowflakes for points, gold stars for a bonus, and icicles that must be dodged. It aims for a calm first few seconds that anyone understands without reading, then a steady climb into a busy, slightly frantic scramble. A run is short, and the only goal is to beat your own best score.

## Ideas

The brief was "a simple web game", so the design stayed with one verb: move left and right. The multiplier is the one extra rule. Without it, a missed snowflake cost nothing and the safest play was to stand still; now every five catches in a row raise the multiplier (up to x5) and a snowflake that reaches the ground resets it, so the player is pulled toward risky catches next to icicles.

Losing a heart for a missed snowflake was dropped: it punished beginners in the first seconds and made runs end for reasons that felt unfair. Only icicles take hearts.

The game does not use the platform's save script or leaderboard, so anyone can play without signing in; the best score is kept in the browser. A weekly leaderboard is the natural next step for a fork. Others: a heart pickup, wind that pushes the drops sideways, or a rare big snowflake that needs two catches.

## Game flow

The title screen explains the rules in three lines. A tap, a click, Space or Enter starts a run with three hearts. The mitten follows the finger or the mouse, or moves with the arrow keys.

Drops fall from the top of a lane: a snowflake is 1 point, a gold star is 5, both times the current multiplier. When the multiplier goes up, the new value pops up large above the mitten for a moment and fades. An icicle that touches the mitten removes a heart, resets the multiplier and shakes the screen. Over the first 90 seconds the drops come more often (from one every 0.85 s to one every 0.3 s), fall faster (from 3.4 s to 1.45 s top to bottom) and more of them are icicles (from 14% to 40%). After that the difficulty stays at its peak.

When the last heart is gone the run ends, the score and the best score are shown, and the same button starts again. The game pauses with the pause button or P, and by itself when the tab is hidden.

## Implementation tips

Everything is in `game/index.html`. The `TUNE` object at the top of the script holds every number that shapes the game (lives, spawn and fall times, icicle share, star value, multiplier steps), so start there.

Positions are stored as fractions of the play lane, not pixels: a drop's `x` and `y` and the mitten's `mittX` run from 0 to 1. `layout()` measures the window on every resize and each frame turns the fractions into pixels. That is why turning a phone, resizing the window or entering fullscreen never disturbs a run. Keep new objects in the same units.

A very wide window would make the mitten travel much farther than on a phone, so the lane is capped at 1.3 times the window's height (`fieldRatio`) and centered. The sky, the far snow and the ground still cover the whole window, and pine trees fill the space beside the lane. Object size comes from `L.unit`, 7.5% of the window's shorter side, clamped so that things stay readable on a small phone and do not become huge on a monitor.

The fall time is the same in every window shape because speed is a fraction of the height per second. The catch box is generous for snowflakes and stars and tight for icicles (`reach` in `update()`), which makes close dodges feel fair.

The multiplier pop-up (`drawMultiPop()`) is drawn on the canvas so it can follow the mitten. It always shows the current multiplier, so losing the streak hides it at once instead of leaving an old number on screen; `multiPopSeconds` in `TUNE` sets how long it lasts.

The score, hearts and buttons are HTML elements over the canvas, and the title, pause and game-over screens are one overlay whose text changes. One function, `primary()`, handles "go on" for the button, a tap, Space and Enter, and ignores a second press within a short time, so a frantic tap at the moment of losing does not restart the game unseen. Buttons give up keyboard focus right away, otherwise Space would press the last button used.

Sound is a few oscillator beeps made with Web Audio and starts only after the first press, as browsers require. The best score and the mute choice use `localStorage` inside `try` blocks, so the game still plays where storage is blocked.
