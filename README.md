# roj10-packs

Question packs for the Roj10 (रोज10) app, published by Arineera Ventures LLP.

This repository is served at **https://packs.etudebox.com** by GitHub Pages.
Installed apps read `https://packs.etudebox.com/v1/index.json` once a day, so:

- **Never rename or move `v1/index.json`.** Old copies of the app on players' phones would stop getting questions.
- **Never remove the `CNAME` file.** It ties the site to packs.etudebox.com.
- A pack file is never edited in place. Publish it with a higher version number, and update its entry in the index.
  The app checks each pack's SHA-256 checksum, so a hand-edited pack without a new checksum is rejected.

## Layout

| Path | What it is |
|---|---|
| `v1/index.json` | Which packs exist, with version, size, checksum and address; retired questions; where reports go |
| `v1/packs/*.r10` | The question packs, compressed and encrypted (AES-256-GCM). Only the app can open them. |

Packs are locked and published from the app project with `node scripts/publish-pack.mjs <pack.json> --push`,
never by hand. The key is not in this repository.

Privacy: the app only downloads these files; nothing about a player is sent here.
Policy: https://etudebox.com/roj10/privacy.html
