---
name: network-egress-audit
description: >-
  Audit an authorized proxy, VPN, or tunnel for IPv4 and IPv6 egress,
  DNS routing, WebRTC address exposure, and path MTU faults. Use when
  applications report inconsistent egress, media takes an unexpected path,
  large transfers stall, or a new network configuration needs verification.
---

# Network egress audit

## Establish the baseline

- Identify the device, OS, application, tunnel mode and version, active profile, destination, and expected egress per address family. Record split routing and expected DNS or media exceptions.
- Use user-controlled or explicitly authorized test endpoints. Gather evidence before changing settings. Record the previous value and rollback procedure for each change.
- Redact raw addresses, credentials, packet captures, and account identifiers from shared reports.

## Run the checks

1. **HTTP egress.** Replace the example URL with a controlled endpoint that returns the connecting address. Run `curl -4 -fsS --max-time 15 https://egress.example.net/ip` and repeat with `-6`. On Windows use `curl.exe`. Test the actual browser if the proxy is browser-only. Via an explicit HTTP proxy, the address family flag may select the connection to the proxy, so confirm the upstream family at the destination. Compare each observed path with policy. When IPv6 should be blocked, first verify reachability from a known-good IPv6 baseline.
2. **DNS.** Query a fresh label under a controlled domain via `Resolve-DnsName <probe-label>.<controlled-domain>` on Windows or `dig <probe-label>.<controlled-domain>` where available. Use a different label to test the target browser. Compare authoritative logs and available route or resolver logs. Record encrypted DNS settings and compare observed paths with policy. Resolver geolocation is supplementary evidence.
3. **WebRTC.** In an authorized test session with controlled STUN/TURN, inspect ICE candidates and the selected pair in `chrome://webrtc-internals`, `edge://webrtc-internals`, or `about:webrtc`. Check which addresses are local, STUN-derived, or relayed, then compare the observed candidates and selected path with policy. If candidate information is unavailable, record whether media connected and mark the address check unverified.
4. **Path MTU.** Use `ping -4 -M do -c 4 -s 1200 <IPv4>` on Linux or `ping -4 -n 4 -f -l 1200 <IPv4>` on Windows with the actual authorized IPv4 address. Repeat with larger payloads up to the applicable interface limit. Compare small and large transfers on the same route and inspect per-flow telemetry with `ss -tin` on Linux. For bulk stalls, prioritize this check after confirming the route. See [the MTU case study](references/mtu-blackhole.md).

## Interpret the evidence

- HTTP, DNS and media exercise different paths. A successful ICMP probe establishes what worked on the tested probe path. A timeout can reflect filtering or loss.
- A TLS or SSH log identifies the last observed stage. Determine packet length and loss using separate evidence.
- Change one variable at a time and keep the route, address family, application version, and payload comparable.
- Report each check as **pass**, **fail**, or **unverified**. Include the expected behavior, observation, commands, remaining uncertainty, and any rerun result. Report account outcomes independently from network findings.
