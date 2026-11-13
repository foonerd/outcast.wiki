# Outcast Uplink

This wiki describes Outcast Uplink 0.1.29, the latest release. What changed and when is in the [changelog](https://github.com/foonerd/outcast/blob/main/CHANGELOG.md).

Outcast Uplink is part of the [evo framework](https://evoframework.org), and grew out of its work on evo-device-audio: taking a player's sound from its own audio chain without touching it, measuring it, carrying it on. Every name beginning with evo, evotap, evopeg and the rest, is a piece of that framework. The core's About page, beside the dashboard, says the same with a code to scan.

Outcast Uplink casts whatever a Volumio player plays out to any uplink: an Icecast or SHOUTcast server, an RTMP or SRT ingest, a transport stream to a decoder, HLS and DASH on the player and on your own origin or bucket, a stream on the network, or a file. Every service the player has is carried, because the sound is taken from the player's audio chain by the [evotap](https://github.com/foonerd/evotap) tap rather than from one player program; the stream's title is what the player's screen shows; and the player never waits on an uplink, so a slow or absent server costs playback nothing. Each uplink has its own encoder, transport, reconnection and status, and one failing never stops another.

<p align="center"><img src="images/dashboard.png" width="900" alt="The dashboard: the programme, the level, every uplink"></p>

## Start here

| Page | What it is for |
| --- | --- |
| [[Quick-Start]] | Install the plugin, put the tap in the audio chain, send the first stream. The entry point. |
| [[Settings]] | The shape of the plugin's page: the sections, the presets, Advanced, keep-alive, the sample rate. |
| [[Dashboard]] | The live page on a port of the player: how it opens, how it closes, what it shows. |
| [[DJ-Mode]] | The programme as blocks over the day: playlists, web radios or the player's own queue, started at their times, with the presenter's hand respected. |
| [[Status-and-Monitoring]] | The status button, dead air, every state an uplink can be in and what it means. |
| [[Troubleshooting]] | Every message the page and the status can show, and what to do about it. |
| [[Logging]] | Where the core writes what it does, and how to read it. |

## Destinations

| Page | What it sends |
| --- | --- |
| [[Icecast]] | Up to three Icecast or SHOUTcast servers at once: AzuraCast, Zeno, Live365, Radio.co and most hosted radio. |
| [[RTMP]] | A streaming platform, a media server, a CDN: `rtmp://` or `rtmps://` with the platform's stream key. |
| [[Transport-Stream]] | An MPEG transport stream to a broadcast decoder, an encoder input or a gateway, over TCP or UDP, unicast or multicast. |
| [[SRT]] | A transport stream over SRT to a production switcher, a broadcast encoder or a server, encrypted when wanted. |
| [[HLS-and-DASH]] | HTTP Live Streaming and DASH for browsers, phones, smart speakers and CDNs, served on the player and put on an HTTP origin or an S3-compatible bucket. |
| [[Network-Stream]] | A stream any player on the network can open, with titles. |
| [[Recording]] | Files on the player, a file per track or per stream, lossless or not. |

## Under the bonnet

| Page | What it is for |
| --- | --- |
| [[How-It-Works]] | The tap, the ring, the core, the workers, the shell: what runs where and why the player never waits. |
| [[Outcast-Lite]] | The player's sound as PCM over a WebSocket for other software on the player, shipped beside the plugin. |
| [[Standards]] | The protocols and containers each uplink speaks, with the documents they follow. |
| [[Licences]] | What the plugin, its components and its releases are licensed under, and how a release is signed. |

## How it fits together

```mermaid
flowchart LR
    subgraph Player
        direction LR
        SRC["Sources: files, radio,<br/>streaming, AirPlay, Spotify"] --> TAP["evotap, the audio tap<br/>in the ALSA chain"]
        TAP --> DAC[Sound card]
        TAP --> RING[("Ring under /dev/shm:<br/>the sound as it is, the level")]
        RING --> CORE["outcast, the core<br/>one daemon, Nice 5"]
        SHELL["The plugin: the settings page,<br/>the title from the player's state"] -->|"uplinks.json, control socket"| CORE
        CORE -->|"status.json"| SHELL
        CORE --> DASH["Dashboard, port 8020"]
        CORE --> LAN[Network stream]
        CORE --> REC[Recording]
        CORE --> HLSP["HLS and DASH, port 8010"]
    end
    CORE -->|"source protocol"| ICE[Icecast or SHOUTcast]
    CORE -->|"rtmp, rtmps"| RTMP[RTMP ingest]
    CORE -->|"MPEG-TS over TCP or UDP"| TS["Decoder, gateway"]
    CORE -->|"MPEG-TS over SRT"| SRT[SRT listener]
    HLSP -->|"PUT, S3"| ORIGIN["HTTP origin or bucket, then a CDN"]
```

The tap sits in the player's own audio chain and writes the sound to a ring in shared memory; the core follows that ring and feeds every uplink from it, each uplink in a worker of its own with its own encoder and connection. The plugin is the settings page and the hand that starts the core; it is not on the audio path. The [[How-It-Works]] page has the whole of it.

## What it is not

Outcast Uplink carries sound. It makes no video, so a platform whose ingest demands a video track (most social platforms' live ingests) is not a destination yet; the [[RTMP]] page says which servers take audio alone. With DJ mode off it is not a scheduler: it carries what the player plays, when the player plays it. [[DJ-Mode]] adds the programme, the player still doing the playing.
