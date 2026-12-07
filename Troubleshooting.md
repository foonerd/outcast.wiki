# Troubleshooting

Every message the plugin's page and the status can show, what it means and what to do. The first place to look is always the status button; the second, the [[Dashboard]]; the third, the core's log on [[Logging]].

## The page refuses a save

The page checks what can be checked before anything is written; the message names the field.

| Message | What to do |
| --- | --- |
| The server is missing. | Fill in the server's host name or address. |
| *Field* must be a number from 1 to 65535. | A port. |
| *Field* must be a whole number. | A bitrate, a sample rate, a time: digits only. |
| The mount point must start with / and hold no spaces. | `/live.mp3`, not `live.mp3`. |
| The source password is missing. | The server's source password. |
| The passphrase must be 10 to 79 characters, or empty. | SRT's own rule. |
| The ingest address must look like rtmp://host/application. | Or `rtmps://`; the stream key goes in its own field, not in the address. |
| A stream key is needed. | The platform's key or stream name. |
| HLS must be served on the player, go to an origin, or both. | Serve on the player on, or an origin chosen. |
| The origin address must look like http://host/path/ or https://host/path/. | A folder, with the trailing slash. |
| Packed audio takes AAC or MP3; choose fragmented MP4 for FLAC or Opus. | The segment form and the codec disagree. |
| The endpoint must look like https://host/. | The bucket's endpoint, no bucket name in it. |
| The bucket name must be lower-case letters, digits, dots and dashes. | As S3 names buckets. |
| An access key and a secret key are needed. | Both. |
| The dashboard address must be a host name or an IP address, without http:// or a port. | `studio-pi.lan` or `10.0.0.7`, nothing more. |
| *Field* must hold no quotation marks or line breaks. | A name or a description. |
| The folder must be an absolute path, starting with /. | The recording folder. |
| *Field* must be from *min* to *max*. | A range the page states. For the trim: a number from −12 to 0, such as −3; level is never added, so 3 is refused. |
| The settings could not be saved: … | The plugin's configuration could not be written; the reason follows. The player's `/data` is full or read-only. |

## The programme page refuses a save

| Message | What to do |
| --- | --- |
| Every block needs a start time as HH:MM. | A start for each block. |
| Two blocks start at the same time. | Move one. |
| A block's name must hold no quotation marks or line breaks. | Plain words. |
| A block's source must be the player's queue, a playlist or a web radio. | Choose one. |
| A playlist block needs the playlist's name. | Pick one from the list; the list is the player's own playlists. |
| A web radio block needs the stream's address, http:// or https://. | The stream's address, as the player plays it. |
| An insert needs a WAV file from the jingles folder. | Put the file in `/data/INTERNAL/outcast/jingles` on the player (the `INTERNAL` share) and pick it from the list; WAV only. |
| An insert plays every hour, every so many tracks, or at a block's start. | Choose one. |
| An insert's minute must be 0 to 59, its track count 1 or more, and its level 0 to −60 dB. | As it says. |
| insert *name*: … (in the Since card) | The core could not read or play the file: the reason follows (not a WAV, a format it does not read, too large, or the stream is one-bit audio). |
| Not taken: not a sound file that is read | The upload was not a format the core reads: AAC in M4A, MP3, FLAC, Ogg Vorbis and WAV are; Ogg Opus and WebM are not. Set the recorder to AAC or MP3, or convert on the device. |
| Not taken: an upload of 256 MB at most / longer than three hours | The file is too large or too long for an insert. |
| Not taken: a name of letters, digits, spaces, dots, dashes and underscores | The file's name held nothing usable; rename it on the device. |
| The upload failed: the core does not answer | The page reached the player's address but not the core's port; the core is down, or the address under the button is not how this device reaches the player. |

## Installing the plugin fails

The install dialog shows the install script's lines; a refused install leaves nothing behind, so the next attempt starts clean.

| Message | Meaning | What to do |
| --- | --- | --- |
| ERROR: no core binary for architecture … | The zip has no build for this player's architecture. | A release zip carries `armv7` (also for the universal Raspberry Pi image, `arm`), `armv8` and `x64`; a zip built by hand may not. Install the release. |
| ERROR: the core binary for … does not run on this machine | The build for the detected architecture did not start here. | The player is not what its `VOLUMIO_ARCH` says, or the zip was built for another kernel; report it with the player's `/etc/os-release`. |
| ERROR: npm is not on this player; the plugin's modules cannot be installed | The install makes the plugin's node modules on the player, as the plugin store asks, and found no npm. | Every Volumio player has it under `/usr/bin/npm`; a player without it is not a Volumio image the plugin knows. |
| ERROR: the plugin's modules could not be installed from the npm registry; is the player online? | The modules are fetched from the npm registry at install, at the versions the zip's lock file pins, and the fetch failed. | Give the player the internet and install again; the install dialog's log names the registry's error. |
| ERROR: the module … did not install | npm finished but the module is not in the plugin's folder. | Install again; if it stays, report it with the install dialog's log. |
| ERROR: the sudoers entry did not validate | The rule that lets the plugin start and stop the core's unit was refused by `visudo`. | The player's sudo is unusual; report it. |

