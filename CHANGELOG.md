# Changelog

## 0.3.0 - 2026-10-04

- Upgrade the bundled data plane to Tailcat v0.7.0, gaining UDP exit-node forwarding, reliable
  Windows localhost serving, `browse`, `exec`, improved SCP compatibility, Android support, and
  upstream transport performance improvements.
- Rebase the opt-in UDP serving patch onto Tailcat's native UDP forwarding implementation while
  retaining narrowly filtered `ServerProcess(udp=...)` ports and rejecting unusable port zero.
- Refresh Python and uv build pins plus locked Python dependencies.
- Replace noisy daily upstream-check failures with a weekly, deduplicated GitHub issue.

## 0.2.3 - 2026-09-08

- Add typed synchronous and asyncio UDP connections that preserve datagram boundaries through
  Tailcat's SOCKS5 UDP relay.
- Add opt-in `ServerProcess(udp=...)` forwarding from Tailcat UDP ports to matching loopback UDP
  ports, with a real encrypted UDP wheel smoke test.
- Create GitHub Releases automatically after successful Trusted Publishing, attaching all wheels,
  the source distribution, and SHA-256 checksums.

## 0.2.2 - 2026-09-08

- Use Tailcat's declarative `serve` subcommand in managed Python server processes.
- Add typed sync/async server options for DERP-map selection, PSK policy, file roots, and SSH
  authorized-key sources.
- Add a verified Windows ARM64 platform wheel target.
- Replace the monolithic README with task-oriented recipes, API, troubleshooting, architecture,
  contributor, build, security, and release documentation.
- Export `BackendNotFound` and `ServerStartError` from the public package and report the current
  version in DERP-map requests.

## 0.2.1 - 2026-09-08

- Match upstream token rejection for trailing CBOR data, signed 64-bit overflows, and malformed
  embedded DERP field types.
- Preserve unknown connection-token extensions across Python parsing and resolution for forward
  compatibility, including fields nested in embedded DERP regions and nodes.
- Add a scheduled check that reports when a newer stable Tailcat release is available.

## 0.2.0 - 2026-09-04

- Upgrade the bundled data plane from a pre-release Tailcat commit to Tailcat v0.6.0.
- Preserve and display separate discovery keys and WireGuard pre-shared keys in Python token
  parsing and resolution.
- Adopt upstream's smaller official release build tags and remove the now-upstreamed local relay
  patch.
- Gain upstream file transfer, forwarding, UDP, SSH-key authentication, connection reliability,
  and teardown fixes.

## 0.1.1 - 2026-08-29

- Re-license Tailkitty from BSD-3-Clause to MIT. Bundled upstream Tailcat remains BSD-3-Clause.
- Patch and smoke-test Tailcat's controlled relay so wheel CI proves a real peer handshake, not
  merely that the bundled executable starts.

## 0.1.0 - 2026-08-29

- Launch under the Tailkitty distribution, import, and primary CLI name.
- Implement Tailcat token parsing, validation, resolution, DNS destination lookup, and DERP caching
  in Python.
- Add typed synchronous and asyncio client/server process APIs.
- Bundle a pinned upstream data plane in verified wheels for five desktop/server targets.
- Add structured backend diagnostics, reproducible builds, artifact verification, isolated wheel
  smoke tests, CI, release provenance, and trusted-publishing automation.
