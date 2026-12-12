# BookAssist Graph Schema (v0.2)

Compact JSON structure produced by agents from plain-text novel input.  
Output language matches input language. All free-text fields (names, summaries, labels) stay in the source language.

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
  "image": "string | null  // user-supplied URL or null"
}
```

## Location

Static catalogue of places (relative layout is per time frame).

```json
{
  "id": "string",
  "name": "string",
  "description": "string | null"
}
```

## TimeFrame

One slice of the story (playable on the bottom timeline).  
Prefer splitting sequential events into successive time frames so each frame is a coherent spatial snapshot.

```json
{
  "id": "string",
  "label": "string  // e.g. 'Day 1', 'Chapter 3', 'Year 3'",
  "order": "number",
  "summary": "string | null",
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
  "x": "number  // relative position 0–1000",
  "y": "number  // relative position 0–1000",
  "events": [ Event ]
}
```

- `location` nodes use a global location id as `refId`.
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
  "order": "number  // chronological order inside the time frame (1, 2, 3…)",
  "summary": "string  // short, in source language",
  "detail": "string | null",
  "characterIds": ["string"],
  "timeHint": "string | null"
}
```

Many-to-many: an event lists the characters involved.  
`order` lets the player show sequence even when several events share a frame.

## Positioning rules (for the agent)

- Relative only. Do not invent real geography.
- If the text says “A is north of B”, place A above B.
- Otherwise spread nodes so they do not heavily overlap.
- Intermediate nodes sit roughly between the two related locations.

## Hard modelling rules

- Prefer finer time frames over packing sequential events into one frame.
- All transit / on-the-way events live on `intermediate` nodes, never on edges.
- Avoid multiple edges between the same pair of nodes; introduce an intermediate node instead.
- Character images are optional and only used when the user supplies them.

## Minimal validation notes

- Every `refId` must exist in `locations`.
- Every edge `from`/`to` must match a node id in the same time frame.
- Events appear only inside nodes.
