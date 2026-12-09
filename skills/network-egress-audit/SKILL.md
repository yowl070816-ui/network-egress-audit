---
name: network-egress-audit
description: >-
  Triage Claude access, login, connection, and account-status issues using
  official support and appeal information. Audit authorized proxies, VPNs,
  or tunnels for DNS, WebRTC, IPv4/IPv6 egress, and path MTU when connection
  evidence points to a network issue.
---

# Claude usage, account status, and connectivity

## Triage Claude issues

1. Capture the exact error, timestamp and time zone, product surface, and any official notice. Distinguish an explicit account restriction from a loading, sign-in, or network error. Record what changed immediately before the issue and what still works.
2. For service failures, check [Claude status](https://status.claude.com/). For eligibility, check the user's actual location against the [supported regions policy](https://www.anthropic.com/legal/supported-regions). For sign-in problems, consult the [official login guide](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account).
3. If Claude explicitly reports suspension or termination, direct the user to the [official appeal instructions](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals). If asked, draft a factual timeline for the user to submit through the official channel. Keep credentials, verification codes and identity documents out of the draft. For account-access or billing questions, point to [Claude support](https://support.claude.com/en/articles/9015913-how-to-get-support).
4. Use the network workflow below when observed symptoms differ across authorized paths or suggest packet-size, routing, or name-resolution issues. Treat account status and network observations as separate evidence. Label the cause of a restriction unverified when the platform has supplied no case-specific reason.

## Consult the matching reference

- [Account case and evidence](references/01-account-case.md) for timeline reconstruction and causal uncertainty.
- [Network environment](references/02-network-environment.md) and [usage logs](references/03-usage-and-logs.md) for connectivity and symptom evidence.
- [Billing and verification](references/04-billing-and-verification.md) and [account lifecycle](references/05-account-lifecycle.md) for subscription status and maintenance.
- [Troubleshooting and appeals](references/06-troubleshooting-and-appeals.md) for symptom-specific next steps. Use the [one-page checklist](references/07-quick-checklist.md) to summarize actions.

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
