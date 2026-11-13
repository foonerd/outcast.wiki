# Quick start

From nothing to the first stream in a few minutes: install the plugin, let it put the tap in the audio chain, point one uplink at a server, watch it on the dashboard.

## 1. Install

| Way | How |
| --- | --- |
| The plugin store | Volumio's Plugins page, Search, Audio Interface: Outcast Uplink. Install, then enable. |
| A release zip | Download `outcast-<version>.zip` from the [releases](https://github.com/foonerd/outcast/releases) (the latest, not a pre-release, unless you were asked to try one). On the player's `http://<player>/dev` page set **Plugins Test Mode** to TRUE; the Plugins page then takes a plugin zip by upload. Install it, then enable it on the Plugins page; set test mode back to FALSE after if you like. Over SSH instead: unzip it into a folder on the player and run `volumio plugin install` inside that folder. |

The zip carries the core, the encoder and the tap for each build (`armv7`, which also serves Volumio's universal Raspberry Pi image that calls itself `arm`; `armv8`; `x64`); the install picks the player's. The install also makes the plugin's node modules on the player from the npm registry, at the versions the lock file in the zip pins, as the plugin store asks of every plugin; the player needs the internet for that half a minute. Every release is signed; [[Licences]] says how to check a download by hand.

## 2. Enable

On enabling, the plugin proves the tap before it takes it into the player's audio chain:

```mermaid
sequenceDiagram
    participant U as You
    participant P as The plugin
    participant A as The player's ALSA
    participant C as The core
    U->>P: Enable
    P->>A: Preflight: load the tap, play a second through it into nothing
    A-->>P: Loaded, or the reason it did not
    P->>A: Register the tap's contribution to the chain, verify the chain as written
    A-->>P: The chain opens, or the contribution is taken back
    P->>C: Start the core's unit
    C-->>P: The status file appears
    P-->>U: The page, and the status: "The tap is in the audio chain"
```

Nothing of the player's own software is modified; the tap is one more link in the chain the player already has, and disabling the plugin takes it out again. Playback goes on through it exactly as before. If anything in this fails, the plugin says why and leaves the chain as it was: [[Troubleshooting]].

## 3. The first uplink

Open the plugin's settings (Plugins, Installed, Outcast Uplink, Settings). Every section is a destination with its own Save; the [[Settings]] page explains the controls they share. For an Icecast server (an AzuraCast station, a hosted radio service, your own Icecast):

<p align="center"><img src="images/settings-icecast.png" width="760" alt="The Icecast section filled in"></p>

| Field | Example |
| --- | --- |
| Icecast uplink | On |
| Server | `icecast.example.net` |
| Port | `8000` |
| Server type | Icecast 2 |
| Mount point | `/live.mp3` |
| Source user | `source` |
| Source password | the server's source password |
| Settings | MP3 128 kbit/s, 44.1 kHz |
| Stream name | what listeners see |
| Keep the stream up | On |

Save. The page says "Saved. The uplinks are being set up." and the core connects within a few seconds. The other destinations are on their own pages: [[RTMP]], [[Transport-Stream]], [[SRT]], [[HLS-and-DASH]], [[Network-Stream]], [[Recording]].

## 4. See it

Play something on the player. The Status section's **Show status** says what the player is playing as the tap sees it and where each uplink stands:

```text
Playing: 44100 Hz, 2 channels, S16_LE; 1 streams so far, 2.4 MB carried.
Level: peak -6.3 dBFS, RMS -14.8 dBFS.
The tap is in the audio chain.
Icecast: connected (icecast.example.net:8000/live.mp3)
```

**Open the dashboard here** shows the same live inside Volumio's page, the level as it moves and the rest a second at a time; **Open the dashboard in a new tab** puts it on a second screen. The [[Dashboard]] page has it all.

<p align="center"><img src="images/dashboard.png" width="900" alt="The dashboard"></p>

## 5. What to expect

- The player never waits on an uplink: a server that is slow, down or gone costs playback nothing; the uplink reconnects by itself and the status says what it is doing.
- The stream's title is what the player's screen shows, for every source the player has.
- With **Keep the stream up** on, the server sees a stream that is always there: silence while the player pauses or stops, the programme when it plays. Off, the stream comes and goes with the player.
- One uplink failing never stops another; each has its own encoder, connection and status.

## Where things are

| Thing | Where |
| --- | --- |
| The plugin's settings | Plugins, Installed, Outcast Uplink, Settings |
| The dashboard | `http://<player>:8020/` |
| The network stream, when on | `http://<player>:<port>/` |
| HLS on the player, when on | `http://<player>:8010/<name>.m3u8` |
| Recordings, when on | `/data/INTERNAL/outcast/recordings`, on the player's `INTERNAL` share |
| The core's log | `sudo journalctl -u outcast` over SSH; [[Logging]] |
