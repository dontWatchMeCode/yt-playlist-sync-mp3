# Install

## Quick Start

### Requirements

- Docker
- Bash and standard Linux command-line tools

Install the wrapper script from a cloned copy of this repository:

```sh
mkdir -p ~/.local/bin
install -m 755 scritps/yt-pl-sync ~/.local/bin/yt-pl-sync
```

Ensure `~/.local/bin` is in your `PATH`, then create or open a directory that
will contain only the playlist's MP3 files:

```sh
mkdir -p ~/Music/my-playlist
cd ~/Music/my-playlist
yt-pl-sync
```

On the first run, enter the playlist URL when prompted. The tool saves it in
`.yt-playlist-sync-mp3.config`, downloads the playlist, and reuses that URL on
future runs.

> [!WARNING]
> Before starting Docker, the wrapper lists all non-MP3 files below the current
> directory, except its configuration file, and offers to delete them. Answer
> `n` unless the directory is dedicated to this tool and those files are safe
> to remove.

## Run Docker Directly

The wrapper is optional. To run the published image directly in the current
directory:

```sh
docker run \
  --user "$(id -u):$(id -g)" \
  --init -it --rm \
  -v "$PWD:/mnt/vdata" \
  ghcr.io/dontwatchmecode/yt-playlist-sync-mp3:latest \
  yt-dl-pl-sync
```

This direct command does not perform the wrapper's non-MP3 cleanup check.

To build and run the image locally:

```sh
docker build -t yt-playlist-sync-mp3 .
docker run \
  --user "$(id -u):$(id -g)" \
  --init -it --rm \
  -v "$PWD:/mnt/vdata" \
  yt-playlist-sync-mp3 \
  yt-dl-pl-sync
```

## Native Build

### Requirements

- Nim 2.x
- GNU Make
- yt-dlp
- FFmpeg and ffprobe

Build the optimized executable:

```sh
mkdir -p bin
make build
```

Install it for the current user:

```sh
mkdir -p ~/.local/bin
install -m 755 bin/main ~/.local/bin/yt-dl-pl-sync
```

Run it from the playlist's destination directory:

```sh
mkdir -p ~/Music/my-playlist
cd ~/Music/my-playlist
yt-dl-pl-sync
```

The native executable checks that `yt-dlp`, `ffmpeg`, and `ffprobe` are
available in `PATH` before downloading anything.
