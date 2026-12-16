# Impostore Calcio — football data

Public distribution repository for the football database used by Impostore Calcio. This repository does not contain the Android application source code.

## Releases

The first release, `data-v1`, is derived from OpenFootballBase `data-1.47.5` (2026-12-16), contains 24,226 playable footballers and uses SQLite schema 1510.

Each release includes `football.db.gz`, `manifest.json`, `manifest.sig` and `sources.txt`. The manifest describes the database and its SHA-256 hashes. The detached signature uses ECDSA P-256 with SHA-256. The application must verify it using its independently trusted public key.

## License and attribution

The derived database is distributed under CC BY-SA 4.0. See [LICENSE](LICENSE) and [ATTRIBUTION.md](ATTRIBUTION.md). Data may be incomplete or inaccurate; no affiliation with clubs, leagues or Wikipedia is implied.
