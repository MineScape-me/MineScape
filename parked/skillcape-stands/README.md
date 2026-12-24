# Skillcape stand positions

Saved positions for the skillcape stands at the Grand Exchange, kept here until they are wanted.

`dialogue/regions/grand_exchange/skill_capes.json` has 26 stands. All of them have empty `locations` at the moment, so
none of them appear in the game. `positions.json` has a position for 23 of them, one for each skill.

These three have no saved position:

- CabbageGod
- TUiZ
- Routhless

## Not loaded by the server

The server only reads the `.json` files under `dialogue/regions/`, and `/dialogue pull` only takes files from there.
Keep this folder outside `dialogue/`: the workflow that updates `dialogue/paths.txt` lists every `.json` under it.

## Putting the stands back

Each entry in `positions.json` has:

- `npcNodeId`: the id of the stand's node in `skill_capes.json`
- `title` and `traits`: which stand it is, to check against
- `location`: x, y, z, yaw, pitch

For each entry, find the node with that id in `skill_capes.json` and put the location in its `locations` list:

```json
"locations": [
  "434.50, 67.00, -600.50, -160.35, 0.00"
]
```

The stands appear after the change is on `main` and the server has run `/dialogue pull`.
