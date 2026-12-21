# Understanding Your Diagnosis

**Read the run summary.** Then [find your verdict](#the-six-verdicts) for the next step.

<nav class="reference-tasks" aria-label="Diagnosis reading tasks">
  <ul>
    <li><a href="#worked-example-telling-the-two-important-cases-apart">Worked example</a></li>
    <li><a href="#where-next">More help</a></li>
  </ul>
</nav>

## The six verdicts

The **verdict** is a one-word result category. It tells you what to check next, not who is at fault.

<nav class="reference-tasks" aria-label="Jump to a verdict">
  <ul>
    <li><a href="#ok-the-checks-that-ran-found-no-problem"><code>ok</code></a></li>
    <li><a href="#degraded-it-works-but-something-is-impaired"><code>degraded</code></a></li>
    <li><a href="#dns-the-name-did-not-resolve"><code>dns</code></a></li>
    <li><a href="#network-the-run-could-not-establish-a-usable-path"><code>network</code></a></li>
    <li><a href="#service-a-target-or-protocol-failed"><code>service</code></a></li>
    <li><a href="#incomplete-the-chain-did-not-finish"><code>incomplete</code></a></li>
  </ul>
</nav>

<table class="verdict-matrix" role="table" aria-label="The six verdicts">
  <thead role="rowgroup">
    <tr role="row">
      <th scope="col" role="columnheader">Verdict</th>
      <th scope="col" role="columnheader">Meaning</th>
      <th scope="col" role="columnheader">What to check next</th>
    </tr>
  </thead>
  <tbody role="rowgroup">
    <tr role="row">
      <th scope="row" role="rowheader"><a href="#ok-the-checks-that-ran-found-no-problem"><code>ok</code></a></th>
      <td role="cell">The checks that ran found no problem.</td>
      <td role="cell"><span class="verdict-next-label" aria-hidden="true">Next: </span>If symptoms continue, confirm you tested the right target and port.</td>
    </tr>
    <tr role="row">
      <th scope="row" role="rowheader"><a href="#degraded-it-works-but-something-is-impaired"><code>degraded</code></a></th>
      <td role="cell">Some checks worked, but the run found an impairment or a less direct path.</td>
      <td role="cell"><span class="verdict-next-label" aria-hidden="true">Next: </span>Read the summary and the rows it points to.</td>
    </tr>
    <tr role="row">
      <th scope="row" role="rowheader"><a href="#dns-the-name-did-not-resolve"><code>dns</code></a></th>
      <td role="cell">The name did not resolve.</td>
      <td role="cell"><span class="verdict-next-label" aria-hidden="true">Next: </span>Check the hostname and the resolver results.</td>
    </tr>
    <tr role="row">
      <th scope="row" role="rowheader"><a href="#network-the-run-could-not-establish-a-usable-path"><code>network</code></a></th>
      <td role="cell">The path is unavailable, or the target did not answer and the evidence cannot narrow down why.</td>
      <td role="cell"><span class="verdict-next-label" aria-hidden="true">Next: </span>Start with the interface, gateway, and egress rows.</td>
    </tr>
    <tr role="row">
      <th scope="row" role="rowheader"><a href="#service-a-target-or-protocol-failed"><code>service</code></a></th>
      <td role="cell">One target or protocol failed.</td>
      <td role="cell"><span class="verdict-next-label" aria-hidden="true">Next: </span>Read the failed row and check the route to that destination.</td>
    </tr>
    <tr role="row">
      <th scope="row" role="rowheader"><a href="#incomplete-the-chain-did-not-finish"><code>incomplete</code></a></th>
      <td role="cell">At least one check has no result yet.</td>
      <td role="cell"><span class="verdict-next-label" aria-hidden="true">Next: </span>Let the run finish, or retry if it was interrupted.</td>
    </tr>
  </tbody>
</table>

In `--json`, the `verdict` field is separate from the human-readable `summary`.
The TUI shows the summary below the checks.

> A successful direct-egress check shows that the sampled reference endpoint
> was reachable. It does not establish reachability to your target. If the
> target does not answer, compare the relevant address family and the other rows
> before drawing a conclusion.

---

<a id="ok--everything-passed" name="ok--everything-passed"></a>
<a id="ok-everything-passed" name="ok-everything-passed"></a>

## `ok`: the checks that ran found no problem

A clean result applies only to the checks this run performed, at the time it
ran. It does not rule out intermittent problems or trouble on untested paths.
If the app still fails:

- Check its actual target and port. If it uses `example.com:8443`, testing
  `example.com` on port 443 is not enough.
- Try Watch Mode if the problem comes and goes. It can collect more observations,
  but a short interruption can still fall between checks.
- If the relevant checks pass while the app is failing, check its exact URL,
  authentication and settings. Network Doctor does not sign in for you.

---

<a name="degraded--it-works-but-something-is-impaired"></a>

## `degraded`: it works, but something is impaired

Read the summary and the rows it names. One path or probe may have worked while
another was impaired. Don’t assume only Warn rows matter.

Common shapes, and what each actually means:

<!-- netdoc-output -->
**"Online via the environment proxy: direct egress is blocked (proxy-only
network)."**
The proxy reference check worked where the direct reference check did not.
Check whether the affected app uses the required proxy. This does not show
that the proxy can reach that app’s destination.

