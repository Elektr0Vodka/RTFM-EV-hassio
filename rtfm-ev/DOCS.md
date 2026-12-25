# RTFM-EV (alpha)

> **Not available yet.** There is no RTFM-EV release for this add-on to install. Use **RTFM-EV (edge)** until the first release.

> **Alpha.** Expect breakage. Keep Home Assistant backups, and report problems on [Elektr0Vodka/RTFM-EV](https://github.com/Elektr0Vodka/RTFM-EV/issues).

RTFM-EV is a web client for a MeshCore companion radio. This add-on (newer Home Assistant versions say "app") runs it inside Home Assistant and opens it in the sidebar.

Runs on amd64 and aarch64. aarch64 is built by CI but not yet tested on hardware.

## Setup

1. On the **Configuration** tab set **Radio address** (`tcp_host`) and, if it is not 5000, **Radio port** (`tcp_port`) of your MeshCore companion radio over TCP. Serial and Bluetooth are not supported in the add-on yet.
2. Start the add-on and open **RTFM-EV** in the sidebar.

Run either **RTFM-EV** or **RTFM-EV (edge)**, not both.

## Options

| Option | Default | What it does |
| --- | --- | --- |
| `tcp_host` | (empty) | Companion radio host name or IP address. |
| `tcp_port` | `5000` | Companion radio TCP port. |
| `log_level` | `INFO` | `DEBUG`, `INFO`, `WARNING` or `ERROR`. |
| `allow_direct_access` | `false` | Also answer on the mapped port and to other add-ons. There is no login on that path. |

## Good to know

- A companion radio takes one TCP client at a time. Stop any other RTFM-EV or RemoteTerm that uses the same radio first.
- The database lives in the add-on's own storage and is part of Home Assistant backups. The map tile cache is left out of backups.
- Home Assistant handles sign-in. RTFM-EV only answers requests that come through Home Assistant unless `allow_direct_access` is on.
- **Network scan** and other "my network" features see the add-on's own network, not your LAN. Addresses you type in work.

## Coming from the RemoteTerm add-on

RTFM-EV can take over the contacts, channels and messages of the RemoteTerm add-on through a Home Assistant backup:

- **Let RTFM-EV make the backup:** in RTFM-EV, **Settings > Data and storage > Import from RemoteTerm (Home Assistant)**, **Make a backup now**, then **Import** on the new backup.
- **Make it yourself:** in Home Assistant, **Settings > System > Backups**, make a partial backup of only the RemoteTerm add-on, **without a password**. It then shows up in the same import list.

The import replaces RTFM-EV's database when the add-on restarts; the current database is saved first. Encrypted backups cannot be imported.

More: [Home Assistant add-on](https://github.com/Elektr0Vodka/RTFM-EV/blob/main/docs/install/home-assistant-addon.md).
