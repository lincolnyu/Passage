# Passage

Turn a novel into a map you can step through in time.

Each time step shows the places in the story. Places stay in the same relative positions. Places with nothing happening are faded. Events sit on a place. Travel that happens between places sits on an in-between node, linked by straight arrows. Click a place to read the events and the people involved.

The text you get back stays in the same language as the book.

## Files

| File | What it is |
| --- | --- |
| `agent/schema.md` | The JSON contract (v0.2) |
| `agent/extract.md` | Instructions for an agent that reads the book and writes the JSON |
| `examples/example-tiny-source.txt` | A short story used to try the pipeline |
| `examples/example-tiny.json` | That story already turned into JSON |
| `player.html` | The player. It only reads JSON. It is not generated per book. |

## Play a story

1. Open `player.html` in a browser.
2. Drop a JSON file onto the page, or click and choose one. Start with `examples/example-tiny.json`.
3. Change time with the timeline, the ‹ › buttons, or the arrow keys. The timeline runs down the left on a wide screen and along the bottom on a tall one (a phone).
4. Each time step zooms to fit the places where something happens and opens the place with the first event. The open place is pink.
5. Click any place or transit node to open its events. Drag to pan. Scroll or pinch to zoom. The ⤢ button (or `0`) fits the active places again, and `Esc` closes the panel.

No install and no build. The page is one file.

## Make JSON from a book

Give an agent three things:

1. `agent/schema.md`
2. `agent/extract.md`
3. The novel as plain text, plus a detail level: `coarse`, `normal`, `fine`, or `very-fine`

The agent should return one JSON object and nothing else. For a long book, extract in chunks and merge, reusing the same character and location ids.

Modelling rules the agent must follow:

- Split events that happen one after another into separate time steps.
- Put travel and on-the-way events on intermediate nodes, not on the arrows.
- Do not draw more than one arrow between the same pair. Add an intermediate node instead.
- Positions are relative (`x` and `y` from 0 to 1000), not real geography, unless the text states a direction.
