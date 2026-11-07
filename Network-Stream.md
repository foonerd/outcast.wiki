# Stream on the network

An HTTP stream on a port of the player, at `http://<player>:<port>/`, for any player on the network: another Volumio, VLC, a phone, a smart speaker, a browser. MP3, AAC, Opus, Ogg Vorbis or FLAC, the encoding a preset or your own, as for Icecast. No server in between: the player serves it itself.

## Fields

| Field | What it takes |
| --- | --- |
| Network stream | On or off. |
| Port | The port the stream is served on (1 to 65535). Not one the player uses already; 8000 is the page's default, and Volumio's own services are on 80 and 3000. |
| Settings | A preset of what players on the network commonly take: MP3 and AAC play everywhere, Opus and Ogg Vorbis carry titles in the stream, FLAC is lossless. The whole list is on [[Settings]]. |
| Advanced | The codec (MP3, AAC, Opus, Ogg Vorbis, FLAC), the bitrate, the sample rate and the channels as you set them. |
| Stream name | The name players show for the stream (the ICY name). |
| Listeners at most | How many players may listen at once (1 to 64). The next is refused. |
| Keep the stream up | The stream goes on with silence while the player pauses or stops, so a listener stays connected; off, it ends with the player. |

## How it serves

```mermaid
flowchart LR
    CORE[The core] --> ENC[Encoder]
    ENC --> HUB{One encoded stream}
    HUB --> A[Listener 1]
    HUB --> B[Listener 2]
    HUB --> C["Listener n, up to the limit"]
```

One encoder feeds every listener; a listener joining late is given the stream's headers first, so a player that needs them (Ogg, FLAC) starts clean. A player that asks for ICY metadata (`Icy-MetaData: 1`, as most do) gets the title in band at each change for MP3 and AAC; Opus and Ogg Vorbis carry it in the stream. A listener that stops reading is dropped after a while so it never holds the others up.

## Playing it

| Player | How |
| --- | --- |
| Another Volumio | Add `http://<player>:<port>/` as a web radio. |
| VLC, mpv, foobar2000, Winamp | Open the network stream at that address. |
| A browser | Open the address; most browsers play MP3 and AAC directly. |
| A smart speaker | Through its radio or URL skill, where it has one. |

The dashboard's Network stream row has a **listen** link built from the address the dashboard was opened at.
