# Outcast Lite

Beside the plugin, every release carries `outcast-lite`, a small static binary per architecture for other software on the player: it reads the tap's ring and serves the player's sound as it is, PCM over a WebSocket, no encoder, no configuration file, for a page or a remote display that wants to hear the player where the person is. Glass's Anymote and its remote displays are the first takers. It is not the plugin and needs none of it, only the tap.

```mermaid
flowchart LR
    TAP[evotap] --> RING[("Ring in /dev/shm")]
    RING --> LITE["outcast-lite<br/>on the loopback"]
    LITE -- text: what the stream is<br/>binary: 20 ms of PCM at a time --> PROXY["The software in front of it<br/>Glass's manager, your own"]
    PROXY --> PAGE["A page, a remote,<br/>the reference client"]
```

| What it is | What it is not |
| --- | --- |
| A component for other software on the player: started when something asks for the sound, gone when nothing has listened for a while, speaking on the loopback to whatever started it. | An uplink, a server for the network, or a transcoder. Outcast Uplink does those. |
| The stream whole: the bytes the player sends to its sound card, before the software volume, at the stream's own rate and width, 24-bit as 24-bit, 192 kHz as 192 kHz. A rate cap, set by whoever starts it, brings a hi-res stream down for a weak link. | A player of DSD: one-bit audio is announced and not sent. |

## Getting it

Every [release](https://github.com/foonerd/outcast/releases) carries two families of archives beside the plugin zip, each signed like the zip:

| Archive | Side | What is in it | Platforms |
| --- | --- | --- | --- |
| `outcast-lite-<version>-<arch>.tar.gz` | The player | `bin/outcast-lite`, the document, the licence, the reference client's source | `arm`, `armv7`, `armv8`, `x64` |
| `outcast-lite-client-<version>-<platform>.tar.gz` | A remote | The reference client built for the platform, the `lite-client` crate's source for a remote that links it, the document, the licence | `linux-x64`, `linux-armv7`, `linux-armv8`, `windows-x64`, `android` |

The whole of it, how it is fetched, run, proxied and played, with the wire described, is in the repository's [docs/outcast-lite.md](https://github.com/foonerd/outcast/blob/main/docs/outcast-lite.md), which ships in each archive too.
