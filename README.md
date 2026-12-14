# Warhead live missions feed

Mission records for the Warhead app, assembled automatically every 3 hours from public news reports.

- Only allow-listed real news outlets and primary data; no AI-written sites or content farms.
- Every detail quotes its source word for word, and code checks each quote against the article before anything is
  published. Unknown details stay "not published".
- A mission is published only when at least two independent outlets report it. A party's own statement never
  counts as corroboration.
- Events only, after the fact: no live positions, and no air-defence or unit site maps for ongoing wars.

Files: `missions/index.json` lists every mission; `missions/<id>.json` is one mission in Warhead's operation
format 2; `missions/events.json` lists reported air-defence firings, interceptions, systems struck and equipment
losses. Each record names its sources with links.
