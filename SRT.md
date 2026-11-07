# SRT

The stream as an MPEG transport stream over SRT (Secure Reliable Transport) to a listener: a production switcher, a broadcast encoder, a gateway, a server. This player is the caller; the listener's own settings decide what it takes. The transport is the core's own, pure Rust, no library of the player's.

## Who takes it

Anything with an SRT listener input: vMix, OBS (as a media source in listener mode), TriCaster, Haivision and other broadcast encoders and decoders, srt-live-server, MediaMTX, ffmpeg or GStreamer in listener mode, a cloud gateway. The listener takes an MPEG transport stream with AAC, MP2, MP3 or Opus in it, as its own documentation says.

## Fields

| Field | What it takes |
| --- | --- |
| SRT uplink | On or off. |
| Listener | The host name or IP address of the SRT listener. |
| Port | The UDP port the listener waits on. 9000 is the page's default; the listener's is the one that counts. |
| Stream id | The stream id the listener asks for, if it asks for one (a server with several inputs, or one that routes by id); empty otherwise. |
| Passphrase | The passphrase for an encrypted link, 10 to 79 characters, the same as the listener's; empty for no encryption. |
| Latency | Milliseconds the link may hold a packet to recover a lost one: 120 on a LAN, more over the internet, at least twice the round trip. |
| Settings | A preset of what receivers of a transport stream commonly take: AAC at 128 kbit/s and 48 kHz for most; MP2 where the receiver is a broadcast chain. The whole list is on [[Settings]]. |
| Advanced | The codec (AAC, MP2, MP3, Opus), the bitrate, the sample rate and the channels as you set them. |
| Keep the stream up | The link stays up with silence while the player pauses or stops, from the moment the uplink is on; off, the link follows the player. |

## The link

```mermaid
sequenceDiagram
    participant P as Player (caller)
    participant L as Listener
    P->>L: handshake (stream id, passphrase, latency)
    L-->>P: handshake answer
    loop while the stream runs
        P->>L: transport-stream packets
        L-->>P: acknowledgements, losses reported
        P->>L: packets sent again within the latency window
    end
    Note over P,L: the status shows the round trip and the packets lost
```

The status, and the dashboard, say the link's round trip in milliseconds and the packets lost on the way as the listener reports them: a link whose losses climb needs more latency or a better path. A link that goes away is made again with a backoff; while it is away the player plays on.

| Event | What the uplink does | What the status says |
| --- | --- | --- |
| The listener does not answer | Tries again with a backoff. | `waiting`, "no answer from host:port within N s". |
| The passphrase does not match | The handshake fails; tried again with a backoff. | `waiting`, the handshake's reason. |
| The link is lost | Made again. | `waiting`, "link lost", then `connected`. |

## A worked example

A switcher at `switcher.example.org` has an SRT input in listener mode on port 9000, passphrase `studio-one-link`, latency 200 ms, no stream id. On the page: Listener `switcher.example.org`, Port `9000`, Stream id empty, Passphrase `studio-one-link`, Latency `200`, Settings AAC 128 kbit/s 48 kHz. Save. The status says `connected (srt://switcher.example.org:9000)` with the round trip; the switcher's input shows the stream.
