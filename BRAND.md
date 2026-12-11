# SadykhanDesk

SadykhanDesk is a modified build of [RustDesk](https://github.com/rustdesk/rustdesk) 1.4.9,
distributed under the same AGPL-3.0 license (see `LICENSE`).

Changes against upstream tag 1.4.9:

- `libs/hbb_common` is vendored (upstream commit 7e1c392) instead of a git submodule;
- app name, bundle and package ids, icons, logo and theme colors are replaced;
- the default rendezvous server is `macbook-air-admin.tail3fca99.ts.net` with its public key;
- WebSocket transport is forced on, and `check_ws` connects to
  `wss://macbook-air-admin.tail3fca99.ts.net:10000/ws/id` and `/ws/relay` (Tailscale Funnel in front of hbbs and hbbr);
- Linux keeps the stock `rustdesk` package layout, so process, service and `/etc` names
  are pinned to `rustdesk` in `src/platform/linux*.rs` and `src/core_main.rs`;
- `.github/workflows` is trimmed to the platforms this build ships.

The theme patcher comes from [rdgen](https://github.com/bryangerlach/rdgen) (GPL-3.0).
