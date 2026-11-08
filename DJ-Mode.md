# DJ mode

DJ mode makes the programme: the day as blocks, each a source the player has, started at its time. Outcast carries whatever results, as it always has; with DJ mode off nothing of the player's is touched. This is the first stage; jingles and inserts into the stream come later.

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

## What it does not do yet

- Jingles, station IDs and announcements into the stream, on the hour or between tracks: the next stage, mixed in the core so the room's audio is untouched.
- Fade or crossfade between blocks: a block's source starts as the player starts anything.
- Days of the week or dates: every day is the same programme for now.

## Where it lives

The programme is kept beside the plugin's configuration as `dj.json`; the programme page reads and writes it through the player's own socket, as the Volumio page talks to any plugin, and the plugin tells the player what to play through Volumio's own commands. The page is served by the core beside the dashboard and loads its one script, the socket client, from the player itself: nothing from outside.