<!-- netdoc-output -->
**"…the configured environment proxy check failed, so apps that use the proxy
will fail…"**
The direct reference check worked, but the configured proxy check did not.
Check the affected app’s proxy settings, the proxy address and any bypass
rules. This could be a temporary or destination-specific problem. Keep proxy
settings required by your network.

<!-- netdoc-output -->
**"…the QUIC handshake over UDP/443 failed. Applications can fall back to TCP,
which may feel slower."**
The sampled TCP/443 check worked and the UDP/443 handshake did not. Filtering,
routing or the endpoint’s behavior are all possible. Apps that support a TCP
fallback may still work.

**Encrypted DNS unavailable while plaintext DNS works.**
The sampled plaintext lookup worked but the encrypted checks did not complete
a verified exchange. If the symptom differs by app, check whether the affected
app uses its own encrypted resolver.

<!-- netdoc-output -->
*"The resolver may be unavailable, or the network may be blocking or interfering
with DoH/DoT."*

<!-- netdoc-output -->
**"…system DNS and public DNS disagree; split DNS or filtering may be
intentional…"**
The sampled resolvers returned different addresses. On a VPN or a work
network this can be intentional split DNS. Check which answer the app needs.

**High latency, or one address family down.**
`internet_tcp` reports IPv4 and IPv6 separately. Success on IPv4 does not
establish that IPv6 works. Compare with the address family your app needs.

---

<a name="dns--the-name-did-not-resolve"></a>

## `dns`: the name did not resolve

Look at which DNS rows failed, because they point at different fixes.

| What you see | What it means | What to do |
|---|---|---|
| System lookup fails, sampled public DNS resolves | The two lookups had different results. | Check the system resolver, VPN and intended split DNS or filtering. |
| Both sampled resolvers report no A/AAAA records | Neither returned an address record for the tested name. | Verify spelling, the intended DNS zone and where the record should be visible. |
| System lookup fails, public DNS is also unreachable | This run does not separate a resolver problem from a reachability problem. | Check egress before changing DNS. |

Drill down with `d` (`dig` on Linux/macOS, `nslookup` on Windows) to see what the
resolver actually said.

---

<a id="network--the-path-is-unavailable" name="network--the-path-is-unavailable"></a>
<a id="network-the-path-is-unavailable" name="network-the-path-is-unavailable"></a>

## `network`: the run could not establish a usable path

The checks found a path problem or could not establish that the tested path
works. Start with the row that gives you the clearest evidence.

**What does Interface say?** A failure can mean the link is down or that the
tool could not read its state. Check the row before treating it as link loss.

**Did the run detect a captive portal?** A response from the portal is not
evidence that the intended target answered. The summary may say:

<!-- netdoc-output -->
*"Behind a captive portal: traffic is intercepted until you sign in to the
network."*

If this is a network you trust, use its known sign-in flow and rerun. The tool
may display a sign-in URL from the response; it never opens it automatically.

**Did only the proxy reference check work?** Compare the failed direct and
working proxy paths. That does not establish whether the proxy reaches your app.

**Do the rows identify a local path problem?** When the check has local evidence,
the summary may say:

<!-- netdoc-output -->
*"…neither it nor the general internet is reachable: local egress problem."*

Check the default route (`i` in the toolbox), gateway and Wi-Fi association.
If no local cause is recorded, the failed rows alone do not locate the break.

