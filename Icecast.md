# Icecast and SHOUTcast

Up to three destinations at once, each its own section (Icecast, Icecast 2, Icecast 3), its own encoder, connection and status; one failing never stops another. Each sends the stream with the Icecast source protocol to one mount of an Icecast server, or with the SHOUTcast v1 source protocol to a SHOUTcast DNAS.

<p align="center"><img src="images/settings-icecast.png" width="760" alt="The Icecast section"></p>

## Who takes it

| Server or service | Server type | Notes |
| --- | --- | --- |
| Icecast 2 | Icecast 2 | Any mount; MP3, AAC, Opus, Ogg Vorbis, FLAC in Ogg. |
| AzuraCast | Icecast 2 | The station's Icecast; the source credentials and the mount from the station's "Mount Points" page. |
| Zeno, Live365, Radio.co, most hosted radio | Icecast 2 | They run Icecast or speak its source protocol; the host, port, mount, user and password are in the service's encoder settings. |
| SHOUTcast DNAS v1 | SHOUTcast | Stream number 1; MP3 or AAC. |
| SHOUTcast DNAS v2 in legacy mode | SHOUTcast | The stream's number; MP3 or AAC. The v2 server's own source protocol is not spoken. |

## Fields

| Field | What it takes |
| --- | --- |
| Icecast uplink | On or off. |
| Server | The host name or IP address of the server. |
| Port | The port the server listens on, usually 8000. For SHOUTcast, the server's own port: the source connects one above it, as SHOUTcast expects. |
| Server type | Icecast 2 for Icecast and the hosts built on it; SHOUTcast for a SHOUTcast DNAS, version 1 or version 2 in its legacy mode. |
| Mount point | Icecast 2 servers: the path the stream is published under, for example `/live.mp3`. Must start with `/`. |
| Stream number | SHOUTcast servers: 1 for a v1 server or the first stream of a v2 one; the stream's number on a v2 server with several. |
| Source user | Icecast 2 servers: the source user name on the server, usually `source`. |
| Source password | The server's source password for this mount. Kept in the plugin's configuration and nowhere else. |
| Settings | A preset of what such servers commonly take: internet radio mostly runs MP3 at 128 kbit/s and 44.1 kHz; AAC gives the same at a lower bitrate; an Icecast server takes any of them, a SHOUTcast DNAS takes MP3 and AAC. The whole list is on [[Settings]]. |
| Advanced | The codec (MP3, AAC, Opus, Ogg Vorbis, FLAC), the bitrate, the sample rate and the channels as you set them. |
| Stream name | The name listeners see. |
| Keep the stream up | The mount stays up with silence while the player pauses or stops, from the moment the uplink is on; off, the server sees the stream come and go with the player. |
| More settings | What the server shows about the stream: a description, the genre, a website, and whether the server may list the stream in public directories. |

## How the title travels

The title the player shows goes with the stream, by the way each codec allows:

| Codec | How |
| --- | --- |
| MP3, AAC | Pushed to the server's metadata interface at each change: Icecast's `/admin/metadata`, a SHOUTcast DNAS's own admin interface. Listeners see it as ICY metadata. |
| Opus, Ogg Vorbis, FLAC in Ogg | Carried in the stream itself: at each new title the encoder starts a new Ogg stream whose header carries it, which every Ogg-aware player reads as the chained stream's title. |

## What happens when things go wrong

| Event | What the uplink does | What the status says |
| --- | --- | --- |
| The server is down or unreachable | Tries again with a backoff that grows to a minute. | `waiting`, with the reason and the retry delay. |
| The password is refused | Waits a minute, then tries again. | `waiting`, "refused" with the server's words. |
| The server stops taking bytes | Found within seconds from the kernel's queue, the connection dropped and made again. | `connecting`, "peer stalled: N bytes not taken for M s". |
| The server closes the connection | Made again with a backoff. | `waiting`, "connection lost". |
| The player changes format with a sample rate set | Nothing: the conformer converts, the stream goes on without a seam. | `connected`. |
| The player changes format with "as played" | The stream ends and starts anew at the new rate; the server sees a new source. | `connected`, the connections-made-again count up by one. |

Playback on the player is never affected by any of it.

## A worked example

A station on AzuraCast gives you, under the station's mount point: host `radio.example.org`, port 8000, mount `/radio.mp3`, user `source`, a password. On the page: Server `radio.example.org`, Port `8000`, Server type Icecast 2, Mount point `/radio.mp3`, Source user `source`, the password, Settings MP3 128 kbit/s 44.1 kHz, Stream name as you want it listed, Keep the stream up on. Save. The status says `connected (radio.example.org:8000/radio.mp3)` within a few seconds, and the station's page shows the source as live.
