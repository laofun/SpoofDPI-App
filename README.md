<img src="Other/Readme/Logo.png" width="110" height="110"/>

# SpoofDPI App

A simple **macOS** menu-bar app that bypasses Deep Packet Inspection (DPI) so blocked or throttled sites (e.g. **YouTube**) work normally again. It is a thin GUI around the [SpoofDPI](https://github.com/xvzc/SpoofDPI) proxy by [@xvzc](https://github.com/xvzc).

> This is a personal fork of [SpoofDPIApp/SpoofDPI-App](https://github.com/SpoofDPIApp/SpoofDPI-App), updated to SpoofDPI **1.8.2**, trimmed to **Apple Silicon only**, without Firebase analytics, and built locally with ad-hoc signing.

## How it works

The app bundles the SpoofDPI binary for Apple Silicon. When protection is enabled it launches it as a local HTTP proxy (`127.0.0.1:8080`) and lets SpoofDPI configure the macOS system proxy. A watchdog restarts the proxy if it exits; disabling protection or quitting the app stops it and restores the network settings.

The window can be closed — the app keeps running behind the glasses icon in the menu bar.

## Requirements

- macOS 13 Ventura or later
- Apple Silicon Mac (M1 or newer)
- To build: Xcode 16+, [GitHub CLI](https://cli.github.com) (`gh`, only for `make update-core`)

## Build

```sh
make            # build (arm64) → re-sign → dist/SpoofDPI.App.zip
make install    # build, sign, replace /Applications/SpoofDPI App.app and relaunch
make help       # list all targets
```

| Target | Description |
| --- | --- |
| `build` | Release build with `xcodebuild`, unsigned, into `build/` |
| `dist` | Copy the app into `dist/` |
| `sign` | Re-sign `dist/SpoofDPI App.app` (inside-out) and verify |
| `zip` | Create `dist/SpoofDPI.App.zip` |
| `run` | Launch the signed app from `dist/` |
| `install` / `uninstall` | Quit the running app, then install into / remove from `/Applications` |
| `bump` | Increment the build number in the project and `Other/ActualBuildNumber.txt` |
| `version` | Print app version, build number and embedded SpoofDPI version |
| `check-core` | Check whether a newer SpoofDPI release exists |
| `update-core` | Download a SpoofDPI release, verify checksums, replace the embedded binary |
| `upgrade` | `update-core` + `install` |
| `proxy-reset` | Turn off the system proxy on all network services (after a crash) |
| `clean` | Remove `build/` and `dist/` |

### Signing

The app is signed with the self-signed Keychain identity **`SpoofDPI Local`** when it exists, otherwise ad-hoc (a stable signature across rebuilds, so the login item and macOS permissions persist). Create it once in Keychain Access → Certificate Assistant → Create a Certificate… (Identity Type: *Self Signed Root*, Certificate Type: *Code Signing*).

To force ad-hoc signing:

```sh
make SIGN_IDENTITY=-
```

Extra `codesign` flags can be passed through `SIGN_FLAGS`, e.g. `SIGN_FLAGS="--options runtime"`.

### Updating SpoofDPI

The app checks the latest SpoofDPI release every 3 days (and via *Check for Updates*) and shows an alert when a newer core is out. Then run:

```sh
make upgrade                         # latest core → rebuild → reinstall into /Applications
make check-core                      # just check (exit 1 if a newer release exists)
make update-core CORE_VERSION=1.8.2  # pin a specific version, without installing
```

This updates `SpoofDPI App/Other/Binaries/spoofdpi-arm` and `Constants.libraryVersion`. Check the upstream changelog for CLI changes — the app always passes `--no-tui --auto-configure-network` (see `Constants.libraryDefaultParameters`).

## Install

1. Run `make install` (or unzip `dist/SpoofDPI.App.zip` into `/Applications`).
2. First launch: right-click the app → **Open** → confirm. Locally signed apps are not notarized, so a plain double-click may be blocked the first time.
3. If macOS still refuses to open it, remove the quarantine flag:

   ```sh
   xattr -dr com.apple.quarantine "/Applications/SpoofDPI App.app"
   ```

## Custom parameters

The gear button → *SpoofDPI launch parameters* accepts extra SpoofDPI flags, appended after the defaults (`--no-tui --auto-configure-network`, no need to type them). Examples:

```
--dns-mode https                      # good default when the ISP poisons DNS
--desync-tls-disorder
--desync-tls-split-mode chunk:1
```

Run `"SpoofDPI App/Other/Binaries/spoofdpi-arm" --help` or see the [SpoofDPI docs](https://spoofdpi.xvzc.dev) for all options.

## Per-domain config

Flags apply to every site. To bypass only the blocked domains and leave everything else untouched, use a TOML config: gear button → **Edit Config File…** opens (and creates) `~/.config/spoofdpi/spoofdpi.toml`, which SpoofDPI loads automatically. Keep the launch parameters field **empty** — flags override the global values in the file. Toggle *DPI protection* off and on after editing.

```toml
# Optional: set false on IPv4-only networks to skip AAAA lookups
ipv6 = false

# Other sites (and Tailscale MagicDNS *.ts.net / *.local): behave as if SpoofDPI were not there
[dns]
mode = "system"

[desync.tls]
skip = true

# Blocked domains only: DNS over HTTPS + TLS ClientHello split
[[dns.rules]]
name = "blocked-domains"
priority = 50
match = { domains = ["blocked-site.com", "*.blocked-site.com"] }
mode = "https"

[[desync.tls.rules]]
name = "blocked-domains"
priority = 50
match = { domains = ["blocked-site.com", "*.blocked-site.com"] }
skip = false
split-mode = "first-byte"
```

Since SpoofDPI 1.7, DNS answers are always cached (`dns.cache` is ignored), `[https]` was renamed to `[desync.tls]`, and per-domain rules live under `[[dns.rules]]`, `[[desync.tls.rules]]`, etc.

### Running alongside Tailscale

- Keep `[dns] mode = "system"` globally so MagicDNS (`*.ts.net`, `*.local`) continues to use Tailscale's resolver. If you switch global DNS to `https`, add `mode = "system"` rules for `*.ts.net`, `*.local`, and private ranges.
- Turn off *DPI protection* while using a Tailscale exit node (traffic is already tunnelled through the exit node and no longer hits your local ISP's DPI).
- After switching networks or toggling an exit node, toggle *DPI protection* off and on so SpoofDPI re-detects the default route.

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| Stuck at *Initialization…* | SpoofDPI exits on invalid or duplicated flags. Run the binary by hand (below) to see the error. |
| Stuck at *Initialization…* with `fake-preflight` | Fake packets need pcap/BPF (root); the app runs unprivileged. Don't use `fake-preflight`. |
| Site blocked even through the proxy | Often DNS poisoning by the router/ISP resolver (`dig blocked-site.com` returns `127.0.0.1` or a wrong IP). Use `dns.mode = "https"`. |
| `RST` / unstable connection with default `sni` split | Some ISPs still reset `split-mode = "sni"`. Test alternatives with `spoofdpi livetest` (below); `first-byte` is lightweight and often 5/5 where `sni` fails. |
| `curl` fails with `403` on Cloudflare sites | `403` means TLS passed DPI and Cloudflare challenged `curl`'s User-Agent. Test in the browser. |
| `WRN no usable IPv6 route` at startup | Harmless on IPv4-only networks; setting `ipv6 = false` in `spoofdpi.toml` skips AAAA queries (the startup egress probe still logs the warning). |
| No internet after a crash | `make proxy-reset` |

Compare unprivileged split modes directly with SpoofDPI's built-in `livetest` (skip fake-packet flags since the app runs without root):

```sh
B="/Applications/SpoofDPI App.app/Contents/Resources/spoofdpi-arm"
"$B" livetest --host blocked-site.com --dns-mode https --repeat 5 \
  --add "--desync-tls-split-mode sni --desync-tls-disorder" \
  --add "--desync-tls-split-mode first-byte" \
  --add "--desync-tls-split-mode chunk:2" \
  --add "--desync-tls-split-mode random"
```

Test a configuration on a spare port without touching the system proxy:

```sh
B="/Applications/SpoofDPI App.app/Contents/Resources/spoofdpi-arm"
"$B" --no-tui --listen-addr 127.0.0.1:18080 --log-level debug &
curl -s -o /dev/null -w "%{http_code}\n" -x http://127.0.0.1:18080 https://blocked-site.com
kill %1
```

The debug log shows which rule matched (`tls_desync … mode=…`), DNS timing and `request blocked` errors.

> **Upgrading from 0.x:** old flags such as `-window-size`, `-enable-doh` or `-system-proxy` no longer exist. Parameters saved with an older version are cleared automatically on first launch.

## Credits

- [SpoofDPI](https://github.com/xvzc/SpoofDPI) by @xvzc — the core proxy (Apache-2.0)
- [SpoofDPI App](https://github.com/SpoofDPIApp/SpoofDPI-App) — the original macOS app
