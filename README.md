# Snowflake Catch

A small one-screen arcade game for the browser, published on Forkomos. Slide a mitten along the snow to catch falling snowflakes, grab the gold stars and stay away from the icicles.

![A red mitten catching snowflakes under a night sky](media/cover.png)

## How to play

- **Move:** drag on a touch screen, move the mouse, or use the ← → keys (A and D work too).
- **Snowflake:** 1 point. Every 5 catches in a row raise the multiplier, up to x5. Letting a snowflake reach the ground resets it.
- **Gold star:** 5 points, times the multiplier.
- **Icicle:** costs one of your three hearts. The run ends when they are gone.
- **Pause:** the button in the corner or P. **Sound:** the note button or M.

Everything falls faster and more often for the first minute and a half, then stays at full speed.

## Run it on your computer

The game is plain HTML, CSS and JavaScript in one file, with no build step. Open `game/index.html` in a browser, or serve the folder:

```
python3 -m http.server --directory game
```

## What is in this repository

| Path | What it is |
|---|---|
| `game/index.html` | The whole game. This folder is what gets published |
| `media/` | The cover image and the preview video for the game's page |
| `RECIPE.md` | How the game was made and how to change it |
| `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` | The platform's rules for AI coding tools, from the starter template |

## License

GPL-3.0 (see `LICENSE`). All drawings are made by the game's own code and the sounds are generated in the browser, so there are no outside assets.
