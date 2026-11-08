# Settings

The plugin's page is one section per destination, then the programme watch and the status. Each section has its own Save; saving one section leaves the others as they are and tells the core to set up the uplinks again, which takes a second or two and never touches playback. A section switched off shows its switch alone.

<p align="center"><img src="images/settings-icecast.png" width="760" alt="The Icecast section, switched on"></p>

| Section | What it sends | Page |
| --- | --- | --- |
| Icecast, Icecast 2, Icecast 3 | An Icecast or SHOUTcast server each, with their own encoder, connection and status. | [[Icecast]] |
| Stream on the network | An HTTP stream on a port of the player for players on the network. | [[Network-Stream]] |
| Recording | Files in a folder of the player. | [[Recording]] |
| SRT | A transport stream over SRT to a listener. | [[SRT]] |
| RTMP | The stream published to an RTMP or RTMPS ingest. | [[RTMP]] |
| Transport stream | A transport stream over TCP or UDP. | [[Transport-Stream]] |
| HLS | HLS, and DASH beside it, on the player and on an origin or a bucket. | [[HLS-and-DASH]] |
| DJ mode | The switch, and the buttons that open the programme page where the blocks, the inserts and the files are set. | [[DJ-Mode]] |
| Watching the programme | The dead-air watch and the dashboard's switch, port and address. | [[Status-and-Monitoring]], [[Dashboard]] |
| Status | The buttons that open the dashboard, and the status button. | [[Status-and-Monitoring]] |

## The controls every uplink shares

Every uplink that encodes has the same four controls for its encoding, and most have the keep-alive switch. They are described once here; the destination pages say what each destination commonly takes.

### Settings: the presets

The **Settings** select is a preset of what a destination of that kind commonly takes: the codec, the bitrate, the sample rate and the channels in one. The list differs by destination; the whole set is below. A preset is a starting point, not a limit: switch **Advanced** on to set every value yourself.

| Preset | Codec | Bitrate | Sample rate | Channels | Offered for |
| --- | --- | --- | --- | --- | --- |
| MP3 128 kbit/s, 44.1 kHz | MP3 | 128 | 44100 | stereo | Icecast, network stream, SRT, RTMP, transport stream, HLS |
| MP3 192 kbit/s, 44.1 kHz | MP3 | 192 | 44100 | stereo | Icecast, network stream, recording, HLS |
| MP3 320 kbit/s, 44.1 kHz | MP3 | 320 | 44100 | stereo | Icecast, network stream, recording |
| AAC 96 kbit/s, 44.1 kHz | AAC | 96 | 44100 | stereo | Icecast, network stream |
| AAC 96 kbit/s, 48 kHz | AAC | 96 | 48000 | stereo | HLS |
| AAC 128 kbit/s, 44.1 kHz | AAC | 128 | 44100 | stereo | RTMP, HLS |
| AAC 128 kbit/s, 48 kHz | AAC | 128 | 48000 | stereo | Icecast, network stream, recording, SRT, RTMP, transport stream, HLS |
| AAC 160 kbit/s, 44.1 kHz | AAC | 160 | 44100 | stereo | RTMP |
| AAC 192 kbit/s, 48 kHz | AAC | 192 | 48000 | stereo | SRT, RTMP, transport stream, HLS |
| AAC 256 kbit/s, 48 kHz | AAC | 256 | 48000 | stereo | SRT, transport stream |
| MP2 192 kbit/s, 48 kHz | MP2 | 192 | 48000 | stereo | SRT, transport stream |
| MP2 256 kbit/s, 48 kHz | MP2 | 256 | 48000 | stereo | SRT, transport stream |
| Opus 64 kbit/s, 48 kHz | Opus | 64 | 48000 | stereo | Icecast, network stream |
| Opus 96 kbit/s, 48 kHz | Opus | 96 | 48000 | stereo | Icecast, network stream, recording, HLS |
| Ogg Vorbis 128 kbit/s, 44.1 kHz | Vorbis | 128 | 44100 | stereo | Icecast, network stream |
| FLAC, 48 kHz | FLAC | lossless | 48000 | stereo | Icecast, network stream, recording, HLS |
| FLAC, lossless, as played | FLAC | lossless | the player's | the player's | Network stream, recording |
| WAV, as played | WAV | lossless | the player's | the player's | Recording |

### Advanced

**Advanced** on shows the encoding's own fields and uses them instead of the preset:

| Field | What it takes |
| --- | --- |
| Encoding | The codec. What the list offers is what the encoder can make for that destination; what the destination takes is the destination's to say, and the status says when it refuses. |
| Bitrate | kbit/s, any value. Commonly 128 for MP3 and AAC, 64 to 96 for Opus, 192 or 256 for MP2. Nothing for FLAC and WAV. |
| Sample rate | Hz, any value, or 0 for the player's own rate. A rate that is set gives one continuous stream at that rate whatever the player plays, converted in the core without loss, so a listener hears no seam when the player changes format; 0 follows the player, and the stream starts anew at each change. |
| Channels | Stereo, mono, or the player's own. |

The plugin refuses nothing here. A server that cannot take a codec, or an encoder that cannot make a bitrate, says so in the status, and the uplink waits and tries again. That is deliberate: the destination decides, not the page.

### Keep the stream up

With **Keep the stream up** on (the default), the uplink stays up with silence of its own making while the player pauses or stops, from the moment the uplink is on. A server sees a mount that is always there, a listener's player stays connected, an HLS playlist keeps moving. Off, the uplink follows the player: the connection closes when playback stops and opens again when it starts. The status marks an uplink carrying its own silence.

### Stream name

What listeners see as the stream's name, where the destination shows one: the Icecast mount's name, the network stream's ICY name.

## Watching the programme

| Field | What it does |
| --- | --- |
| Watch the programme | Say in the status, and on the dashboard, when the programme has gone silent. |
| Dead-air level | dBFS; the programme below it counts as silent. −60 is the usual floor. |
| Dead-air time | Seconds of silence before the status says dead air; 0 never. |
| Dashboard | The core's own live page on a port of the player. |
| Dashboard port | The port the dashboard is served on; 8020 unless taken. |
| Dashboard address | How browsers reach this player: empty uses the address found on the player's own network interface (shown as the field's placeholder), which works where `.local` names do not resolve; a host name or an IP address of your own when the player is reached another way. |

The [[Dashboard]] page has the page itself; [[Status-and-Monitoring]] has the dead-air watch and the status button.

## Where the settings live

The page's values are kept in the plugin's own configuration (`/data/configuration/audio_interface/outcast/config.json`), as every Volumio plugin keeps them; from them the plugin writes the core's `uplinks.json` beside it and tells the core to reload. Passwords and keys are in those files and nowhere else: never in the status, never in a log, never on the dashboard.
