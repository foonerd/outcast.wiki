# Transport stream

The stream as an MPEG transport stream straight to a receiver: a broadcast decoder, an encoder input, a gateway. Over TCP the player connects to a listener; over UDP it sends datagrams to a host or to a multicast group.

## Who takes it

Any receiver with a transport-stream input over IP: broadcast decoders and integrated receiver-decoders, DVB and IPTV gateways, encoder inputs, ffmpeg, GStreamer, VLC, MediaMTX, tsduck. The stream carries AAC, MP2, MP3 or Opus; AAC and MP2 are what broadcast chains take.

## TCP or UDP

| Transport | How it goes | What can be known | Use it for |
| --- | --- | --- | --- |
| TCP | The player connects to the receiver's listening port and writes the stream. | A receiver that stops taking bytes is found within seconds from the kernel's queue; the connection is dropped and made again. | A receiver on the internet or on a link with loss, or one that listens. |
| UDP | Datagrams of 1316 bytes (seven transport-stream packets) to the host and port, or to a multicast group. | Nothing: UDP has no answer, so a receiver that is gone cannot be told from one that is listening, as with any UDP stream. | A LAN, a multicast distribution, a receiver that only takes UDP. |

## Fields

| Field | What it takes |
| --- | --- |
| Send a transport stream | On or off. |
| Transport | TCP or UDP. |
| Host | The receiver's name or address; for UDP a multicast group address (224.0.0.0 to 239.255.255.255) is allowed. |
| Port | The receiver's port; 5004 is the common choice. |
| Multicast hops (TTL) | For UDP multicast only: how many routers the datagrams may cross; 1 keeps them on this network. |
| Settings | A preset of what transport-stream receivers commonly take: AAC or MP2 at 48 kHz. The whole list is on [[Settings]]. |
| Advanced | The codec (AAC, MP2, MP3, Opus), the bitrate, the sample rate and the channels as you set them. |
| Keep the stream up | Keep sending while the player is stopped or paused, with silence; off stops sending and starts again on play. |

## What happens when things go wrong

| Event | What the uplink does | What the status says |
| --- | --- | --- |
| TCP: the receiver does not answer | Tries again with a backoff (a connection is given 15 s). | `waiting`, the reason and the retry delay. |
| TCP: the receiver stops taking bytes | The stall is found in the kernel's send queue; the connection is dropped and made again, with a fresh encoder so the stream starts clean. | `connecting`, "peer stalled: N bytes not taken for M s", then `connected`. |
| TCP: the receiver closes | Made again with a backoff. | `waiting`, "connection lost". |
| UDP: anything | Nothing can be known; the datagrams go on. | `connected`, "sending to host:port". |

## A worked example

A decoder at `decoder.example.org` listens for a transport stream on TCP port 5004 and takes MP2 at 48 kHz. On the page: Transport TCP, Host `decoder.example.org`, Port `5004`, Settings MP2 192 kbit/s 48 kHz, Keep the stream up on. Save. The status says `connected (tcp://decoder.example.org:5004)` and the decoder locks to the stream. For a multicast distribution on the studio LAN instead: Transport UDP, Host `239.1.1.1`, Port `5004`, Multicast hops `1`; every receiver on the LAN that joins the group hears it.
