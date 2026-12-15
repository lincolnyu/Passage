# Passage

Turn a novel into a map you can step through in time.

Each time step shows the places in the story. Places stay in the same position in every step. Places inside the same place (rooms of one house) are drawn around it in a shaded box. Other places with similar names sit together, and places the story often travels between are drawn closer. When the text says where one place lies from another (north of, a day's ride from), the map follows that roughly. Places with nothing happening are faded. Events sit on a place. Travel that happens between places sits on an in-between node, linked by straight arrows. Click a place to read the events and the people involved.

The text is written for someone who has never read the book, and stays in the same language as the book.

## Files

| File | What it is |
| --- | --- |
| `agent/schema.md` | The JSON contract (v0.6) |
| `agent/extract.md` | Instructions (v0.6) for an agent that reads the book and writes the JSON |
| `examples/example-tiny-source.txt` | A short story used to try the pipeline |
| `examples/example-tiny.json` | That story already turned into JSON |
| `player.html` | The player. It only reads JSON. It is not generated per book. |

## Play a story

1. Open `player.html` in a browser.
2. Drop a JSON file onto the page, or click and choose one. Start with `examples/example-tiny.json`.
   Or open it by address: `player.html?src=books/my-book/book.json` (relative to `player.html`, or a full URL). This needs the files served over http, for example `python -m http.server` in this folder, then `http://localhost:8000/player.html?src=...`; browsers do not let a page opened from disk fetch files. Picture paths in a book opened this way are looked for next to the JSON first, then next to `player.html`. In a picked or dropped file they are relative to `player.html`.
3. Change time with the timeline, the ‹ › buttons, or the arrow keys. The timeline runs down the left on a wide screen and along the bottom on a tall one (a phone).
4. Each time step zooms to fit the places where something happens and opens the place with the first event. The open place is light brown.
5. The event you are reading has a paper-coloured background in the panel. Its ‹ › buttons (or `,` and `.`) go to the previous or next event in story order, moving to the right place and on into the next time step.
6. Click any place or transit node to open its events; its first event becomes the one you are reading. After you click a place, the timeline marks the other steps it is in: a solid dot where something happens there, a hollow dot where the story only travels to or from it. Drag to pan. Scroll or pinch to zoom. The ⤢ button (or `0`) fits the active places again, and `Esc` closes the panel.
7. **All places** (top of the timeline, or `Home`) shows every place at once. The darker the blue, the more time steps have events there, and the badge gives the number. Click a place to list every step it is in, then click a step or an event to go there.
8. Each event lists its people as chips: a picture (or the first letter of the name) and the name. The people seen most so far come first. When there are more than five, the rest fold into "+N"; click it to show them all. Hover over a person, or tap them, for a card with their aliases, a short description, and First, ‹ Previous and Next › buttons that jump to their first event and to their events just before and after this one, with their card open again there.

No install and no build. The page is one file.

## Make JSON from a book

Give an agent three things:

1. `agent/schema.md`
2. `agent/extract.md`
3. The novel as plain text, plus a detail level: `coarse`, `normal`, `fine`, or `very-fine`. The level sets how many story beats are captured, from turning points only (`coarse`) to every beat (`very-fine`). Each event reads the same way at every level: a headline plus a few sentences of context.

The agent should return one JSON object and nothing else. For a long book, extract in chunks and merge, reusing the same character and location ids. With each chunk, pass the JSON so far, which characters have already been introduced, and a short story so far.

Main rules the agent follows (details in `agent/extract.md`):

- Write so a stranger can follow: name people, introduce each character when they first appear, and say why things happen.
- Use only the text read so far. No outside knowledge of the book and no hints of what comes later.
- Split events that happen one after another in different places into separate time steps.
- Put travel and on-the-way events on intermediate nodes, not on the arrows.
- Do not draw more than one arrow between the same pair. Add an intermediate node instead.
