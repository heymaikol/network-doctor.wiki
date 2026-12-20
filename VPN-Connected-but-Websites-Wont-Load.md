# VPN Connected but Websites Won't Load? Here's How to Find the Cause

Your VPN says **Connected**, but a website times out, a work application refuses to open, or a server stops responding. That does not necessarily mean the VPN connection is broken.

**Asked to retry without the VPN?** If you need it for privacy or work, keep it connected. If you’re authorized to test the affected destination, start with the VPN still on.

A VPN can successfully establish its tunnel while DNS, routing, firewall policy, proxy settings, or the connection to a particular service still fails. The fastest way forward is to identify **which part of the connection works and where the evidence stops**.

These checks do not change your VPN settings, but they send network requests. On a managed network, follow your organization’s testing rules and use only a destination you’re authorized to test.

## 1. Test the exact destination that's failing

First, note a hostname that actually fails while the VPN is connected, such as `portal.example.com`. Do not substitute a public website if only an internal work service is affected.

If you have [Network Doctor](https://networkdoctor.dev/docs/installation/) installed and need to avoid its built-in reference services, run:

```sh
netdoc --no-reference-egress --public-dns= portal.example.com
```

Replace `portal.example.com` with the affected destination you’re allowed to test. The run can still use your system resolver and contact the destination. With the reference checks off, it has less evidence about general connectivity.

If your network allows the built-in reference checks, run:

```sh
netdoc portal.example.com
```

If permitted, you can compare with a general connectivity check:

```sh
netdoc
```

That checks your local networking and general internet access without selecting a specific destination. **Both runs matter:** a healthy general connection does not prove that your company's VPN-only service is reachable.

If you are troubleshooting a non-HTTPS service, use its actual port, for example:

```sh
netdoc --no-reference-egress --public-dns= server.example.com:22
```

The port changes which protocol checks apply. See [Getting Started](https://networkdoctor.dev/wiki/Getting-Started/) for how to read the results.

## 2. Interpret the failing layer

| What you observe | What it tells you | What to investigate next |
| --- | --- | --- |
| The hostname does not resolve | This DNS lookup did not produce a usable result | VPN-provided DNS, split DNS, hostname spelling, resolver policy |
| DNS resolves, but TCP cannot connect | Resolving a name did not establish service reachability | Routes, VPN split tunneling, firewall rules, target port, service availability |
| TCP connects, but TLS fails | The destination accepted a TCP connection, but the secure handshake did not complete | Certificate or hostname mismatch, TLS interception, server configuration, middleboxes |
| TLS works, but HTTP fails | Transport and TLS can work while the application returns an error | Authentication, URL, application behavior, HTTP status |
| Path MTU warns or larger transfers stall | Packet size may be part of the problem, but the cause is not proven | Tunnel MTU/MSS, path-MTU discovery, filtering of related ICMP feedback |
| All checks pass | No obvious failure was found in those tests at that time | Browser-specific DNS, application settings, short outages, target-specific behavior |

A failed check is **evidence**, not a verdict about who is responsible. For example, TCP timeouts can have several explanations. A successful `ping` does not rule out TCP, proxy, or HTTPS failures, and a failed `ping` does not automatically mean the destination is down.

Select a row in Network Doctor to inspect the evidence and suggested next step. Press `D` for additional details or `?` for keyboard shortcuts.

## 3. Check for three common VPN-specific patterns

### Pattern A: Internal names fail, but public websites work

Some organizations use *split DNS*: certain domains resolve through company DNS servers, while ordinary internet names use another resolver. If the internal name fails but a public site works, investigate the DNS servers and search domains configured by the VPN.

Do not assume that different answers from public and private DNS servers are incorrect. An internal hostname may deliberately be invisible to public DNS.

### Pattern B: The page opens partway, then stalls

VPN tunnels add encapsulation overhead. A path may carry small packets while larger exchanges stall if path-MTU discovery fails. This can look like a successful connection followed by a timeout during TLS or data transfer.

Check Network Doctor's path-MTU evidence alongside TCP, TLS, and HTTP results. A warning is not a definitive diagnosis, especially when a peer closes the connection or the platform cannot observe delivery directly. Avoid changing MTU values blindly on a managed work VPN; share the evidence with the administrator first.

### Pattern C: One device works and another fails

That difference can help narrow the fault. Both devices may be using different DNS settings, source interfaces, proxy policies, firewall rules, or routes.

If Network Doctor is installed on both machines and you are authorized to access the second one over SSH, it can also perform remote checks:

```sh
netdoc --no-reference-egress --public-dns= --via other-machine portal.example.com
```

Compare results for the same destination. A disagreement helps choose the next test, but it does not by itself prove which device or network is at fault.

## 4. Catch an intermittent failure

If the problem disappears whenever you try to diagnose it, use Watch Mode:

```sh
netdoc --no-reference-egress --public-dns= --watch portal.example.com
```

Keep the run bounded to a useful troubleshooting interval. Record when the application failed and compare that time with the checks. A passing run before or after the incident is not proof that the connection never failed.

## 5. Share evidence safely

If you need help from IT or the service operator, Network Doctor can produce a support report locally:

```sh
netdoc --no-reference-egress --public-dns= --support support.ndoc portal.example.com
```

The application does not upload this file. **Review it before sharing**, even though it is designed for privacy-conscious support use. Diagnostic evidence may still reveal internal hostnames, IP addresses, or network characteristics.

When describing the issue, include:

- The affected hostname or service and port
- Whether the problem occurs only with the VPN connected
- Whether a second device or network behaves differently
- The approximate time of the failure
- The specific failed checks and their evidence

## Bottom line

“VPN connected” establishes only that some part of the VPN setup succeeded. It does **not** establish that name resolution, routes, service ports, TLS, and applications are all healthy.

Start with the exact service that fails, test the layers independently, and follow the evidence. [Install Network Doctor](https://networkdoctor.dev/docs/installation/) if you want those checks in one terminal interface, with explanations and suggested next steps.

For details on how its diagnoses are constructed, see [How Network Doctor Works](https://networkdoctor.dev/wiki/How-Network-Doctor-Works/) and [Troubleshooting and FAQ](https://networkdoctor.dev/wiki/Troubleshooting-and-FAQ/).

For a VPN managed by work, school, or another organization, contact its IT team. Still stuck with a personal VPN on your own home network? [See what a written assessment covers](https://networkdoctor.dev/personal-network-diagnosis/). Eligibility requests are paused. When open, the eligibility check is free; the assessment is $25 USD once if you proceed (first five cases). No remote access. Don’t send reports, logs, screenshots, passwords, or identifying network details.
