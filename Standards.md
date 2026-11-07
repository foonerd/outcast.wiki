# Standards

What each uplink speaks, and the documents it follows. Where a destination behaves otherwise, the destination's documentation is the one that counts: the plugin sends what is asked and the destination decides.

## Transports and protocols

| Uplink | Protocol | Document | Notes |
| --- | --- | --- | --- |
| Icecast | The Icecast 2 source protocol: HTTP `PUT` (or `SOURCE`) to the mount with basic authentication, `ice-*` headers, the stream as the body; metadata by `GET /admin/metadata?mode=updinfo`. | [Icecast documentation](https://icecast.org/docs/) | As libshout and every encoder speak it; AzuraCast and the hosted services take the same. |
| SHOUTcast | The SHOUTcast v1 source protocol: the password on the port above the server's, the `icy-*` headers, the stream; metadata by `GET /admin.cgi?mode=updinfo`. | SHOUTcast DNAS documentation | A v2 DNAS in legacy mode takes it with the stream number appended to the password. |
| RTMP | Adobe's Real-Time Messaging Protocol over TCP, the stream as FLV tags (audio only). | [RTMP specification](https://rtmp.veriskope.com/docs/spec/), [FLV file format](https://rtmp.veriskope.com/pdf/video_file_format_spec_v10.pdf) | `rtmps://` is the same over TLS 1.2 or 1.3. |
| Transport stream | MPEG-2 transport stream, 188-byte packets; over TCP as a byte stream, over UDP as datagrams of seven packets. | ISO/IEC 13818-1 | AAC as ADTS (ISO/IEC 14496-3), MP2 (ISO/IEC 11172-3), MP3, Opus (as the Opus-in-TS mapping). |
| SRT | Secure Reliable Transport over UDP, caller mode, with AES encryption when a passphrase is set; the payload an MPEG transport stream. | [SRT protocol (draft-sharabayko-srt)](https://datatracker.ietf.org/doc/html/draft-sharabayko-srt), the [SRT Alliance](https://www.srtalliance.org/) | |
| HLS | HTTP Live Streaming: a media playlist (`#EXTM3U`, version 3 for packed audio, version 7 with `EXT-X-MAP` for fragmented MP4), segments by number, `EXT-X-PROGRAM-DATE-TIME`. | [RFC 8216](https://www.rfc-editor.org/rfc/rfc8216) and its [second edition draft](https://datatracker.ietf.org/doc/html/draft-pantos-hls-rfc8216bis) | Packed audio carries an ID3v2.4 tag per segment with the timestamp (`PRIV com.apple.streaming.transportStreamTimestamp`) and the title (`TIT2`), as Apple's HLS authoring specification asks. |
| DASH | A dynamic MPD with a period per timeline and a `SegmentTimeline` under a `SegmentTemplate`, from the same fragmented MP4 segments. | ISO/IEC 23009-1 | |
| CMAF | Fragmented MP4 segments: `ftyp`, `moov` once as the init segment, `moof`+`mdat` fragments with `tfdt`, the title as an `emsg` box with the ID3 scheme. | ISO/IEC 23000-19, ISO/IEC 14496-12 | What Apple recommends for HLS and what DASH needs. |
| Network stream | HTTP/1.0 with the ICY response (`icy-name`, `icy-metaint`), titles in band for a client that sends `Icy-MetaData: 1`. | De facto, as Icecast serves listeners | |
| HTTP origin | `PUT` and `DELETE` with basic authentication, over HTTP or HTTPS. | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110), WebDAV ([RFC 4918](https://www.rfc-editor.org/rfc/rfc4918)) for folders | |
| S3-compatible bucket | `PUT` and `DELETE` objects signed with AWS Signature Version 4, path-style or virtual-hosted-style. | [AWS Signature Version 4](https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-authenticating-requests.html) | Cloudflare R2, Backblaze B2 and most servers take path-style with their own region word. |
| TLS | TLS 1.2 and 1.3 with the public roots built in, or the operator's own authority from a PEM file. | [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) | Pure Rust (rustls); no OpenSSL of the player's. |

## Codecs and containers

| Codec | Container by uplink | Document |
| --- | --- | --- |
| MP3 | Raw frames (Icecast, SHOUTcast, network stream, HLS packed), MPEG-TS, FLV, fragmented MP4, a file | ISO/IEC 11172-3, ISO/IEC 13818-3 |
| AAC (LC) | ADTS (Icecast, SHOUTcast, network stream, HLS packed), MPEG-TS, FLV, fragmented MP4, a file | ISO/IEC 14496-3 |
| MP2 | MPEG-TS | ISO/IEC 11172-3 |
| Opus | Ogg (Icecast, network stream), MPEG-TS, fragmented MP4, a file | [RFC 6716](https://www.rfc-editor.org/rfc/rfc6716), [RFC 7845](https://www.rfc-editor.org/rfc/rfc7845) (Ogg) |
| Ogg Vorbis | Ogg | [Vorbis I specification](https://xiph.org/vorbis/doc/Vorbis_I_spec.html) |
| FLAC | Ogg (Icecast, network stream), fragmented MP4 (HLS), a file | [RFC 9639](https://www.rfc-editor.org/rfc/rfc9639) |
| WAV | A file | RIFF WAVE |

## The audio chain

| Piece | Standard |
| --- | --- |
| The tap | An ALSA external PCM plugin (`pcm_type.evotap`), loaded by the player's own ALSA from `asound.conf`, as the ALSA plugin interface defines. |
| The rings | Shared memory under `/dev/shm`, the tap's own layout, read by the core and by Outcast Lite. |
| The meter | Peak and RMS per channel in dBFS (decibels relative to full scale), the reference the dead-air watch uses. |
