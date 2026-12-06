# Usage

## Wrapper Commands

```text
yt-pl-sync             Synchronize the current directory
yt-pl-sync --update    Pull the latest published Docker image
yt-pl-sync --find      Find configs below the current directory and sync each
yt-pl-sync --help      Show command help
```

`--find` searches recursively for `.yt-playlist-sync-mp3.config` files. Run it
from a directory containing multiple playlist directories to update them in
one pass.

## Configuration

Each synchronized directory contains this file:

```text
.yt-playlist-sync-mp3.config
```

Its contents are a single playlist URL:

```text
purl=https://www.youtube.com/playlist?list=...
```

To use a different playlist, delete the configuration file and run the tool
again, or replace the URL after `purl=`.

## Synchronization Behavior

1. The tool reads the configured playlist, or prompts for one on first use.
2. It scans `*.mp3` files in the current directory with ffprobe.
3. It compares their embedded `purl` tags with the playlist entries.
4. It downloads entries that are not already represented by an MP3.

Synchronization is additive: files are downloaded when missing, but MP3 files
are not removed when an entry disappears from the playlist. MP3 files without
a readable `purl` tag are skipped during comparison and may therefore be
downloaded again.

## Troubleshooting

- **Missing executable:** install the named dependency and verify it is in
  `PATH`.
- **Playlist cannot be loaded:** verify the URL and access permissions. Delete
  or edit `.yt-playlist-sync-mp3.config` if it contains the wrong URL.
- **An entry downloads again:** inspect whether the existing MP3 has a `purl`
  metadata tag; files created outside this tool may not have one.
- **One video fails:** the tool reports the error, skips that entry, and
  continues. Run it again to retry.

Only download media you have permission to access and store. Use of YouTube and
yt-dlp remains subject to their applicable terms and local law.
