# DJ mode

DJ mode makes the programme: the day as blocks, each a source the player has, started at its time. Outcast carries whatever results, as it always has; with DJ mode off nothing of the player's is touched. This is the first stage; jingles and inserts into the stream come later.

<p align="center"><img src="images/dj-mode.png" width="900" alt="The programme page: what is on now, the blocks, the inserts"></p>

## The programme

| Term | Meaning |
| --- | --- |
| Block | A start time (HH:MM, the player's own clock and time zone) and a source. A block runs from its start until the next block's; the last block of the day runs over midnight into the first. The blocks repeat every day. |
| Source | **The player's queue**: nothing is changed for the block; whatever is queued plays. **Playlist**: one of the player's playlists, from the start, on random when set. **Web radio**: a stream by its address, as the player plays any web radio. |
| Soft start | The default: when the block's time comes, the track playing is left to end, then the source starts. |
| On the clock | The source starts at the block's time, cutting the track playing. |
| The presenter's hand | A queue changed by anyone else while a block runs (a track added, the queue replaced) makes DJ mode stand back until the next block starts. **Take over now** on the programme page hands it back at once. |

```mermaid
flowchart LR
    T[The player's clock] --> B{Which block is in force?}
    B -->|a new block, soft| W[Wait for the track to end]
    B -->|a new block, on the clock| A[Tell the player: the playlist, random or not, or the web radio]
    W --> A
    B -->|the same block| N[Nothing]
    Q[The queue changed by hand] --> Y[Stand back until the next block]
    Y -->|Take over now| A
    A --> S[The status and the dashboard say the block, the next, and when DJ mode stands back]
```

## Setting it up

1. On the plugin's page, the **DJ mode** section: the switch, and two buttons that open the programme page, inside Volumio's page or in a tab of its own (the same pair as the dashboard's, at `http://<player>:8020/dj`).
2. On the programme page, **Add a block** for each part of the day: the start time, a name (the playlist's or the radio's name when left empty), the source, random for a playlist, on the clock when a hard start is wanted. **Save**.
3. Switch DJ mode on, on either page. The block in force starts, at the end of the track playing unless it is on the clock.

The page's **Now** card says the block in force and since when, the next block and in how long, and whether DJ mode stands back for the presenter. The dashboard's Programme card carries the same line, and a block's start is an event in the Since card.

## Inserts: jingles, IDs and announcements

An insert is a WAV file played into the stream over the programme, with the programme ducked under it and brought back after. It goes to the uplinks and the recording alone: the room hears the player as before. The files live in the jingles folder on the player, `/data/INTERNAL/outcast/jingles` (the `INTERNAL` share, folder `outcast/jingles`): WAV, 8 to 32 bits or float, any rate, mono or stereo; the core fits them to the stream's rate and channels as it plays them.

| Setting | Meaning |
| --- | --- |
| When | **Every hour at a minute** (the top of the hour at 0); **every N tracks** (counted at the ends of tracks); **at each block's start**. |
| Soft or on the clock | Soft (the default) waits for the track playing to end, five minutes at most where no track ends, as on a web radio; **on the clock** plays at once. |
| Under it | What the programme is taken down to under the insert: a bed at −6 dB, under at −12 dB, well under at −24 dB, or cut. The programme goes down over 0.3 s before the insert and comes back over 0.6 s after it; the insert's own edges are faded. |
| Play now | The insert into the stream at once, from the programme page. |

### Getting a file onto the player

From the programme page itself, on any device that can open it, a phone on the station's network or VPN included: **Upload a file**, or drop a file on the Inserts card. The file lands on the player and is converted there to the WAV the mixer plays, with a progress bar on the way: AAC in M4A (what iPhones and most Android recorders make), MP3, FLAC, Ogg Vorbis or WAV, 256 MB at most, three hours at most. It then stands in the list with its length and size, with **Use** to make an insert of it and **×** to delete it from the player. A recording made on the road is in the stream within the upload's time and a few seconds: upload, Use, Play now, or set it for the next block or the next hour.

Ogg Opus and WebM recordings are not read; a recorder set to AAC or MP3 is. The share and SSH still work for those who have them: the folder is the same.

One insert plays at a time; another due meanwhile waits its turn. A one-bit (DSD) stream carries no inserts, since one-bit audio is not mixed; the Since card notes it. The dashboard's Programme card shows the insert playing, and each one is an event in the Since card and a count in it.

```mermaid
flowchart LR
    P[The programme from the tap] --> M{Mixer in the core}
    J[(A WAV in the jingles folder)] -->|fitted to the stream's rate and channels| M
    M -->|programme ducked, insert over it| U[Every uplink and the recording]
    R[The room's audio] -.->|untouched| R
```

## What it does not do yet

- Fade or crossfade between blocks: a block's source starts as the player starts anything.
- Days of the week or dates: every day is the same programme for now.
- Inserts in MP3 or FLAC: WAV for now.

## Where it lives

The programme is kept beside the plugin's configuration as `dj.json`; the programme page reads and writes it through the player's own socket, as the Volumio page talks to any plugin, and the plugin tells the player what to play through Volumio's own commands. The page is served by the core beside the dashboard and loads its one script, the socket client, from the player itself: nothing from outside.
