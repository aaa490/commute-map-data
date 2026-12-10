# App-bundled OpenStreetMap data

This folder holds the databases that are bundled inside the commute app (iOS), offered here in unrestricted,
machine-readable form as required by section 4.6 / 4.7(b) of the Open Database License.

- `signal-nodes.json` — positions of traffic signals in Japan (OpenStreetMap `node[highway=traffic_signals]`).
  The `data` field is a base64 string of delta-encoded integer pairs (lat, lon) × 100000.
- `demo-town.json` / `demo-routes.json` — a fictional sample town placed over the open sea (around 30°N 145°E).
  Its road and river shapes were stitched together from OpenStreetMap data of several real towns and moved,
  so it is not any real place. The "home" and "work" points are fictional.

No trip records, personal locations or other personal information are included.

Map data © OpenStreetMap contributors, available under the Open Database License (ODbL) 1.0.
https://www.openstreetmap.org/copyright ・ https://opendatacommons.org/licenses/odbl/1-0/

---

アプリ（iOS）に入れてある OpenStreetMap のデータです（ODbL 1.0 の 4.6・4.7(b) に従い、鍵の無い形で置いています）。
信号の位置と、海の上の架空の町の見本だけで、走行の記録・個人の場所・個人の情報は入っていません。
