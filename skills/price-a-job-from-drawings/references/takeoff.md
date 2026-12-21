# Measuring drawings in Assemble

## Before you measure

- Look first: `get_page_image` (use `crop` to zoom) and `get_page_text` for room names, tags and dimensions.
- **Coordinates.** A `crop` is given in pixels of the full sheet image. Points you pass alongside a crop are pixels of the *cropped* image (its top-left is 0,0). If some fall outside it but all fit the full sheet, Assemble reads every point as full-sheet pixels and warns you: check the shapes on the image. If they fit neither, it refuses them.
- **One trade per sheet copy.** Ask the user to duplicate the sheet in the app once per trade and rename each copy (for example "A-101 Ground Floor: Drywall"). Find the copies with `list_drawings`, check each has a scale, and measure each trade only on its copy.

## Which tool

| Measuring | Tool | Notes |
|---|---|---|
| Room floor area | `preview_detect_room` | One point inside the room, or its printed label |
| Walls, runs, skirting, fascia | `preview_measurements` (lines or polylines) | Add `height` to turn length into wall area |
| Slabs, decks, roofs | `preview_measurements` (areas or rectangles) | `depth` gives volume; `pitch` ("30" or "6:12") adjusts roof area |
| Doors, windows, fixtures | `preview_count_text` | Counts printed tags such as "D1", including beams and sockets. Crop to leave out schedules and legends, then check every tag in the schedule was counted or measured |
| More than a few groups at once, or a takeoff from another tool | `preview_takeoff_import` | See the importing-a-takeoff skill |

Measure into the template's groups (`group_id` or `group_name`) so quantities land on the right estimate rows. Name shapes clearly ("North wall", "Bedroom 2"). Assemble snaps points to the drawing's linework; check the preview image before applying.

## Save calls and tokens

- Put every shape for one group on one sheet in a single `preview_measurements` call (up to 200 shapes). Never one call per shape.
- Previews return a short summary by default. Ask for `detail: "full"` only when you need every point back, and set `image: false` once you've checked a sheet and are adding more of the same.
- If the user has said to go ahead without asking, pass `apply_now: true` and skip the separate `apply_change` call.
- Pass `height`, `depth` and `pitch` on every call into a group. Left out, a shape copies them from another shape in the same group on that sheet, which can mix pitched and unpitched areas.

## Groups and shape types

- An empty group takes any shape type. A template row priced per m² or SF can be measured as lines with a `height`: the group switches to lines on the first shape.
- Once a group has shapes, its type is fixed. To change it, delete its shapes with `preview_measurements_edit` (`delete_groups`), then measure again.

## Fixing mistakes

- `list_measurements` lists every shape with its id, sheet, group, quantity and dimensions. Filter by `page_id` or `group_name`.
- `preview_measurements_edit` moves points, renames, moves shapes to another group, changes or clears height, depth, multiplier and pitch, marks deductions, and deletes by id or by group. Never add a duplicate shape to "correct" a total.

## Limits to tell the user about

- **Open sheets don't refresh.** Shapes you add or change appear for anyone with the sheet open after they reload it.
- **You see an image, not line styles.** If wall types are shown by colour, hatch or dash, ask the user which is which rather than guessing.
