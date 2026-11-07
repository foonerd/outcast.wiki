# Logging

The core says what it does on its standard error, which systemd keeps in the journal; the plugin logs through Volumio's own logger. Neither ever writes a password, a stream key or a secret key: the status and the log name the server, the mount and the port, never the credential.

## The core's log

On the player, over SSH:

```sh
sudo journalctl -u outcast -f            # follow it
sudo journalctl -u outcast --since "1 hour ago"
sudo journalctl -u outcast -b            # since boot
```

What the lines look like:

```text
outcast: dashboard on port 8020
outcast: icecast: connected to radio.example.org:8000/radio.mp3
outcast: rtmp: waiting: refused: ... ; retry in 8 s
outcast: ts: connection lost: peer stalled: 195093 bytes not taken for 8 s
outcast: hls: origin: https://origin.example.org/radio/ up to date
outcast: reload: 3 workers stopped, 3 started
```

Each uplink's lines are prefixed with its id (`icecast`, `icecast2`, `icecast3`, `lan`, `record`, `srt`, `rtmp`, `ts`, `hls`), so `journalctl -u outcast | grep rtmp:` is one uplink's story.

## The plugin's log

The plugin's lines are in Volumio's own log, prefixed `outcast:`:

```sh
sudo journalctl -u volumio -f | grep -i outcast
```

They say what the page did: a section saved, the uplinks file written, the core told to reload, the title handed over, the tap's preflight and the chain's verification on enable.

## A log report for an issue

Volumio's own way of sharing a player's logs, which carries the plugin's lines and the core's: open `http://<player>/dev` in a browser, write a line under **Send Log or bug report** saying what you were doing, press **Send**, and copy the address the page gives back. Put that address in the issue; nobody has to read a log over your shoulder, and passwords and keys are not in it.

## The status file

`/run/outcast/status.json` is the status the plugin's button reads, rewritten by the core whenever something changes and at least every second while a stream runs. It is the same document the [[Dashboard]] serves as `/status.json`.

```json
{
  "version": "0.1.17",
  "pid": 1234,
  "tag": "outcast",
  "started": 1762552800,
  "updated": 1762553400,
  "ring": { "rate": 44100, "channels": 2, "format": "S16_LE", "one_bit": false, "healed": 0 },
  "segments": 3,
  "bytes": 66584576,
  "lost": 0,
  "title": "Artist - Title",
  "last_error": "",
  "level": { "peak_db": [-6.3, -6.7], "rms_db": [-14.8, -15.6], "at": 1762553400 },
  "dead_air": false,
  "quiet_seconds": 0,
  "uplinks": [
    {
      "id": "icecast", "kind": "icecast", "state": "connected",
      "detail": "radio.example.org:8000/radio.mp3", "since": 1762552810,
      "bytes": 9600000, "reconnects": 0, "dropped": 0, "last_error": "",
      "listeners": 0, "files": 0, "title": "Artist - Title", "silence": false,
      "rtt_ms": 0, "lost_packets": 0, "segments": 0, "pending": 0
    }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `version`, `pid`, `tag` | The core's version and process id; the tap's tag, the name of the rings it follows. |
| `started`, `updated` | Seconds since the epoch: when the core started, when the status last changed. |
| `ring` | The ring being followed: the rate, the channels, the sample format, whether it is one-bit (DSD), how many gaps the reader healed; absent when nothing is playing. |
| `segments`, `bytes`, `lost` | Streams followed so far (one per format), bytes taken from the rings, bytes lost to the reader for falling behind the tap. |
| `title` | The title the player last gave. |
| `last_error` | The last thing that went wrong outside an uplink: a configuration that did not read, a dashboard port that could not be bound. |
| `level` | The newest reading of the tap's meter: peak and RMS per channel in dBFS, and when. |
| `dead_air`, `quiet_seconds` | Whether the programme has been below the dead-air level for the dead-air time, and for how long it has been quiet. |
| `uplinks[]` | One entry per uplink: its id and kind, its state, where it goes, when the state last changed, bytes sent, connections made again, pieces dropped, the last error, listeners (network stream, HLS connections), files written (recording), the title it carries, whether it is carrying its own silence, the SRT round trip and losses, the HLS segments cut and pending. |

## The control socket

`/run/outcast/control.sock` takes one JSON line per connection from the plugin: `{"op":"reload"}` after a save, `{"op":"title","title":"…"}` at each title change. Nothing waits on an answer. It is the plugin's; nothing else needs it.
