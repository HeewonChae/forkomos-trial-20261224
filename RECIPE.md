## Tools

Claude Code with Claude Opus 5.6.

## Concept

A test page, not a game. It shows what a game inside the FORKOMOS player can read from a phone's tilt sensors and from a gamepad, so the platform can be checked on real devices.

## Game flow

Press Enable tilt. On an iPhone a prompt asks for permission; on Android none appears. The page then prints the orientation and motion readings and moves a dot the way the phone is tilted. Connect a gamepad and press any button on it: the page lists its name, the pressed buttons and the stick values. Vibrate tries the rumble motor.

## Implementation tips

Everything is in `game/index.html`. Tilt readings arrive only over https. The axes are corrected with `screen.orientation.angle` so the dot moves the same way when the phone lies on its side.
