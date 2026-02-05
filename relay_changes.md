# Relay Role Changes

This file lists the changes made for the companion relay role in this repo.

## Summary
- Added a companion relay mode flag to the simple repeater build and role label.
- Implemented relay forwarding behavior (zero-hop echo + stealth flooding) for allowed companion clients, while keeping admin/control traffic forwarding normal for remote admin.
- Added a relay companion allowlist ACL permission and CLI commands to manage it.
- Added relay build environments for Heltec v3/v4 and ProMicro.

## File-by-file

### `examples/simple_repeater/MyMesh.h`
- Added `COMPANION_RELAY_MODE` flag handling.
- Role string becomes `companion-relay` when the flag is enabled.

### `examples/simple_repeater/MyMesh.cpp`
- Added relay companion hash parsing and matching helpers.
- Added `relayZeroHop(...)` for direct echo of companion-dest messages.
- Added `relayStealthFlood(...)` to forward flood packets without appending the relay to the path.
- Added `isStealthPayload(...)` to limit stealth handling to message payloads (txt/group/data).
- Added relay decision logic to:
  - Zero-hop echo companion-dest message payloads.
  - Stealth-flood public/group message payloads so the relay stays out of message paths.
  - Forward admin/control/routing traffic normally so remote admin still works.
- Adjusted packet handling to avoid normal retransmit when stealth-flooding.

### `src/helpers/ClientACL.h`
- Added permission bit `PERM_ACL_RELAY_COMPANION` for relay companion allowlist.

### `variants/heltec_v3/platformio.ini`
- Added `env:Heltec_v3_repeater_relay` extending `env:Heltec_v3_repeater` with `-D COMPANION_RELAY_MODE=1`.

### `variants/heltec_v4/platformio.ini`
- Added `env:heltec_v4_repeater_relay` extending `env:heltec_v4_repeater` with `-D COMPANION_RELAY_MODE=1`.

### `variants/promicro/target.cpp`
- Relay mode integration for the ProMicro build path (relay-specific target adjustments).

## CLI Commands (relay mode)
These are available only when built with `COMPANION_RELAY_MODE=1`:
- `relay.companion list`
- `relay.companion add <pubkey>`
- `relay.companion del <pubkey>`

Notes:
- `<pubkey>` expects the full 64-hex public key.
- Relay behavior is intentionally stealthy for message payloads (it does not append itself to paths) while still forwarding admin/control traffic normally for manageability.
