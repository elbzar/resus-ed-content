# ResusED content

Clinical content for the ResusED Android app, served as one JSON file.
The app checks this repo at open, downloads `content.json` when its
`contentRevision` is newer than the copy on the device, and works fully
offline on the last saved (or bundled) copy.

## Adding a topic

1. Add a card object to `cards` in `content.json` (title, subtitle,
   source, status, keywords, icon, iconColor, iconBackground, sections
   with title + items). No app code change is needed; the complaints
   list, tiles, card screen and search read the data as-is.
   Icon names the app can draw: heart, lungs, abdomen, head, fever,
   trauma, poison, faint, seizure, bleed (unknown names fall back to a
   pulse line). Colors are `#AARRGGBB` or `#RRGGBB`.
2. Doses go in `doses` with a formula rule: either
   `{"fixed": "1", "note": "..."}` or
   `{"perKg": 0.01, "cap": 1, "decimals": 2, "note": "..."}`,
   under `all`, or separate `child` / `adult` rules.
3. Bump `contentRevision` by 1 and update `contentVersion`.
   The app only downloads when the revision increases.
4. Commit and push to `main`. Devices pick it up on next open.

Every card and dose must carry its source. Content is reviewed and
approved by Dr. Osama Youssef before it is published here.
