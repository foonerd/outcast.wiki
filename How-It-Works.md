# How it works

Outcast Uplink is three parts on the player: the tap in the audio chain, the core that carries the sound, and the plugin that is the page and the hand that starts the core. The player's own software is not modified; every binary the plugin runs is in the plugin's own folder.

```mermaid
flowchart TB
    subgraph chain ["The player's audio chain"]
        MPD["MPD, AirPlay, Spotify Connect,<br/>every source"] --> VOL["Volumio's own ALSA chain"]
        VOL --> TAP["evotap: a pass-through PCM plugin"]
        TAP --> HW[The sound card]
    end
    TAP --> RING[("Audio ring in /dev/shm:<br/>two seconds of the stream as it is")]
    TAP --> METER[("Meter ring:<br/>peak and RMS per channel")]
    subgraph core ["The core: outcast, one daemon"]
        READER[Ring reader] --> FEED["Feed: one segment per format"]
        FEED --> W1["Worker: Icecast"]
        FEED --> W2["Worker: RTMP"]
        FEED --> W3["Worker: transport stream"]
        FEED --> W4["Worker: SRT"]
        FEED --> W5["Worker: HLS"]
        FEED --> W6["Worker: network stream"]
        FEED --> W7["Worker: recording"]
        METER --> WATCH[Dead-air watch]
        READER --> STATUS[Status]
        WATCH --> STATUS
        W1 & W2 & W3 & W4 & W5 & W6 & W7 --> STATUS
        STATUS --> FILE["/run/outcast/status.json"]
        STATUS --> DASH["Dashboard server, port 8020"]
    end
    RING --> READER
    subgraph shell ["The plugin, in Volumio's node process"]
        PAGE[The settings page] --> CFG["config.json, uplinks.json"]
        CFG -->|"reload"| SOCK[Control socket]
        STATE["The player's state: the title"] -->|"title"| SOCK
        FILE --> BTN[The status button]
    end
    SOCK --> core
```

## The tap

[evotap](https://github.com/foonerd/evotap), a piece of the [evo framework](https://evoframework.org) like the rest of what this page describes, is an ALSA PCM plugin of the pass-through kind: it sits between the player's chain and the sound card, hands every sample on untouched, and writes a copy to a ring in shared memory, two seconds of the stream at the stream's own rate, width and channels, before the player's software volume. A second ring carries the meter: peak and RMS per channel, a few times a second. The tap is loaded by the player's own ALSA, so every source the player has goes through it: files, web radio, Spotify Connect, AirPlay, anything that plays through the chain. The player plays exactly as it did; the tap costs a copy.

On enabling, the plugin proves the tap before it takes it into the chain: the player's ALSA loads it and plays a second through it into nothing; only then is its contribution to the chain registered, and the chain as written is verified. Any failure takes the contribution back and says why, so a player is never left with a chain it cannot open. Disabling the plugin takes the tap out again.

## The core

One daemon in Rust, `outcast`, started by the plugin as its own systemd unit, static (linked against musl), a little behind the player's audio thread (`Nice=5`) so an encoder never starves it. It follows the audio ring: a new ring is a new segment of the stream, with its rate and format; the ring going away is the segment's end. On the way to the uplinks an insert is mixed in when one plays, and the operator's trim, when one is set, takes the level of everything sent down by a fixed number of dB; with neither, the bytes go on as the tap wrote them. Every uplink is a worker of its own, fed from the reader through a bounded channel: a worker that cannot keep up loses pieces of the stream and the status counts them, and the reader never waits on a worker, which is why the player never waits on an uplink.

Each worker runs its own encoder, a child process of [evopeg](https://github.com/foonerd/evopeg), FFmpeg built down to encoding and muxing from a pipe to a pipe, and its own transport, in the core's own code: the Icecast and SHOUTcast source protocols, RTMP and RTMPS, the transport stream over TCP and UDP, SRT, HLS with its server and its uploader, the network stream's HTTP server. A worker that loses its connection makes it again with a backoff; a worker whose destination stops taking bytes finds out within seconds, from the kernel's send queue or from the protocol's own acknowledgements.

### Keeping a stream continuous

A sample rate that is set on an uplink gives one continuous stream at that rate whatever the player plays: the core's conformer converts the segment to the uplink's rate and channels without loss, so a listener hears no seam when the player goes from a 44.1 kHz track to a 96 kHz one. With "as played" the uplink follows the player and the stream starts anew at each change. With keep-alive, a worker whose player has gone silent feeds its encoder silence of its own, so the mount, the link or the playlist stays up.

### The title

The plugin watches the player's state and hands the title to the core over the control socket at each change; the core hands it to every worker, and each worker carries it the way its destination allows: pushed to a server's metadata interface, carried in band in an Ogg stream or an ICY stream, written into an ID3 tag or an `emsg` box in HLS, put in a file's name.

### Reload

Saving a section of the page writes the core's `uplinks.json` and tells the core to reload over the control socket. The core stops the workers whose settings changed, starts the new ones, and leaves the rest alone; a worker that will not stop within ten seconds is left behind rather than holding the core. Playback is never touched.

## The plugin

The Volumio plugin as the store wants it: the settings page in eleven languages, the install with the tap's ALSA contribution proved before it is registered, the title from the player's state, the core's unit. It is not on the audio path: with the plugin's node process busy or restarting, the core and the uplinks go on.

## What is where

| Thing | Where |
| --- | --- |
| The plugin and its binaries | `/data/plugins/audio_interface/outcast/`, with `bin/outcast`, `bin/evopeg` and `lib/libevotap.so` for the player's architecture |
| The settings | `/data/configuration/audio_interface/outcast/config.json` and `uplinks.json` |
| The core's unit | `outcast.service`, running as the `volumio` user, with the file system read-only but `/run/outcast` and `/data/INTERNAL/outcast` |
| The status and the control socket | `/run/outcast/status.json`, `/run/outcast/control.sock` |
| The rings | `/dev/shm/evoaudio.outcast.*`, `/dev/shm/evometer.outcast.*` |
| Recordings | `/data/INTERNAL/outcast/recordings` unless set otherwise |
