# catalog-redirect

Sends every visit to `catalog.commamusic.com` to the Comma catalog at https://commamusic.com/catalog/. Old SourceAudio album links for the albums on the home page open the matching album; every other old link opens the catalog's front page.

- **Hosting:** GitHub Pages, branch `main`, folder `/`. `CNAME` holds the address. `404.html` is the same page as `index.html`; it catches every old address.
- **DNS (Bluehost, Zone Editor):** `catalog` CNAME should be `commamusic.github.io`.
- **To undo:** before 2026-12-24 the record was `catalog` CNAME `web3.sourceaudio.com`, TTL 14400 (SourceAudio).
