# RTMP

The stream published to an RTMP ingest: a streaming platform, a media server such as nginx-rtmp, Wowza, Red5 or Ant Media, a CDN. The address and the stream key are what the platform's live settings give; `rtmp://` or `rtmps://` for a server behind TLS. The session and the TLS are the core's own, pure Rust, no library of the player's.

## Who takes it

RTMP carries audio in an FLV container; Outcast sends AAC or MP3 in it and no video track.

| Destination | Takes an audio-only stream? | Notes |
| --- | --- | --- |
| nginx-rtmp, Wowza, Red5, Ant Media, SRS, MediaMTX and most media servers | Yes | Any application and stream key the server is set up with; relayed on as HLS, DASH or RTMP by the server. |
| A CDN's RTMP ingest | Usually | The CDN's documentation says whether an audio-only stream is accepted. |
| YouTube, Facebook, Instagram, TikTok, Twitch | Not as audio alone | Their live ingests need a video track; a still picture with the sound is a later addition, not in this release. |

## Fields

| Field | What it takes |
| --- | --- |
| Send to RTMP | On or off. |
| Ingest address | `rtmp://host[:port]/application`, or `rtmps://` for a server behind TLS, as the platform gives it. The port is 1935 for `rtmp://` and 443 for `rtmps://` unless given. |
| Stream key | The key or stream name the platform issues. It is the stream's password: kept in the plugin's configuration, never shown in the status, the dashboard or a log. |
| Settings | A preset of what RTMP platforms commonly take: AAC at 44.1 kHz. The whole list is on [[Settings]]. |
| Advanced | The codec (AAC, MP3), the bitrate, the sample rate and the channels as you set them; and the certificate authority below. |
| Certificate authority (PEM file) | Under Advanced. For `rtmps://` to a server whose certificate is from a private authority: the path of that authority's PEM file on the player. Empty trusts the public authorities alone. |
| Keep the stream up | Stay published while the player is stopped or paused, sending silence; off closes the connection and publishes again on play. |

## RTMPS

With `rtmps://` the connection is TLS from the first byte: the server's certificate is checked against the public certificate authorities built into the core, or against the file named under Advanced for a media server of your own with a private authority. A name the certificate does not cover, or an authority the core does not know, ends the handshake and the status says why.

## How a dead server is found

RTMP has no heartbeat, and a server that has stopped reading can leave the connection open for a long time. The core watches the acknowledgements the server sends for the bytes it has received, asking for one every few kilobytes; a server whose acknowledgements stop for more than a few seconds beyond its own pace is dropped and the stream is published again with a backoff. That works while the player stands still too, since the silence of keep-alive is still bytes the server has to acknowledge.

| Event | What the uplink does | What the status says |
| --- | --- | --- |
| The server is unreachable | Tries again with a backoff. | `waiting`, the reason and the retry delay. |
| The handshake or the publish is refused | Tries again with a backoff. | `waiting`, "refused" with the server's words, or "the server closed the connection while asking to publish" (usually a wrong key or application). |
| The server stops acknowledging | Dropped, published again. | `connecting`, then `connected`. |
| The player changes format | Nothing with a sample rate set; the stream goes on. | `connected`. |

## A worked example

A media server of your own at `media.example.org` runs nginx-rtmp with an application `live`, and a key `studio`. On the page: Ingest address `rtmp://media.example.org/live`, Stream key `studio`, Settings AAC 128 kbit/s 44.1 kHz, Keep the stream up on. Save. The status says `connected (rtmp://media.example.org/live)`; the server's own stats page shows the stream `studio` publishing. A listener plays `rtmp://media.example.org/live/studio`, or whatever the server relays it as.
