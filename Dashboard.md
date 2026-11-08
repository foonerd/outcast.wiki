# Dashboard

The dashboard is a page of the core's own, served from the core's memory on a port of the player, for watching the programme, the level, dead air and every uplink from anything on the network, a second at a time. It is the same status the plugin's status button shows, live, on a page made for a studio wall, a second screen, a phone.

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
| Programme | What the player is playing as the tap sees it (the rate, the channels, the sample format, DSD when it is), the title the player shows, how many streams the core has followed and how much it has carried, and dead air. The badge says **on air**, **silent** (the player is not playing) or **dead air**. |
| Level | RMS and peak per channel from the tap's meter, in dBFS from −60 to 0, the white line the peak. "No level" means the tap is not measuring: nothing is playing. |
| Player | The machine under the uplinks, read once a second from what the kernel keeps (no process is run): the whole player's CPU with the load averages over 1, 5 and 15 minutes; Outcast's own share, the core and its encoders together, with the encoders' alone; memory used and Outcast's own; the processor's temperature where the player has a sensor, amber from 70 °C and red from 80; and what goes out, the uplinks' total and the player's interface. |
| Uplinks | One row per uplink: its name and id, its state as a badge, where it goes, its counters, and its last error while it is not up. The title says how many are up. |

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

The dashboard is a page over one route: `http://<player>:8020/status.json` is the core's status as JSON, the same document the plugin reads, with `Access-Control-Allow-Origin: *`, so a page of your own on another host can poll it too. The fields are those of the status file described on [[Logging]]. The server answers `GET` and `HEAD` on `/` and `/status.json`, 404 anything else, 405 any other method, holds eight connections at once and answers the rest with 503 and `Retry-After: 1`, so a flood never costs the player. The page fetches nothing from anywhere else: no script, no font, no stylesheet from outside the player, so it works on an isolated network.

## What it is not

A view, not a control surface. Nothing on the page changes anything; the settings stay on the plugin's page, where the operator is signed in to Volumio. The page carries no secret either: an uplink's row names the server and the mount, never the password or the stream key.
