# Timetable versions captured

Each weekly GTFS Schedule release is stored as an immutable `feed_version` (download date +
SHA-256 prefix) in the Hugging Face dataset (ADR-005). New rows are appended by
`static_snapshot.yml`.

| feed_version | captured (UTC) |
|---|---|
| 20261021_b1608bd3 | 2026-10-21 08:35 (local snapshot; uploaded 2026-10-25) |
| 20261025_e5879f00 | 2026-10-25 05:08 |
| 20261106_b8d4978a | 2026-11-10 06:30 (manual; DTP republished 2026-11-06, trip ids rotated) |
| 20261114_424be6c9 | 2026-11-15 10:58 |
| 20261120_e47c585e | 2026-11-21 11:07 |
| 20261128_8c5c477b | 2026-11-28 11:51 |
| 20261204_20471d23 | 2026-12-05 12:00 |
| 20261211_f6a6d8f6 | 2026-12-11 19:40 |
| 20261218_22cda7fd | 2026-12-19 09:17 |
| 20261225_66913a48 | 2026-12-26 10:05 |
