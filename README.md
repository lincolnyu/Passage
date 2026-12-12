# BookAssist

Turn a plain-text novel into a single-page map that you can step through in time.

Each time step shows the places in the story. Places stay in the same relative positions. Places with nothing happening are faded. Events sit on a place. Travel that happens between places sits on an in-between node, linked by straight arrows. Click a place to read the events and the people involved.

The text you get back stays in the same language as the book.

## Files

| File | What it is |
| --- | --- |
| `schema.md` | The JSON contract (v0.2) |
| `extract.md` | Instructions for an agent that reads the book and writes the JSON |
| `example-tiny-source.txt` | A short story used to try the pipeline |
| `example-tiny.json` | That story already turned into JSON |
| `player.html` | The player. It only reads JSON. It is not generated per book. |

`prototype.html` is an older draft with the example baked in. Use `player.html`.

## Play a story

1. Open `player.html` in a browser.
2. Drop a JSON file onto the page, or click and choose one. Start with `example-tiny.json`.
3. Use the timeline at the bottom, or the ‹ › buttons, to change time.
4. Click a place or a transit node to open its events.

No install and no build. The page is one file.

## Make JSON from a book

Give an agent three things:

1. `schema.md`
2. `extract.md`
3. The novel as plain text, plus a detail level: `coarse`, `normal`, `fine`, or `very-fine`

The agent should return one JSON object and nothing else. For a long book, extract in chunks and merge, reusing the same character and location ids.

Modelling rules the agent must follow:

- Split events that happen one after another into separate time steps.
- Put travel and on-the-way events on intermediate nodes, not on the arrows.
- Do not draw more than one arrow between the same pair. Add an intermediate node instead.
- Positions are relative (`x` and `y` from 0 to 1000), not real geography, unless the text states a direction.
