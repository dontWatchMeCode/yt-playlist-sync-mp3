# YT Playlist Sync MP3

Keep a local directory synchronized with a YouTube playlist by downloading new
playlist entries as MP3 files.

The project uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) for playlist and
audio downloads, and FFmpeg for conversion and metadata inspection. It runs from
the published Docker image or as a native Nim executable.

- [Install](docs/install.md): the wrapper script, the Docker image directly, or a native build.
- [Usage](docs/usage.md): wrapper commands, configuration, synchronization behavior, and troubleshooting.

## License

Licensed under the [MIT License](LICENSE).
