# Preserved Podcast Index publisher database: September 19, 2026 reference

This repository preserves one unchanged historical publisher archive for reproducible data verification. It contains source-data documentation and checksums only.

Publisher: **Podcast Index LLC**.

- Publisher documentation and attribution: https://github.com/Podcastindex-org/database
- Original upstream download: https://public.podcastindex.org/podcastindex_feeds.db.tgz
- Preserved historical download: use the `podcastindex_feeds.db.tgz` asset in this repository's `publisher-2026-09-19` release.

The upstream URL is mutable and may now supply a different snapshot. The preserved archive is the complete publisher export, not a course sample or a processed application subset. It contains 4,728,321 feed records and 42 original columns.

The archive's database-member timestamp is **2026-09-19 23:14:21 UTC**. Its UTC date is the historical reference used here. It is not a verified crawl/extraction time. The exact original download time was not logged.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `podcastindex_feeds.db.tgz` | 1,826,808,740 | `b2ddeece6d876c5b2d29725af0e7d644fecbe1100a9c5fb7266a91993488150f` |
| `podcastindex_feeds.db` (after extraction) | 5,094,547,456 | `9ce16024c9ab7d867e7a946f5907787ed41cecca964632f3f1289bac466bc29e` |

Download the archive and `SHA256SUMS.txt` from the release. Verify the archive checksum before extraction, then verify the extracted database checksum. On macOS, `shasum -a 256 FILE` prints a file's SHA-256; on other systems use the equivalent SHA-256 command.

Keep the publisher original unchanged for independent verification. Public publisher metadata can be incomplete, stale or inaccurate; feed records do not establish audience demand, unique-show identity or current availability.
