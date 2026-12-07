# Licences and releases

## The plugin

Outcast Uplink, the plugin, the core, the lite and its client, is MIT licensed, as the repository's [LICENSE](https://github.com/foonerd/outcast/blob/main/LICENSE) says. It is part of the evo framework, designed, built and maintained by one developer in his own time; sponsorship through GitHub Sponsors or Ko-fi is a thank-you, not a purchase.

## Lineage

Outcast Uplink is part of the [evo framework](https://evoframework.org). The experience it rests on came from the framework's evo-device-audio work: a player's sound taken from its own audio chain by a tap that never touches it, measured, and carried on. The components below, evotap and evopeg, are the framework's pieces, built for this and for Glass; every name beginning with evo is a direct or derived part of that work.

## The components

| Component | What it is | Licence | Where |
| --- | --- | --- | --- |
| [evotap](https://github.com/foonerd/evotap) | The ALSA plugin the sound passes through and the ring it writes. | See its repository. | `lib/libevotap.so` in the plugin's folder. |
| [evopeg](https://github.com/foonerd/evopeg) | FFmpeg built down to encoding and muxing from a pipe to a pipe: the encoders (MP3, AAC, MP2, Opus, Vorbis, FLAC, WAV) and the muxers (Ogg, ADTS, MPEG-TS, FLV, fragmented MP4). | LGPL, as FFmpeg built without GPL components; the licences and the corresponding source are in its releases. | `bin/evopeg` in the plugin's folder, a child process per encoder. |

The core also carries [symphonia](https://github.com/pdeljanov/Symphonia), a pure-Rust decoder (MPL-2.0) used once per uploaded insert file to make the WAV the mixer plays; it is a library linked into the core, not a component fetched.

The versions are pinned by the repository's `components/*.lock` files; each is fetched in CI at that version and verified against the evo release key before anything of it is packed. The zip's `components.json` names each component's version and every file taken from it with its digest.

## How a release is built and signed

```mermaid
flowchart LR
    TAG["A tag, v0.1.33 say"] --> CI[GitHub Actions]
    CI --> CHECK["The check: format, lints,<br/>tests, docs, the plugin's tests"]
    CHECK --> BUILD["Cross builds: armv7, armv8, x64"]
    BUILD --> FETCH["The components fetched<br/>and verified against the evo key"]
    FETCH --> ZIP["The zip: MANIFEST and MANIFEST.sig inside"]
    ZIP --> SUMS[SHA256SUMS and SHA256SUMS.sig beside it]
    SUMS --> PRE[Published as a pre-release]
    PRE --> LATEST[Promoted by hand once tried on real players]
```

Every release is built by GitHub Actions from a tag; nothing built on a workstation is an asset. The zip carries no node modules: the plugin's are made on the player at install from the npm registry, at the versions the zip's `package-lock.json` pins, as the plugin store asks of every plugin. The zip carries `build.json` naming the commit and `MANIFEST` with every file's SHA-256 and its Ed25519 signature; beside the assets sit `SHA256SUMS` and `SHA256SUMS.sig`. The key is the evo release key, in the repository as `keys/release-signing.pub`. To check a download by hand:

```sh
openssl pkeyutl -verify -pubin -inkey release-signing.pub -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
sha256sum -c --ignore-missing SHA256SUMS
```

A release is published as a pre-release first and promoted to the latest once it has been tried on real players; the plugin store offers the latest.
