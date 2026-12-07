# Status and monitoring

The Status section's **Show status** button says what the player is playing as the tap sees it, the programme's level from the tap's meter, dead air when there has been any, whether the tap is in the audio chain, and where each uplink stands. The [[Dashboard]] shows the same, live.

## What the status says

| Line | Meaning |
| --- | --- |
| Playing: 44100 Hz, 2 channels, S16_LE; 3 streams so far, 63.5 MB carried | The ring the core follows: the rate, the channels and the sample format of what the player sends to its sound card; how many streams (one per format the player played) and how many bytes it has taken. |
| Nothing is playing | No ring: the player is stopped, or playing nothing through its audio chain. |
| Level: peak −6.3 dBFS, RMS −14.8 dBFS | The newest reading of the tap's meter, the loudest channel, as sent: less the trim when one is set. |
| Dead air: 42 s below the level | The programme has been below the dead-air level for longer than the dead-air time. |
| The tap is in the audio chain | What the plugin registered is in place. |
| The tap is not in the audio chain: … | The chain did not take it; [[Troubleshooting]] has the reasons. |
| The tap was taken out of the audio chain by a later change | Another plugin or a setting rewrote the chain without the tap; disable and enable the plugin to put it back. |
| The tap is served by another plugin's copy of the same library | Two plugins on the player ship the tap (Glass and Outcast both do); ALSA loads the last one named in the audio chain for both, and it is the same file as Outcast's own, byte for byte. Nothing to do. |
| The tap is served by another plugin's library, not the same build | The other plugin's copy serves both taps and is another build of the tap: most often the same version built another day (Glass builds the tap with each of its releases), sometimes a newer or an older one. The rings the tap writes are the contract between it and the core, with a version of their own that every evotap so far shares; a ring the core cannot read is refused, and the status says so. Nothing to do while the status shows what is playing and the uplinks carry it. |
| Icecast: connected (radio.example.org:8000/radio.mp3) | One line per uplink: its name, its state, where it goes. |
| RTMP: waiting, refused: … | An uplink that is not up, with its last error. |

## The states

| State | Meaning |
| --- | --- |
| `starting` | The worker has just been made and has not yet connected. |
| `idle` | Nothing to do: the player is silent and this uplink does not keep itself up with silence (a recording, or keep-alive off). |
| `connecting` | A connection is being made, after a stall or a loss. |
| `waiting` | The last attempt failed; the uplink is waiting out a backoff before the next. The reason is beside it. |
| `connected` | The link is up and carrying the stream (Icecast, SHOUTcast, RTMP, SRT, transport stream). |
| `streaming` | The stream is being served (the network stream with listeners, HLS cutting segments). |
| `listening` | The network stream's port is open and no one is listening yet. |
| `recording` | A file is open and being written. |
| `error` | Something the uplink cannot get past by trying again: a folder that cannot be written, a port that cannot be bound, a setting the encoder refuses. The reason is beside it. |
| `off` | The uplink is switched off. |

A **silence** mark beside a state means the uplink is carrying silence of its own making because the player stands still (keep-alive).

## The dead-air watch

With **Watch the programme** on, the core watches the programme's level from the tap's meter, as it is sent (less the trim, when one is set on the page's Programme level section), and says dead air when the programme has been below the **dead-air level** for longer than the **dead-air time**: the player playing silence, or playing nothing. The status says it with the seconds, the dashboard shows a red badge. −60 dBFS is the usual floor; 30 s the usual time; 0 s never.

```mermaid
stateDiagram-v2
    [*] --> OnAir: the level rises above the floor
    OnAir --> Quiet: the level falls below the floor
    Quiet --> OnAir: the level rises again
    Quiet --> DeadAir: quiet for longer than the dead-air time
    DeadAir --> OnAir: the level rises again
```

Dead air is a report, not an action: the core takes nothing off air and plays nothing in. What to do about it is the station's.

## Dead air and keep-alive are different things

Keep-alive is what an uplink does when the player stands still: it sends silence so the mount, the link or the playlist stays up. Dead air is what the status says about the programme: it has been silent for a while, whether the player is stopped or is playing a silent track. An uplink can be `connected` with a silence mark and the status say dead air at the same time; that is the usual picture of a player left stopped with keep-alive on.
