# Dashboard

The dashboard is a page of the core's own, served from the core's memory on a port of the player, for watching the programme, the level, dead air and every uplink from anything on the network: the level as it moves, the rest a second at a time. It is the same status the plugin's status button shows, live, on a page made for a studio wall, a second screen, a phone.

<p align="center"><img src="images/dashboard.png" width="900" alt="The dashboard"></p>

## Opening it

The Status section of the plugin's page has two buttons:

| Button | What it does | When to use it |
| --- | --- | --- |
| Open the dashboard here | Shows the page inside Volumio's own page, with Volumio's arrow back at the top. | On the player's own screen, in the Volumio app, or anywhere a new tab would have no way back. |
| Open the dashboard in a new tab | Opens the page in a tab of its own; its address is written under the button. | On a second screen, another device, or to bookmark it. |

<p align="center"><img src="images/settings-status.png" width="760" alt="The Status section's buttons"></p>

The address is `http://<player>:8020/` unless the port was changed; type it into any browser on the network. The page itself carries a Close button at the top right whenever it is the window: the window closes where the browser allows it, else the page steps back, else it goes to the player's own page. Inside Volumio's page there is no Close button, because Volumio's arrow is the way out.

<p align="center"><img src="images/dashboard-in-volumio.png" width="760" alt="The dashboard inside Volumio's page, with the arrow back"></p>

## What it shows

| Part | What is in it |
| --- | --- |
| Header | The core's version, the tap's tag, how long the core has been up, and the last thing that went wrong outside an uplink, if anything. |
| Programme | What the player is playing as the tap sees it (the rate, the channels, the sample format, DSD when it is), the title the player shows, how many streams the core has followed and how much it has carried, dead air, and the trim when one is set ([[Settings]], Programme level). The badge says **on air**, **silent** (the player is not playing) or **dead air**. |
| Player | The machine under the uplinks, read once a second from what the kernel keeps (no process is run): the whole player's CPU with the load averages over 1, 5 and 15 minutes; Outcast's own share, the core and its encoders together, with the encoders' alone; memory used and Outcast's own; the processor's temperature where the player has a sensor, amber from 70 °C and red from 80; and what goes out, the uplinks' total and the player's interface. |
| Since | What happened since the core started, or since the card's **Clear**: dead-air events with their time in all and the last one; connections made again, in all and by uplink; errors, with the last one and its time; the peaks of CPU, Outcast's share, temperature and listeners; bytes carried and the uplinks' average rate; bytes lost and pieces dropped; and the last events with their times (dead air and back on air, an uplink lost and back, an error, the uplinks' start, the clearing). Clear starts the counts again from now, for every viewer; it is the page's one write and touches nothing else. |
| Played | The titles the player showed, newest on top with its running time, each with the time it began and how long it ran. Twenty are kept. |
| Level | The programme as sent: what the tap measures less the trim, which the card's title names when one is set (**trimmed −3 dB**). A meter bridge across the page that moves with the sound: the core sends the page the tap's measurements about thirty times a second, each send the highest of every measurement since the one before, so no peak between two is missed. Left and right on a scaled trough with the zones marked (green to −12 dBFS, amber to −3, red above); the bars rise at once and fall at a programme meter's pace, 20 dB in 1.7 seconds; the instant peak is a thin line, the held peak a marker let go after three seconds and red at full scale; the dead-air floor is a dashed line where it is set. Readouts: the peak hold per channel, RMS over ten seconds, the highest peak of the last minute, balance in dB with the louder side named, overs (the times the programme as sent stood at full scale since the Since card's mark; music mastered to full scale touches it measurement after measurement, so those within a second of each other are one over) and the floor with "on air" or the quiet seconds. Under them, the last minute, moving as the meter does: RMS left and right as two lines, the peaks above them, the floor dashed, a gap wherever there was no level. It is kept at ten points a second and drawn against the clock, so the trace glides and shows what happens inside a second; the measured points are joined as they are. The card's title says **live** while the page has the level's stream, and **each second** when it reads the status instead: the page in a browser without event streams, or behind something that holds them back. Then the meter and the minute move a point a second. "No level" means the tap is not measuring: nothing is playing. |
| Uplinks | One row per uplink: its name and id, its state as a badge, where it goes, its counters, and its last error while it is not up. The title says how many are up. |

