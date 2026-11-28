# Travel Map (public version)

A travel map anyone can use. Each visitor picks a home city, adds trips, ranks places and keeps a wishlist.
Everything is saved in the visitor's own browser; nothing is sent to a server.

## Put it online (free)
Upload this whole folder (index.html plus the `data` folder) to any static host:
- **GitHub Pages**: create a repository, upload the files, then Settings → Pages → deploy from the main branch.
- **Netlify**: drag the folder onto app.netlify.com/drop.
- **Cloudflare Pages**: create a project and upload the folder.

Opening index.html straight from disk won't work (browsers block it reading the map data). To try it locally, run
`py -m http.server 8000` (Windows) or `python3 -m http.server 8000` in this folder and open http://localhost:8000.

## How visitors use it
- **Home city**: asked on the first visit. Every trip starts and ends there. Change it at the bottom of the My Travels panel.
- **+ Add a trip** (top right): type each stop and pick it from the list.
- **Export** (bottom of My Travels): downloads `travel-map-backup-YYYY-MM-DD.json` with home city, trips, wishlist and rankings.
- **Import**: loads a backup file and replaces what's in this browser. Also accepts a plain trips.json (`{ "trips": [...] }`).

Browser storage can be wiped (clearing site data, private windows), so remind people to export now and then.
To move to another device or browser: Export on one, Import on the other.

## Backup format
    {
      "app": "travel-map", "version": 1,
      "home": { "name": "London", "lat": 51.5, "lng": -0.12, "iso": "GB", "country": "United Kingdom" },
      "trips": [ { "id": "...", "name": "...", "start": "2026-05-01", "end": "2026-05-10",
                   "stops": [ { "name": "Rome", "lat": 41.9028, "lng": 12.4964, "iso": "IT" } ], "note": "" } ],
      "wishlist": [ ... ],
      "rankings": { "countries": { "S": ["IT"] }, "cities": { ... } }
    }

Map data: Natural Earth (public domain). Flags: flag-icons (MIT, see data/flags-LICENSE.txt).
