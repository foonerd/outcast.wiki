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
  "version": "0.1.32",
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
  "trim_db": 0.0,
  "system": { "cpu_pct": 18.4, "cores": 4, "load1": 0.42, "load5": 0.37, "load15": 0.31,
              "outcast_cpu_pct": 6.3, "encoders_cpu_pct": 4.4, "mem_used_mb": 742, "mem_total_mb": 3891,
              "outcast_rss_mb": 38, "temp_c": 52.3, "uplinks_kbps": 412.0, "net_tx_kbps": 455.0, "net_iface": "eth0" },
  "uplinks": [
    {
      "id": "icecast", "kind": "icecast", "state": "connected",
      "detail": "radio.example.org:8000/radio.mp3", "since": 1762552810,
      "bytes": 9600000, "reconnects": 0, "dropped": 0, "last_error": "",
      "listeners": 0, "files": 0, "title": "Artist - Title", "silence": false,
      "rtt_ms": 0, "lost_packets": 0, "segments": 0, "pending": 0, "cpu_pct": 1.4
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
| `level` | The level as sent (the tap's measurement less the trim), as the core's meter last read it, ten times a second: peak and RMS per channel in dBFS, the highest of every measurement the tap made since the read before, and when. Absent when nothing has been measured for half a second. The [[Dashboard]]'s `/level` sends the same thirty times a second. |
| `dead_air`, `quiet_seconds` | Whether the programme has been below the dead-air level for the dead-air time, and for how long it has been quiet. |
| `system` | The machine, read once a second: the whole player's CPU busy (percent of all cores) and the load averages; Outcast's share (`outcast_cpu_pct`, the core and its encoders) and the encoders' alone; memory used and total in MB, and Outcast's resident memory; the processor's temperature in °C (absent without a sensor); the uplinks' total output and the player's interface output in kbit/s, with the interface's name. Absent for the first second after the core starts. |
| `dead_air_level` | The dead-air floor as set, in dBFS, for the page's meter. |
| `trim_db` | The trim on everything sent out, in dB: 0 when there is none, down to −12 ([[Settings]], Programme level). |
| `since` | What happened since the mark (`at`, seconds since the epoch: the core's start or the dashboard's Clear): `dead_air_events`, `dead_air_seconds`, `dead_air_last`; `reconnects` and `reconnects_by` uplink id; `errors`, `error_last`, `error_last_at`; `cpu_peak`, `outcast_peak`, `temp_peak`, `listeners_peak`; `bytes` carried and `uplinks_kbps_avg`; `lost` and `dropped`; `overs` (the times the programme as sent stood at full scale; measurements there within a second of each other are one); and `events`, the last twenty as `{at, kind, text}` with `kind` one of `dead`, `err`, `ok`, `info`. |
| `played` | The last twenty titles the player showed, oldest first, as `{at, title}`. |
| `dj` | DJ mode as the plugin reports it: `enabled`, the `block` in force and its `block_start`, the `next` block and `next_in` seconds, `yielded` when it stands back for the presenter; null when the plugin has said nothing. |
| `insert` | The insert playing into the stream now, by name; empty when none. `since.inserts` counts them. |
| `uplinks[]` | One entry per uplink: its id and kind, its state, where it goes, when the state last changed, bytes sent, connections made again, pieces dropped, the last error, listeners (network stream, HLS connections), files written (recording), the title it carries, whether it is carrying its own silence, the SRT round trip and losses, the HLS segments cut and pending, and `cpu_pct`, what its encoder cost in the last second as a percent of all cores. |

## The control socket

`/run/outcast/control.sock` takes one JSON line per connection from the plugin: `{"op":"reload"}` after a save, `{"op":"title","title":"…"}` at each title change. Nothing waits on an answer. It is the plugin's; nothing else needs it.
