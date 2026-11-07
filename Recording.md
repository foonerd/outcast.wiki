# Recording

Whatever the player plays, written to files in a folder of the player: FLAC, WAV, MP3, AAC, Opus or Ogg Vorbis, a file per track named by the moment and the title, or one file per stream from play to stop; at the player's own rate and channels with every bit kept, or at a rate and channels of your own.

## Fields

| Field | What it takes |
| --- | --- |
| Recording | On or off. |
| Folder | Where the files go. `/data/INTERNAL/outcast/recordings` unless set otherwise: under `/data/INTERNAL/outcast` the files are on the player's own storage and reachable over the player's network share (the `INTERNAL` share). An absolute path, starting with `/`. In this release the core may write under `/data/INTERNAL/outcast` only (its unit keeps the rest of the file system read-only), so a folder elsewhere, a mounted NAS included, ends in an `error` with the reason; a release that opens other folders is on the way. |
| Settings | FLAC as played keeps every bit of what the player plays at its own rate; the others for smaller files or a fixed rate. The whole list is on [[Settings]]. |
| Advanced | The codec (FLAC, WAV, MP3, AAC, Opus, Ogg Vorbis), the bitrate (for the lossy ones), the sample rate (0 for the player's own, nothing resampled) and the channels (the player's own, stereo, mono). |
| Files | A file per track starts a new file at every title the player shows; one per stream runs from play to stop. |
| Title in the file name | Name each file by the moment it begins and the title the player shows. |

## The files

| Setting | File name |
| --- | --- |
| A file per track, title in the name | `2026-11-07 21-38-07 - Artist - Title.flac` |
| A file per track, no title | `2026-11-07 21-38-07.flac` |
| One file per stream | `2026-11-07 21-38-07.flac`, from play to stop; a format change on the player (a new rate) starts a new file, since one file holds one format |

The moment is the player's local time. With "as played" the file is at the stream's own rate and width: a 96 kHz track gives a 96 kHz FLAC, a CD rip a 44.1 kHz one. A rate that is set converts in the core without loss of anything but the resampling itself.

## What the status says

`recording (path of the current file)` while a file is open, the count of files written beside it; `idle` when the player is silent and keep-alive is not a thing recording does (a recording never writes silence of its own). A folder that cannot be written is an `error` with the reason, and the uplink tries again when playback next starts.

## Where to find them

On the player's network share, the folder `INTERNAL/outcast/recordings` unless set otherwise; or over SSH under `/data/INTERNAL/outcast/recordings`. A different folder under `/data/INTERNAL/outcast` has to be writable by the `volumio` user, which the core runs as.
