# NUT vs SSH for Downstream System Management

## Purpose

Evaluate whether downstream systems (servers and Raspberry Pi nodes) should be managed through:

1. NUT (Network UPS Tools) protocol and clients
2. Direct SSH orchestration

This report is scoped to the current project assumptions:
- Homelab environment
- Experimental iteration allowed
- Raspberry Pi 5 control node with touch-only UI
- UART over GPIO used for board communication
- Goal is graceful shutdown and status visibility for downstream systems

## Current Node Profile and Physical Constraints

- Most downstream nodes are Raspberry Pi systems.
- Additional infrastructure includes a managed switch and a Ubiquiti Cloud Gateway router.
- No Windows or macOS nodes are planned at this time.
- Rack format is mini-rack (10 inch class), so traditional full-depth server hardware is not expected.
- Most managed endpoints will be mini PCs or SBCs rather than enterprise rack servers.

## Executive Summary

For this project, the strongest practical pattern is a hybrid:

1. Use NUT where downstream nodes already expose NUT clients or where UPS-aware shutdown coordination is needed.
2. Use SSH as a universal fallback for nodes that do not participate in NUT.
3. Keep one orchestration layer in the UI backend that can target either provider per node.

Why:
- NUT provides power-domain semantics (primary/secondary style workflows, status/events, command model).
- SSH provides broad compatibility and direct control for arbitrary hosts.
- In homelab reality, mixed environments are common, so one protocol only is often too restrictive.

## What NUT Provides

Sources consulted:
- NUT project docs and man pages for upsd, upsmon, upsc
- RFC 9271 protocol document (informational, documents current NUT practice)

Key findings:

1. NUT has a dedicated management model for power events.
- upsd is a data server between power-device drivers and clients.
- upsmon is a shutdown controller with built-in event handling and timing controls.
- It supports structured status symbols such as OL, OB, LB, FSD.

2. NUT supports multi-host coordinated shutdown semantics.
- Primary/secondary role model is designed for shared UPS scenarios.
- FSD (forced shutdown) signaling and attachment counting are part of protocol behavior.
- This maps well to “shut all downstream nodes cleanly before final power actions”.

3. NUT protocol has formal command/response behavior and a known port.
- TCP 3493 is registered for NUT.
- Commands include status reads (GET/LIST), control actions (FSD, INSTCMD, SET), and capability discovery.

4. Security model exists but requires intentional configuration.
- Authentication is command-level (USERNAME/PASSWORD).
- TLS can be enabled via STARTTLS in modern NUT versions.
- Docs explicitly recommend firewall restrictions and limiting daemon exposure.

5. NUT is mature and broadly deployed in Linux/Unix ecosystems.
- Long operational history and broad device support in project documentation.

## What SSH Provides

Sources consulted:
- OpenSSH manual documentation
- SSH command usage references

Key findings:

1. SSH is universal for remote command execution.
- Works for virtually any Linux host in a homelab.
- Simple command execution model: run remote command and collect exit status.

2. SSH is excellent for custom action workflows.
- Can call systemctl, shutdown, custom scripts, metrics probes, and service health checks.
- Does not require UPS-specific software on each target.

3. SSH has strong transport security and mature hardening controls.
- Host key verification and known_hosts protections.
- Key-based auth and non-interactive batch operation.
- Mature controls around auth methods and connection policy.

4. SSH is not UPS-domain aware by default.
- No native model for power statuses like OB/LB/FSD.
- Coordination logic must be built in your app.
- Event semantics and timing policy are your responsibility.

## Detailed Comparison

## Topology Implications for Protocol Choice

1. Linux-first fleet means SSH is a strong default transport.
- Raspberry Pi and mini PC nodes are naturally compatible with key-based SSH orchestration.

2. Out-of-band server protocols are lower priority right now.
- Because traditional server hardware is not expected, protocols tied to enterprise BMC ecosystems are less central in the near term.

3. Network device handling is a separate concern from host shutdown.
- Managed switch and gateway router may require vendor-specific management paths and should be modeled as distinct device classes.

4. Mixed endpoint classes still justify provider abstraction.
- Keeping transport pluggable (NUT, SSH, and future network-device adapters) prevents lock-in as the lab evolves.

## Functional Fit for This Project

| Area | NUT | SSH |
|------|-----|-----|
| UPS/power-event semantics | Strong (native) | Weak (custom only) |
| Mixed host compatibility | Medium | Strong |
| Per-host custom logic | Medium | Strong |
| Built-in coordinated shutdown patterns | Strong | Medium (must implement) |
| Ease of adding random Linux node | Medium | Strong |
| Hardware power telemetry alignment | Strong | Weak/Indirect |

## Operational Characteristics

