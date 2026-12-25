# RTFM-EV Home Assistant add-ons (alpha)

Home Assistant add-on repository for [RTFM-EV](https://github.com/Elektr0Vodka/RTFM-EV), a MeshCore web client.

> **Alpha.** Expect breakage. Keep Home Assistant backups.

## Install

Needs Home Assistant OS or Supervised, on amd64 or aarch64.

1. **Settings > Apps > Install app** (older Home Assistant versions: **Settings > Add-ons > Add-on Store**), three-dot menu, **Repositories**, add `https://github.com/Elektr0Vodka/RTFM-EV-hassio`.
2. Install one of:
   - **RTFM-EV**: follows releases. **Not available yet**: there is no release to install.
   - **RTFM-EV (edge)**: follows every change on `main`.

   Run one at a time; both want the same radio.
3. Set the radio address on the **Configuration** tab and start it.

## Add-ons

| Folder | Name | Image tag |
| --- | --- | --- |
| `rtfm-ev` | RTFM-EV | release, numeric (`3.18.0-EV.0.3` -> `3.18.0.0.3`) |
| `rtfm-ev-edge` | RTFM-EV (edge) | every `main` build (`3.18.0.0.2.<run>`) |

Both use the image `ghcr.io/elektr0vodka/rtfm-ev`, built for amd64 and arm64.

## Maintenance

The `version:` lines are bumped by the `bump-ha-addon` job in RTFM-EV's `.github/workflows/publish-docker.yml`. It needs the secret `HA_ADDON_REPO_TOKEN` in Elektr0Vodka/RTFM-EV, a token with write access (contents) to this repository. Edit the rest of each `config.yaml` by hand; keep the `version:` line on one line at the top level.
