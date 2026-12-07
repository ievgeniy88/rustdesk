# Boft's RustDesk build

RustDesk 1.5.3 for Boft's photo terminals (Windows x64), built by `.github/workflows/boft-windows.yml` (manual runs).
Branch `boft-1.5.3` = tag 1.5.3 (95cca3f) + Boft's commits; upstream's own workflows are removed on this branch.

Why a build of our own: Privacy mode that survives a short drop, the connection window and tray icon hidden, and the
server built in (custom-client config signed with our key). AGPL-3.0, as upstream: this branch is the source.

Changes:
- `src/ipc.rs`: `hide_cm` answers without the Pro/custom-client gate, so the connection window can be hidden
  (still needs approve mode password, permanent password only and `allow-hide-cm` = Y).
- `src/common.rs`: `KEY` in `read_custom_client` is ours. `boft/custom.txt` (from `boft/custom.json` by
  `boft/sign-custom.sh <key>`) is built into the binary (`include_str!` in `load_custom_client`; a
  `custom.txt` next to `rustdesk.exe` made the service's `--server` loop, and is now ignored), and `core_main`
  logs whether it loaded: tray icon hidden, settings locked (command-line
  settings still allowed), auto-update off; our server and key as defaults. **No `app-name`**: the name builds the
  config file names, so it stays "RustDesk" and every terminal keeps its ID and password.
- `src/privacy_mode.rs`, `src/privacy_mode/win_topmost_window.rs`, `src/server/connection.rs`: **Privacy mode
  grace.** When the connection that owns privacy mode drops (any close but the viewer's own, the connection manager,
  auto disconnect and the like), the cover and the input block stay for 120 s (`BOFT_GRACE_SECS`). A remote login
  meanwhile is let in and takes privacy mode over at authorization (its viewer is told it is on); so does a login from
  the owner's viewer ID while the old link has not timed out yet. Nobody back in 120 s: privacy mode goes off. Only the
  topmost-window implementation (exclude-from-capture and magnifier, i.e. Privacy mode 1) hands over; the others keep
  stock behaviour.
  `src/virtual_display_manager.rs`: the Amyuni driver's `reset_all()`, run when the last remote connection goes,
  leaves privacy mode on while a grace is pending (stock turns it off for any owner, which took the cover down 0.14 s
  after each drop).
- `src/hbbs_http/sync.rs`: **quiet when idle.** Without a session the heartbeat to the API server goes every 10 min
  (stock 15 s) and sysinfo once a day (stock every 2 min, as rd.boft.ru never answers `SYSINFO_UPDATED`); in a
  session it stays every 3 s, and the first beat after the session ends goes out at once (stock: up to 15 s later).
  Each post is a new TLS connection, so with ~45 terminals the idle beats were ~17 KB/s out of rd.boft.ru.
- `libs/hbb_common` (our fork github.com/ievgeniy88/hbb_common, branch `boft-fae47e02` = upstream's `fae47e02` +
  one commit; `.gitmodules` points there): **the ID survives a Windows shutdown.** The config's ID and password are
  encrypted with the machine uid (MachineGuid). While Windows shuts down the registry answers that read with
  ERROR_WRITE_PROTECT (19), and stock `get_uuid()` then falls back to the key pair: `Config::load` can't decrypt the
  ID, generates one from the MAC and stores the config encrypted with the key pair, so the next boot can't decrypt
  it either and the computer keeps the new ID for good (terminals lost their ID after about one restart in 200). On
  that error the process now exits before it reads or writes the config; other errors keep the fallback. The
  workflow runs its test (`boft_shutdown_registry_error`).
- `src/privacy_mode/win_topmost_window.rs`: **a started broker gets 5 s** (stock 1 s) to show its first privacy
  window before it is killed (`BOFT_BROKER_START_WAIT_MILLIS`); B0109 never made it in 1 s.
