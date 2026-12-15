# Passage Graph Schema (v0.6)

The JSON an agent produces from a novel, and the only thing the player reads.  
All free-text fields stay in the language of the source text. How to write those fields for a reader who has not read the book is in `extract.md`.

## Top-level object

```json
{
  "meta": {
    "title": "string",
    "language": "string (ISO 639-1, e.g. en, zh)",
    "sourceNote": "optional string"
  },
  "characters": [ Character ],
  "locations": [ Location ],
  "timeFrames": [ TimeFrame ]
}
```

## Character

```json
{
  "id": "string (stable, unique)",
  "name": "string",
  "aliases": ["string"],
  "description": "string | null  // optional: who they are, in a few words",
  "image": "string | null  // added by the user, not the agent"
}
```

- The player shows each person in an event as a chip: a round picture and the name. Hovering over a chip (or tapping it) opens a small card with the name, aliases and `description`.
- `description` is one short phrase, written from what the text says when the character first appears. Nothing that happens later, since the reader may be at any step.
- `image` is an `https://` URL or an embedded `data:image/...` URI. Keep embedded pictures small (about 64–128 px square), as they add to the file size. Without one, or when it fails to load, the player shows the first letter of the name instead.

## Location

Static catalogue of places.

```json
{
  "id": "string",
  "name": "string",
  "description": "string | null  // not shown by the player",
  "parent": "string | null  // id of the location this one is directly inside",
  "relations": [ Relation ]
}
```

- `parent` is optional. A room points to its house, a house to its village. The player draws places that share a top-level parent together, around it.
- Point to the nearest container only, and never in a loop.
- `relations` is optional. Leave it out or use `[]` when the text says nothing about where this place lies.

### Relation

Where the text puts this place compared with another one.

```json
{
  "to": "string  // id of the other location",
  "dir": "N | NE | E | SE | S | SW | W | NW | null  // this place lies <dir> of `to`",
  "distance": "adjacent | near | far | very-far | null",
  "quote": "string  // the words in the text this comes from"
}
```

- At least one of `dir` and `distance` is set.
- `{ "to": "loc_village", "dir": "N" }` on the forest means the forest is north of the village.
- State each pair once, on either place. The player reads it both ways.
- `distance` is rough: `adjacent` (next door, in sight), `near` (a short walk, within the day), `far` (days of travel), `very-far` (another country, weeks away).
- The player uses relations as hints for where to draw places. They are not shown.

## TimeFrame

One step of the story, shown as one button on the timeline.  
Each frame is one snapshot of where things happen. Sequential events in different places go in successive frames.

```json
{
  "id": "string",
  "label": "string  // timeline button text, e.g. 'Day 2 – the ambush'",
  "order": "number",
  "summary": "string | null  // one sentence; shown as the timeline tooltip",
  "nodes": [ Node ],
  "edges": [ Edge ]
}
```

### Node (appears inside a time frame)

```json
{
  "id": "string  // unique within the time frame",
  "type": "location | intermediate",
  "refId": "string | null  // points to global locations[] when type=location",
  "label": "string",
  "events": [ Event ]
}
```

- `location` nodes use a global location id as `refId`.
- Nodes have no position. The player lays out the map itself. Older files (v0.2) may still have `x` and `y`; they are ignored.
- `intermediate` nodes are used for **all** transit events and for mid-way encounters that have no named place.  
  Do not put events on edges.

### Edge (simple connector only)

```json
{
  "id": "string",
  "from": "string  // node id",
  "to": "string    // node id"
}
```

Edges are plain directional or undirected connectors between nodes.  
They carry **no events**. Multiple edges between the same pair are avoided; use intermediate nodes instead.

### Event

```json
{
  "id": "string",
  "order": "number  // 1, 2, 3… in time order across the whole frame",
  "summary": "string  // headline: who does what",
  "detail": "string | null  // context, motivation, consequence",
  "characterIds": ["string"],
  "timeHint": "string | null  // relative time, e.g. 'the next morning'"
}
```

Many-to-many: an event lists the characters involved.  
`order` lets the player show sequence even when several events share a frame.

## Hard modelling rules

- All transit and on-the-way events live on `intermediate` nodes, never on edges.
- Do not put more than one edge between the same pair of nodes; add an intermediate node instead.
- Character images are optional and only used when the user supplies them.

## Minimal validation notes

- Every `refId` must exist in `locations`.
- Every `parent` must be the id of another location.
- Every relation `to` must be the id of another location.
- Every edge `from`/`to` must match a node id in the same time frame.
- Events appear only inside nodes.