| Area | NUT | SSH |
|------|-----|-----|
| Setup complexity | Medium-High (daemon/config model) | Medium (keys + host config) |
| Runtime observability | Strong for power state | Strong for command status |
| Failure modes | Daemon/service/config coupling | Network/auth/host-key issues |
| Blast radius if misconfigured | Potentially high (power actions) | Potentially high (remote shell actions) |
| Homelab maintainability | Good once stable | Very good, especially for mixed nodes |

## Security Considerations in Homelab Context

NUT:
- If exposed beyond localhost/LAN without strict controls, risk is significant because commands can trigger shutdown behavior.
- Recommended controls: strict host allow-listing, firewall rules, credential hygiene, TLS where cross-host traffic exists.

SSH:
- Strong baseline security if key auth and host key verification are enforced.
- Recommended controls: dedicated unprivileged service account, forced commands or restricted sudo, key rotation, strict known_hosts policy.

Shared principle:
- Both are powerful control planes. Treat both as critical-path infrastructure even in homelab.

## Failure and Reliability Considerations

NUT advantages:
- Purpose-built for power-state polling and event transitions.
- Better semantic clarity for power workflows.

NUT risks:
- More moving parts (driver/daemon/client configuration).
- Debugging may involve multiple layers.

SSH advantages:
- Straight path to action execution and return codes.
- Easy retries/backoff and host-specific fallbacks.

SSH risks:
- You must design your own coordination policy for ordered shutdown.
- Risk of script drift across heterogeneous hosts.

## Architecture Fit for PicoPowerManagement Software

Recommended backend abstraction:

- DownstreamActionProvider interface
  - GetStatusAsync(node)
  - ShutdownAsync(node, mode)
  - TestConnectivityAsync(node)

- NUT provider implementation
  - Reads status through upsc or direct NUT protocol client
  - Issues control actions via NUT-compatible command path

- SSH provider implementation
  - Executes constrained remote commands over key-based SSH
  - Captures exit code, stderr/stdout, and execution latency

- Node policy
  - Each node is assigned provider type: NUT or SSH
  - Optional fallback chain: NUT then SSH

This keeps UI and business logic independent of transport choice.

## Decision Guidance

Choose NUT first for a node when:
1. You need UPS-native statuses and event semantics from that node context.
2. Coordinated power behavior is tied directly to UPS state.
3. The node already has NUT integration or can easily support it.

Choose SSH first for a node when:
1. You need broad compatibility quickly.
2. The action is host-oriented (service stop, clean shutdown, script execution).
3. You want minimal dependency on NUT deployment per target.

Choose hybrid overall when:
1. Your environment is mixed (likely in homelab).
2. You want UPS-aware behavior where available and universal reach everywhere else.

## Recommended Plan for This Repository

1. Implement provider abstraction in software backend first.
2. Implement SSH provider first for rapid baseline coverage.
3. Implement NUT provider next for UPS-aware workflows and richer status semantics.
4. Add per-node provider selection in settings UI.
5. Add integration tests for:
- command success/failure
- timeout/retry paths
- ordered shutdown of multi-node groups

## Suggested Baseline Hardening

SSH baseline:
- Key-only authentication for automation account.
- Disable interactive prompts in automation path.
- Strict host key verification with managed known_hosts.
- Restrict account privileges to required shutdown commands.

NUT baseline:
- Limit listening interfaces where possible.
- Restrict client IPs with firewall and daemon access controls.
- Use least-privileged users and limited allowed actions.
- Enable encrypted transport where traffic crosses hosts.

## Open Questions

1. Should downstream shutdown be strict-order or parallel with quorum rules?
2. Should failed shutdown attempts trigger retries automatically or require confirmation?
3. Do you want a “simulation mode” in UI to rehearse shutdown without execution?
4. For NUT usage, do you want direct protocol client in .NET or shelling out to NUT tools?

## Final Recommendation

Adopt a hybrid architecture with provider abstraction, and default to:

1. SSH for immediate universal host control in the homelab.
2. NUT for UPS-aware nodes and power-semantics workflows.
3. A unified orchestration layer in the .NET backend so the UI remains transport-agnostic.

This gives you fastest implementation velocity now and avoids locking into a single protocol too early.

Given the current node profile, prioritize implementation in this order:

1. SSH provider for Raspberry Pi and Linux mini PC nodes.
2. NUT integration for UPS-aware shutdown semantics and power-state coordination.
3. Separate adapters for managed network devices (switch/router), treated as infrastructure controls rather than generic host shutdown targets.

## References

- NUT home: https://networkupstools.org/
- NUT documentation index: https://networkupstools.org/documentation.html
- NUT upsd man page: https://networkupstools.org/docs/man/upsd.html
- NUT upsmon man page: https://networkupstools.org/docs/man/upsmon.html
- NUT upsc man page: https://networkupstools.org/docs/man/upsc.html
- RFC 9271 (UPS management protocol): https://www.rfc-editor.org/rfc/rfc9271
- OpenSSH ssh client manual: https://man.openbsd.org/ssh.1
