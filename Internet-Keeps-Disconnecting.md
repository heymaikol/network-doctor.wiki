# Internet Keeps Disconnecting? Diagnose Intermittent Network Problems

Your internet works for a while, then websites stop loading, a video call
freezes, or a game disconnects. Minutes later everything seems normal again.

[Check what disconnects](#1-work-out-what-actually-disconnects) or, if you know the pattern, [pick a safe next step](#5-pick-a-safe-next-step-for-the-pattern-you-observed).

## 1. Work out what actually disconnects

During the next interruption, note these four things if you can:

1. **Wi-Fi or Ethernet link:** Did your device report that it disconnected from
   the local network, or did it stay connected while internet access stopped?
2. **One app or several:** Did only the game, call, or website fail? Try a
   second destination. An application timeout does not establish an internet
   outage.
3. **One device or several:** Did a phone or another computer on the same
   network fail at the same time? Shared failures suggest looking at the
   router, upstream connection, or shared resolver first.
   A phone can switch to mobile data and hide a Wi-Fi outage. Use this
   [same-Wi-Fi comparison](https://github.com/heymaikol/network-doctor/wiki/WiFi-Connected-but-No-Internet#1-check-whether-the-problem-is-one-device-or-the-whole-network) if you have another device.
4. **VPN or location:** Does it happen only on a VPN, on one Wi-Fi network, or
   after moving between access points? Those patterns narrow the investigation.

Record the approximate time, duration, and affected destination. Repeated
interruptions at similar times may be useful evidence, but timing alone does
not tell you which device is responsible.

If the computer stays on Wi-Fi but never gets usable internet access, begin
with [Wi-Fi Connected but No Internet?](WiFi-Connected-but-No-Internet).

The next speed test might pass, which makes the problem hard to explain.

**An intermittent disconnect is a symptom, not a diagnosis.** Wi-Fi can remain
connected while the internet route fails. DNS can stop answering while an
existing connection continues to work. One service can fail while other sites
remain reachable. The goal is to find **which layer failed at the same time**
as the interruption.

This guide covers Windows, macOS, and Linux. Start with observations, not
router resets or changes to DNS and firewall settings.

## 2. Check the affected destination, not only a working site

When the problem happens, compare the service that failed with another site.
For example, a browser loading a search engine does not prove a work VPN,
game server, or meeting service is reachable.

**On a work, school, or other managed network?** Review
[what Network Doctor contacts](How-Network-Doctor-Works)
before running a diagnosis. A one-time run or repeated checks generate traffic
and can contact external reference endpoints. Follow your network's
acceptable-use policy and stop repeated checks when you have enough evidence.

If you have installed [Network Doctor](https://networkdoctor.dev/docs/installation/),
run a diagnosis of the hostname that actually fails:

```sh
netdoc example.com
```

Replace `example.com` with the affected hostname. Network Doctor is a free,
open-source terminal troubleshooting tool for Linux, macOS, and Windows. Its
ordinary checks require no root or administrator privileges. It examines
local interface and connectivity evidence, DNS, TCP, TLS, HTTP, proxy, and
other applicable checks, then explains what passed and what failed.

A one-time run can miss a brief interruption. A passing result says only that
the sampled checks worked when they ran; it does not prove the connection
worked earlier or will keep working.

## 3. Use Watch Mode to record failures and recoveries

[Watch the Watch Mode demonstration (37 seconds)](https://youtu.be/t8G7p20Nuxc)

See how Network Doctor detects a simulated local device losing connectivity, records the incident, and observes recovery while general internet access remains healthy.

Watch Mode repeats the diagnosis and tracks changing outcomes:

```sh
netdoc --watch example.com
```

To stop Watch Mode, press `q` on the interactive results screen.

Leave it running for a bounded period while you use the affected app or site.
Note when the symptom occurs and compare it with Watch Mode's failures,
recoveries, and individual check results. The default pause between completed
passes is five seconds. A pass itself takes time, so this is **not** a
continuous, millisecond-by-millisecond monitor.

For a less frequent check, choose a longer interval:

```sh
netdoc --watch --watch-interval 30s example.com
```

The interval is measured **after** one pass completes. In ordinary TUI Watch
Mode, some successful measurements may be reused for up to one minute, with
their original measurement time shown; a full measurement is taken at least
once a minute and after certain changes. Short failures between observations
can be missed. Do not interpret an unobserved period as proven uptime.

In the TUI:

- Inspect the check that changed to see its recorded evidence and suggestions.
- Press `i` to inspect retained incidents. Use left/right to select one and
  `w` there to save that incident locally as an `.ndoc` snapshot.
- Press `p` to pause or resume after a check has started. Paused time is not
  observed, and resuming starts a fresh measurement.

The incident timeline is bounded, so save useful evidence while it is still
available. A recovery is recorded only when a later pass actually supports it;
Network Doctor does not assume a problem resolved just because you stopped
watching. See the [Watch Mode reference](https://networkdoctor.dev/docs/reference/)
for detailed behavior and exact flags.

## 4. Interpret the first change, not just the final verdict

| Observation during the interruption | What it suggests | What to investigate next |
| --- | --- | --- |
| Local interface becomes unavailable | The device lost a usable network link | Wi-Fi association, adapter state, roaming, cable or port |
| Interface stays up, general internet egress fails | The local link exists, but sampled external connectivity failed | Default route, gateway, upstream link, firewall or network policy |
| Egress works, system DNS starts failing | Some connectivity still works, but name resolution is impaired | Configured resolver, VPN DNS, local filtering or timeout |
| DNS succeeds, target TCP fails | The name resolves, but the sampled service connection fails | Target port, route to that destination, remote service or filtering |
| TCP succeeds, TLS or HTTPS fails | A later protocol step did not complete | Certificate, TLS handshake, proxy, HTTP service, or application behavior |
| Direct traffic fails, approved proxy path works | The environment may require that proxy | Application proxy configuration and network policy |
| Only one address family fails | IPv4 and IPv6 may have different paths | Which address family the affected app is using |

These results are evidence, not proof of a particular faulty router, ISP, or
firewall. For example, DNS timeouts can be a *consequence* of lost egress, and
one failed TCP connection does not establish why that service was unreachable.
`WARN` is not a failure, and `SKIP` means a prerequisite prevented the check.

**Example:** In Network Doctor’s DNS lab, the system DNS check failed while the independent internet TCP check passed. The target TCP check was skipped because the name did not resolve. Start with the configured resolver. This result does not identify who caused the failure.

If an error specifically says the DNS server is not responding, follow the
[DNS Server Not Responding?](DNS-Server-Not-Responding) guide. If a VPN is
involved, see [VPN Connected but Websites Won't Load?](VPN-Connected-but-Websites-Wont-Load).
If `ping` replies but the website does not, see
[Ping Works but Websites Won't Load?](Ping-Works-but-Websites-Wont-Load).

## 5. Pick a safe next step for the pattern you observed

### Only one device drops

Compare its Wi-Fi or Ethernet link and assigned network settings with another
device on the same network. If failures follow roaming between access points,
check signal and roaming behavior. A device power-saving setting or driver
could be involved, but avoid changing several options before establishing
which layer actually drops.

### Several devices drop together

Check the router's connection status and your provider's incident information,
using a separate connection if necessary. A shared failure may involve the
router, modem, DNS service, or upstream connection; it is not automatically
an ISP outage. Rebooting shared equipment disconnects everybody and can erase
useful evidence. On a managed network, contact its administrator first.

### Only one service or website drops

Run Watch Mode against that service, not just a reliable public endpoint.
Compare whether general egress stays healthy while the target's DNS, TCP,
TLS, or HTTP step fails. The service may be unavailable or a path to it may
be intermittent even while the rest of the internet works.

### The problem appears only with a VPN

Compare the same destination with and without the VPN only if your security
policy permits it. A VPN may change routing, DNS, proxy use, and path MTU.
Do not replace private resolver settings with public DNS or disable required
security controls just to make a test pass.

## 6. Keep evidence that another person can review

Write down the timestamp, destination, error message, and which Watch Mode
checks changed. If you caught an incident, you can save it locally from the TUI.
In the incident view, `w` saves an unredacted incident snapshot. Keep that
file local: it is not the partially redacted support report.

If you need a support report to share, stop Watch Mode and run a separate
one-time diagnosis:

```sh
netdoc --support support.ndoc example.com
```

The support command cannot be combined with `--watch`, and a later one-time
report does not recreate a missed interruption. Network Doctor stores the
report locally rather than uploading it. Review the file before sharing:
hostnames, addresses, and configuration can reveal private network details.

## Bottom line

**Internet keeps disconnecting** can describe several different failures.
Find out whether the local link, general internet access, DNS, or one
destination's connection changes first. Use a bounded Watch Mode session to
capture evidence instead of guessing from a passing speed test or resetting
every device at once.

For installation and your first diagnosis, start with
[Getting Started](Getting-Started). For each verdict's meaning, use
[Understanding Your Diagnosis](Understanding-Your-Diagnosis).

Still dealing with drops on your own home network? Requests for a [paid written diagnosis](https://networkdoctor.dev/personal-network-diagnosis/) are paused.
