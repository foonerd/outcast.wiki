# HLS and DASH

The stream as HTTP Live Streaming for a browser, a phone, a smart speaker or a CDN: the sound cut into segments of a few seconds with a sliding playlist, served from the player's memory on a port of its own, and put on your own origin for the world. With fragmented MP4 segments a DASH manifest sits beside the playlist, from the same segments.

## Two segment forms

| Form | Segments | Codecs | Takers |
| --- | --- | --- | --- |
| Packed audio | AAC frames (ADTS) or MP3 frames, each segment with an ID3 tag carrying the timestamp and the title | AAC, MP3 | What radio CDNs serve and every HLS player takes, the oldest included. |
| Fragmented MP4 (CMAF) | MP4 fragments, one init segment per stream, the title as an `emsg` timed-metadata box when it changes | AAC, FLAC (lossless HLS), MP3, Opus | What Apple recommends; needed for FLAC and Opus; what DASH needs. |

## Where it goes

```mermaid
flowchart LR
    CORE["The core: encoder, segmenter"] --> MEM[("Segments and playlist<br/>in the core's memory")]
    MEM --> SRV["The player's HLS server<br/>port 8010"]
    MEM --> UP[Uploader]
    UP -->|"PUT, DELETE"| HTTP["HTTP origin: WebDAV, a CDN's ingest,<br/>a media server's HTTP origin"]
    UP -->|"signed requests"| S3["S3-compatible bucket: AWS S3,<br/>Cloudflare R2, Backblaze B2, your own"]
    HTTP --> CDN[CDN or the world]
    S3 --> CDN
    SRV --> LAN[Players on the network]
```

Nothing is written to the player's card: the segments live in memory, a window of the latest plus a few held for players that are still fetching. The uploader never holds the stream up: segments and playlists queue for the origin, the playlist on the origin only ever names segments that have landed, and an origin that goes away is tried again with a backoff while the player's own playlist goes on. Both can be on at once: the player's server for the studio, the origin for the world.

## Fields

| Field | What it takes |
| --- | --- |
| Make HLS | On or off. |
| Stream name | The playlist is `<name>.m3u8`, the DASH manifest `<name>.mpd`, the segments `<name>-<number>` (and `<name>-init-<n>.mp4` for fragmented MP4); letters, digits, dash and underscore. |
| Segment form | Packed audio or fragmented MP4 (CMAF). |
| DASH too | With fragmented MP4: a DASH manifest beside the playlist, from the same segments, for players that take DASH rather than HLS. |
| Settings | A preset of what HLS players commonly take: AAC at 48 kHz; MP3 for the oldest players; FLAC and Opus for fragmented MP4. The whole list is on [[Settings]]. |
| Advanced | The codec (AAC, MP3, FLAC, Opus), the bitrate, the sample rate and the channels; and the segment length (1 to 30 s, 4 the common choice, longer for a CDN that prefers fewer files) and the segments listed (3 to 60, 6 the common choice). |
| Serve on the player | The playlist and the segments at `http://<player>:<port>/<name>.m3u8`, from memory, for anything on the network. |
| Port | The port the player serves HLS on; 8010 unless taken. |
| Connections at once | How many connections the player's HLS server holds at once, 1 to 1000; more are refused at once with 503, so a flood never grows without bound. 64 unless set. |
| Keep the stream up | Keep cutting segments of silence while the player is stopped or paused, so a listener's player keeps going; off lets the playlist stand still. |
| Origin | None (the player alone), an HTTP origin that takes PUT and DELETE, or an S3-compatible bucket. |

### An HTTP origin

| Field | What it takes |
| --- | --- |
| Origin address | The folder the files go in: `http://host/path/` or `https://host/path/`. A WebDAV folder, a CDN's HTTP ingest, a media server's HTTP origin. |
| Origin user, Origin password | For an origin that asks for basic authentication; empty for none. The password stays hidden. |
| Certificate authority (PEM file) | For `https://` to an origin whose certificate is from a private authority: the path of that authority's PEM file on the player. Empty trusts the public authorities alone. |

Each segment is `PUT` with its content type and a `Cache-Control` a CDN wants (segments cacheable, the playlist not), the playlist after the segments it names; segments that fell out of the window are `DELETE`d.

### An S3-compatible bucket

| Field | What it takes |
| --- | --- |
| Endpoint | The storage's address: `https://s3.<region>.amazonaws.com` for AWS, `https://<account>.r2.cloudflarestorage.com` for Cloudflare R2, `https://s3.<region>.backblazeb2.com` for Backblaze B2, or your own server. |
| Bucket | The bucket the files go in; it must exist, and a CDN or a public-read policy must serve it. |
| Folder in the bucket | A path inside the bucket the files go under, such as `radio/live`; empty for the bucket's root. |
| Region | The region the signature is made for: the bucket's AWS region, `auto` for Cloudflare R2, the region in the endpoint for Backblaze B2, `us-east-1` for most others. |
| Access key, Secret key | A user allowed to put and delete objects in the bucket. The secret stays hidden. |
| Bucket in the path | On: `endpoint/bucket/…`, what Cloudflare R2, Backblaze B2 and most servers take. Off: `bucket.endpoint/…`, AWS's own way. |
| Certificate authority (PEM file) | As for the HTTP origin, for a server of your own. |

Every request is signed (AWS Signature Version 4) and carries the object's content type and caching; the bucket's own policy or the CDN in front of it decides who may read.

## Playing it

| Player | Address |
| --- | --- |
| Safari, iOS, Apple TV, Android, VLC, most smart speakers | `http://<player>:8010/<name>.m3u8` on the network, or the origin's address through the CDN |
| hls.js in a browser, Chrome, Firefox | The same playlist through hls.js, or the DASH manifest through dash.js or Shaka |
| A DASH player | `http://<player>:8010/<name>.mpd` with fragmented MP4 and DASH on |

The dashboard's HLS row has a **playlist** link built from the address the dashboard was opened at. Expect the latency HLS has: a few segments' worth, so a dozen seconds at the defaults; shorter segments and a smaller window bring it down at the cost of more requests.

## What the status says

`streaming (port 8010, origin)` with the segments cut, the segments waiting for the origin, the connections open on the player's server and the requests refused at its limit. An origin that refuses or does not answer is a `waiting` origin with the reason while the player's own playlist goes on; the pending count says how far behind the origin is.

## A worked example

A bucket `radio` on Cloudflare R2 behind a CDN at `https://listen.example.org/`. On the page: Make HLS on, Stream name `live`, Segment form packed audio, Settings AAC 128 kbit/s 48 kHz, Serve on the player on, Origin S3-compatible bucket, Endpoint `https://<account>.r2.cloudflarestorage.com`, Bucket `radio`, Folder in the bucket `live`, Region `auto`, the key pair, Bucket in the path on. Save. The status says `streaming (port 8010, bucket radio)`; listeners play `https://listen.example.org/live/live.m3u8` through the CDN, and the studio plays `http://<player>:8010/live.m3u8`.