**Did TCP connect but a protocol check stall?** A large unacknowledged write
plus a stalled protocol suggests, but does not prove, a path MTU problem. Check
[the Path MTU guidance](How-Network-Doctor-Works#path-mtu-without-root) and
review the tunnel or VPN with whoever manages the network before changing
settings.

On Linux, a failed direct-egress row may carry a structured cause that names the
kernel-level reason: `no_default_route`, `gateway_unreachable`,
`selected_path_failed`, or `preferred_route_failed`. Those are visible in `--json`
under `cause`.

---

<a id="service--the-path-works-the-far-end-does-not" name="service--the-path-works-the-far-end-does-not"></a>
<a id="service-the-path-works-the-far-end-does-not" name="service-the-path-works-the-far-end-does-not"></a>

## `service`: a target or protocol failed

Use the failed row to distinguish a reachability problem from a TLS, HTTP or
other protocol problem. Check the target and the route to it, including any
VPN. The verdict does not show who owns the fault.

| Row that failed | What was observed | Possible causes |
|---|---|---|
| **TCP** | No TCP connection was established to the tested address and port. | Remote port closed, firewall, or VPN routing that does not cover this destination. |
| **TLS** | TCP connected, but the TLS handshake did not succeed. | Certificate issue, hostname mismatch, untrusted issuer, clock skew, or a proxy interfering with TLS. |
| **HTTPS** | The TLS phase completed, but no usable HTTP response was obtained. | Application-layer failure, connection reset, or an intermediary. |
| **HTTP** (on a TLS target) | The plain HTTP check did not get a usable result. | If HTTPS passed, the plain HTTP endpoint may be unavailable independently. |
| **SSH / SMTP banner** | TCP is accepted, the banner check failed. | Service not actually running on that port, or refusing before it speaks. |

A **Warn** on a banner row is not a failure:

<!-- netdoc-output -->
*"…accepts TCP but sent no service banner."*

Some services legitimately wait for the client to speak first.

For TLS specifically, `--json` gives you a stable `cause` so you do not have to
parse prose: `certificate_expired`, `certificate_not_yet_valid`,
`hostname_mismatch`, `untrusted_issuer`, `tls_handshake_failure`,
`tcp_unreachable`, `timeout`, `connection_closed`. The full list of causes across
every probe is in the README's
[JSON output](https://github.com/heymaikol/network-doctor/blob/main/README.md#json-output)
section.

---

<a name="incomplete--the-chain-did-not-finish"></a>

## `incomplete`: the chain did not finish

At least one check has no result. Let a running check finish; if the run was
interrupted, retry it. If the issue persists, report your Network Doctor version,
operating system and reproduction steps. Share only the smallest reviewed
excerpt you are allowed to disclose, not raw JSON or a full report.

---

## Worked example: telling the two important cases apart

Both people report the same symptom. The rows support different next checks.

**Case A**

```
✓ Interface            using wlan0 …
✓ Internet (TCP egress)
✓ DNS api.example.com  → 203.0.113.10
✗ TCP api.example.com:443
```

The reference check passed, but the target TCP check did not. With enough
evidence for the relevant address family, this can yield `service`. You may
see a summary like:

<!-- netdoc-output -->
*"…is unreachable though DNS and the general internet work: remote port closed,
firewall, or VPN routing."*

Check that the address and port are correct and that your VPN covers the
destination. If the problem persists, share the failed TCP row with the service
operator after reviewing it for sensitive details.

**Case B**

```
✓ Interface            using wlan0 …
✗ Internet (TCP egress)
✓ DNS api.example.com  → 203.0.113.10
✗ TCP api.example.com:443
```

The name resolved, but neither the target nor the sampled reference endpoints
answered. A `network` verdict in this pattern does not locate the break. If
the egress row also identifies a local route or gateway problem, a more
specific summary may read:

<!-- netdoc-output -->
*"…resolves but neither it nor the general internet is reachable: local egress
problem."*

Start with interface, route and gateway evidence. These rows do not establish
that the target service, the local network or the provider caused the failure.
The reference check is independent of the target DNS lookup.

---

<a id="getting-proof" name="getting-proof"></a>

## Inspect the evidence

Drill-down tools make separate observations that can help narrow a problem;
their output is not proof of the cause. Use the toolbox shortcuts: `t` for
traceroute, `c` for `curl` (or a protocol-appropriate handshake probe on SSH/SMTP targets), `m`
for `mtr`/`pathping`, `i` for the route table, `s` for sockets. Jobs stream, run
concurrently, and `tab` switches between them.

`y` / `w` copy or save the report and tool job outputs. They may contain
internal names, addresses or usernames. A `--support` file is partially
redacted, not anonymous. Before posting anything publicly, review it and
share only the smallest excerpt you are authorized to disclose.

## Where next

- [How Network Doctor Works](How-Network-Doctor-Works): why the rows are
  arranged this way.
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ): rows that behave in
  surprising ways.
- [Challenge Mode](Challenge-Mode): practise this on faults with known answers.