The header carries a clock, the time of the device looking at the page. Under it, a tab bar as Glass's manager has: **Dashboard**, **DJ mode** (the programme page, [[DJ-Mode]]) and **About**: what Outcast Uplink is, with its version, repository, wiki and releases; the [evo framework](https://evoframework.org) it is part of, with a code to scan; what it is built of, with the licences; and how to support it. About is a page of the core's at `/about` on the same port, like the other two.

The states and what each means are on [[Status-and-Monitoring]]. The counters by kind:

| Uplink | Counters |
| --- | --- |
| Every uplink | Bytes sent or written, time since the state last changed, connections made again, what its encoder costs (percent of all the player's cores, last second), silence (the uplink is carrying its own silence because the player stands still). |
| Icecast, RTMP, transport stream | Pieces of the stream dropped for not keeping up, if any. |
| SRT | The link's round trip in milliseconds and the packets lost on the way, as the listener reports them. |
| HLS | Segments cut, segments waiting for the origin, connections open on the player's HLS server, requests refused at its connection limit; a **playlist** link. |
| Network stream | Players listening now; a **listen** link. |
| Recording | Files written. |

The **listen** and **playlist** links are built from the address the page was opened at, so they work from whatever device is looking.

## Settings

In the Watching the programme section of the plugin's page:

| Field | What it does |
| --- | --- |
| Dashboard | On or off. Off, the port is closed and the Status section's buttons go away. |
| Dashboard port | 8020 unless taken. A port the core cannot bind is said in the status's last-error line, and the uplinks go on without the page. |
| Dashboard address | How browsers reach this player, for the buttons' links. Empty uses the address found on the player's own network interface, shown as the field's placeholder, which needs no name service at all and so works on networks where `.local` names do not resolve. Set a host name or an IP address of your own when the player is reached another way: a name you keep in your own DNS, another interface, a proxy in front of the player. No `http://`, no port. |

## For your own page

The dashboard is a page over two routes, both with `Access-Control-Allow-Origin: *`, so a page of your own on another host can use them too.

`http://<player>:8020/status.json` is the core's status as JSON, the same document the plugin reads, to poll. The fields are those of the status file described on [[Logging]].

`http://<player>:8020/level` is the level as it moves: server-sent events (`text/event-stream`; `new EventSource(...)` in a browser) on a connection that stays open.

```text
data: {"peak_db":[-6.3,-6.7],"rms_db":[-14.8,-15.6],"overs":0}

data: {"none":true}
```

| Event | When | What is in it |
| --- | --- | --- |
| `peak_db`, `rms_db`, `overs` | About thirty times a second while something plays. | Peak and RMS per channel as sent (after the trim), in dBFS to a tenth: the highest of every measurement the tap made since the event before (the tap measures every 1024 frames, 43 times a second at 44.1 kHz). `overs` is how many overs began in the event: measurements at full scale within a second of each other are one, and a stream opened while one stands counts it. |
| `none` | Once a second while there is no level. | Nothing is playing; it also tells a page the stream is alive. |

```mermaid
sequenceDiagram
    participant T as The tap
    participant R as Ring in shared memory
    participant C as The core
    participant P as The page
    T->>R: A measurement every 1024 frames
    P->>C: GET /level, kept open
    loop Thirty times a second
        C->>R: Every measurement since the last look
        C-->>P: One event, the highest of them, less the trim
    end
    P->>P: The bars drawn every frame, falling at a meter's pace
    P->>P: The last minute kept at ten points a second, gliding
```

The server answers `GET` and `HEAD` on `/` and `/status.json`, `GET` on `/level`, `POST /since/clear` (the counts started again, 204), 404 anything else, 405 any other method. It holds eight requests at once and answers the rest with 503 and `Retry-After: 1`, so a flood never costs the player; the level's streams are counted apart, eight of them, a ninth answered 503, so pages left open never take a place a request needs. A page in a background tab closes its stream and opens it again when it is looked at. The page fetches nothing from anywhere else: no script, no font, no stylesheet from outside the player, so it works on an isolated network.

## What it is not

A view, not a control surface. The one thing the page can do is clear its own counts; the settings stay on the plugin's page, where the operator is signed in to Volumio, and nothing on the dashboard reaches an uplink. The page carries no secret either: an uplink's row names the server and the mount, never the password or the stream key.