## Enabling the plugin fails

| Message | Meaning | What to do |
| --- | --- | --- |
| The tap library for this player's architecture is missing from the plugin. | The zip did not carry `lib/<arch>/libevotap.so` for this player. | A release zip carries all three builds; a zip built by hand may not. Install the release. |
| The player's ALSA could not load the tap: … | The preflight, a second of sound through the tap into nothing, failed before anything was changed. | The reason follows; a player whose ALSA is unusual (a custom `asound.conf`) is the common cause. Nothing was changed. |
| The audio chain did not take the tap; the change was taken back: … | The chain as written with the tap did not open; the plugin took its contribution back. | The player plays as before. The reason names the chain's problem; another plugin's contribution is the common cause. |
| The core could not be started: … | The systemd unit did not start. | `journalctl -u outcast` on the player says why. |

## The status

| Line | Meaning | What to do |
| --- | --- | --- |
| The core is not running. | The unit is down. | `sudo systemctl status outcast` on the player; the log says why. Disable and enable the plugin to reinstall the unit. |
| The tap is not in the audio chain: … | The chain was written without the tap. | Disable and enable the plugin. |
| The tap was taken out of the audio chain by a later change | Another plugin or an output change rewrote the chain. | Disable and enable the plugin to put it back. |
| The tap is served by another plugin's library, not the same build | Another plugin on the player ships the tap too, and its copy, named last in the audio chain, serves both. It is another build, most often of the same version. | Nothing, while the status shows what is playing. If the status says the core cannot read the ring, update both plugins to their latest. |
| Nothing is playing. | No ring. | The player is stopped, or plays through something that bypasses its chain. Start playback; if the status stays the same, check the chain with the lines above. |

## An uplink's reasons

The reason beside `waiting`, `connecting` or `error` is the uplink's own words, with the destination's answer where there was one.

| Reason | Uplink | Meaning | What to do |
| --- | --- | --- | --- |
| host: failed to lookup address information | any | The name does not resolve. | Check the host name; try the IP address. |
| connect: Connection refused | any | Nothing listens on that port. | Check the port, and that the server is up. |
| no answer from host:port within N s | SRT, transport stream, RTMP | The host is there but did not answer in time. | A firewall, or a listener not yet up. |
| refused: … | Icecast, SHOUTcast, RTMP | The server answered and said no; its words follow. | A wrong password, mount, stream key or application, or a codec the server does not take. |
| the server closed the connection while asking to publish | RTMP | The ingest hung up at the publish request. | Usually a wrong stream key or application. |
| peer stalled: N bytes not taken for M s | Icecast, transport stream | The destination stopped reading; the connection is dropped and made again. | A server that froze or a link that went; nothing to do here. |
| connection lost: … / link lost: … | any | The connection ended; it is made again. | Nothing, unless it keeps happening: then the path. |
| encoder: … / encoder gone: … | any | The encoder child failed or ended. | The reason follows; a bitrate or rate the codec cannot do is the common cause. Choose a preset. |
| … during the handshake / host: not a name TLS takes / no certificate in it | RTMPS, HTTPS origins | TLS failed. | The certificate does not cover the name, or the authority is not trusted: give the authority's PEM file under Advanced for a private server. |
| cannot listen on port N: Address in use | network stream, HLS, dashboard | The port is taken on the player. | Another port. Volumio itself uses 80, 3000 and 8001. |
| origin: … / name: the origin answered 4xx or 5xx | HLS | The origin refused or failed; the player's own playlist goes on. | 401 or 403: the user, the password, the keys or the bucket's policy. 404: the folder or the bucket does not exist. 5xx: the origin's own trouble. |
| listener refused: N already | network stream | The listener limit is reached. | Raise it, up to 64. |
| title not taken: … | Icecast, SHOUTcast | The metadata push was refused. | The server's admin password for SHOUTcast, or a mount the credentials do not cover. The stream itself goes on. |

## The dashboard

| Symptom | What to do |
| --- | --- |
| The buttons are not on the Status section. | The dashboard is off in Watching the programme, or the player has no network address the plugin could find. Switch it on; set the address. |
| The page does not open from the button. | The address under the button is how the plugin thinks browsers reach the player; set **Dashboard address** to the name or address you use. |
| The page says "the core does not answer". | The core is down, or the port changed. The status button says which. |
| The page opened in a tab with no way back. | Use **Open the dashboard here** instead; or the page's own Close button. |
| The Level card says "each second", and the bars step once a second. | The page does not have the level's stream and reads the status instead. Eight pages can hold the stream at once: close the ones left open on other devices and the page takes a place within five seconds. A proxy between the browser and the player that holds a response back until it ends does the same; open the page at the player's own address. |

## Still stuck

The core's log has the whole story, every connection attempt with its reason: [[Logging]]. For an issue on [GitHub](https://github.com/foonerd/outcast/issues), send a log report from the player's `http://<player>/dev` page (**Send Log or bug report**: a line on what you were doing, Send, copy the address it gives) and put that address in the issue with the status text and the player's model and Volumio version. Passwords and keys never appear in the log.
