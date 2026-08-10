# tv

A redirect. Nothing else lives here.

It points at a home DVB-T server reached through a Cloudflare quick tunnel.
Those tunnels get a new random hostname every time they start, which makes
them impossible to bookmark — so the server publishes its current address here
on each start, and <https://yayayouyou.github.io/tv/> forwards to wherever it
is today.

The page also shows when it was last updated. If that timestamp is old, the
publishing side has stopped rather than the server having moved.

The address it forwards to is not a secret, and is not meant to be: the server
behind it asks for a password. Treat this repository as a phone book entry.

Built by [rtl-dvbt-server](https://github.com/yayayouyou/rtl-dvbt-server),
which runs on [rtl-dvbt-macos](https://github.com/yayayouyou/rtl-dvbt-macos) —
DVB-T reception for RTL2832U dongles on macOS, which is the interesting half.
