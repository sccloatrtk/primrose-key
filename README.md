# primrose-key

Static host for the **public** half of the Tesla virtual key used by Home Assistant
on `primrose.ngutech.net`.

- Served by GitHub Pages from `docs/` (`.nojekyll` keeps the `.well-known` dotdir).
- The only published object: `/.well-known/appspecific/com.tesla.3p.public-key.pem`
- The matching **private** key never leaves Home Assistant (`config/tesla_fleet.key`).
  It is never stored in this repo and `.gitignore` blocks `*.key`.

Replacing the key: overwrite the `.pem`, commit, push. Pages redeploys in ~1 minute.
