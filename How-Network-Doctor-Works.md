# How Network Doctor Works

The design has one governing idea: **an unrelated failure must never hide a
working path.** Almost everything else follows from it.

A naive troubleshooter is a checklist run top to bottom, stopping at the first
error. That produces the classic useless answer, "DNS failed", when DNS is
broken *and* your Wi-Fi is fine *and* the target is perfectly reachable by IP.
You learn one fact and lose three.

Network Doctor instead runs a **dependency graph with independent branches**.
Only a genuine prerequisite blocks a probe. Everything else runs anyway.

## The probe graph

- **Interface first.** The TCP egress, QUIC, proxy, encrypted DNS, public DNS
  (when enabled), and Wi-Fi checks do not wait for the system DNS result. A
  failing DNS row does not stop those branches; some may still perform their
  own lookups.
- **Target next.** A hostname needs an address before Network Doctor can try
  the target TCP connection. An IP address skips the name lookup. A successful
  TCP connection can lead to Path MTU, TLS, or a protocol banner, depending on
  the target.
- **HTTP uses the path being checked.** HTTPS follows TLS. An HTTP target
  follows its TCP check. The separate plain HTTP port-80 check for an HTTPS
  target follows address lookup so a failure on the HTTPS port does not stop it.

Which rows actually appear depends on the target. With no target you get the
generic branches only. With a target, the protocol rows are chosen by the port
and scheme: `443`/`8443` gets TLS + HTTPS + a plain HTTP row, `80` gets HTTP,
`22` gets an SSH banner, `25`/`587` gets an SMTP banner.

The exhaustive probe table, with what each row passes on and its caveats, is in the
README's [How it diagnoses](https://github.com/heymaikol/network-doctor/blob/main/README.md#how-it-diagnoses)
section, which is kept beside the code.

## Why each branch is separate

Each of these splits exists because two things that look alike are actually
different faults with different fixes.

**Direct egress vs. proxy egress.** The native probes deliberately bypass any
configured proxy. So a corporate network where nothing works except through
`HTTPS_PROXY` reports *"online via proxy"* rather than *"offline"*: direct
egress fails, the proxy row passes, and the summary says so.

**System DNS vs. public DNS.** The public DNS row asks a second resolver
directly. To compare both answers, use an explicit final dot, as in
`example.com.` A disagreement is a **Warn**, not proof that either answer
is wrong. Work networks and VPNs can intentionally return different answers;
filtering can also explain the difference. Without a usable public answer,
the row can show N/A rather than failing the run.

**Plaintext DNS vs. encrypted DNS.** These are separate checks. Ordinary DNS
can work even if the encrypted DNS check cannot complete. That result does not
tell you whether the network blocked the request. The encrypted check never
tries plaintext DNS as a fallback; that would test something else.

**TCP vs. QUIC.** TCP/443 and QUIC over UDP/443 are separate tests. The QUIC
check requires a certificate-validated QUIC handshake that negotiates HTTP/3
with its reference endpoint, not just a successful local send. If TCP works but this handshake does not, apps that fall back to
TCP may still work. The check does not identify what stopped the handshake.

**Path MTU hangs off the TCP connect, not off any protocol row.** An MTU black
hole breaks SSH and SMTP exactly as thoroughly as it breaks TLS, so attaching it
to TLS would have made it invisible on the other three-quarters of targets.

## Five states, and why Warn is not a failure

| State | Meaning | Counts as failure? |
|---|---|---|
| **PASS** | Worked. | No |
| **WARN** | Worked, but impaired. | **No** |
| **FAIL** | Did not work. | Yes |
| **SKIP** | A prerequisite failed, so it was never attempted. | No |
| **N/A** | Does not apply to this target. | No |

`WARN` earns its own state because "high latency", "IPv6 is down but IPv4 works",
and "your resolvers disagree" are all real findings that should not turn a green
run red. A monitoring script that treats every non-PASS as an outage would page
someone at 3am because a public resolver was slow.

`SKIP` and `N/A` are also deliberately distinct. `SKIP` means *we could not ask*:
DNS failed, so there was no address to connect to. `N/A` means *the question does
not apply*: you gave it an IP literal, so there is no name to resolve. Collapsing
them would lose the difference between a blocked path and an irrelevant one.

## Two ideas that make the diagnosis trustworthy

### No verdict depends on ICMP

Plenty of healthy hosts drop `ping`. A failed ping proves nothing, and a
successful one proves less than a TCP connect. So round-trip time is measured
from the **TCP connect handshake** instead, with no ICMP, no raw sockets, no root.

`ping` is still available as a drill-down tool, where it is evidence for a human
to interpret rather than an input to the verdict.

### `network` vs. `service` is decided by evidence

The most valuable thing the tool tells you is whose problem it is, and it refuses
to guess. An unreachable target is blamed on the **service** only when direct
egress *independently succeeded*, that is, only when there is proof the network
works. With no working egress to compare against, the verdict is `network`,
because accusing a host you never reached would be a guess.

See [Understanding Your Diagnosis](Understanding-Your-Diagnosis) for what each
verdict means in practice.

## Path MTU without root

This is the probe most worth understanding, because it finds a fault the usual
tools cannot see at all.

**The symptom.** TCP connects fine, then the connection dies the moment either
side sends a real packet. This is the classic tunnel / VPN / PPPoE mystery: a path
MTU smaller than your interface's, on a path that also filters the ICMP that
would have told you so. `ping` and `curl` cannot distinguish it from a hung
server, and confirming it normally means raw sockets and the DF flag.

**The trick.** The TCP handshake is the control. SYN and SYN-ACK are small enough
to cross a narrowed link, so a completed connect already proves small packets get
through. The probe then writes 24 KiB and asks the kernel **how much of it the
peer has acknowledged.**

Acknowledgement is the only proof of forward progress an ordinary socket can
offer, and it is a strict one: TCP fills segments from the front of the payload,
so nothing can be acknowledged unless a full-size packet crossed.

| Observation | Result |
|---|---|
| Some of the payload acknowledged | **Pass**: full-size packets cross |
| Whole payload written, none acknowledged before the deadline | **Warn**: names the evidence and an MSS/MTU experiment |
| Peer hangs up first | **N/A**: inconclusive, and it will not guess |

**Why a completed write is deliberately not the test.** Linux treats the send
buffer size as an accounting hint rather than a ceiling, so a socket reporting an
8 KiB buffer will still swallow a 24 KiB write whole without a byte reaching the
wire, which is precisely what a black hole looks like from userspace. Linux and
macOS therefore read the socket's outstanding send queue directly. Windows exposes
no equivalent query and falls back to inferring delivery from the send buffer,
and the row says so: on Windows this probe can miss a black hole, though the
TLS/HTTP timeouts beside it still show up.

**It never Fails, on purpose.** A peer that accepts a connection and then stops
reading stalls the write the same way, and a normal socket cannot discover the
exact path MTU when ICMP is filtered. So the row reports what it saw: bytes
written, bytes acknowledged, the TCP MSS when the OS exposes it, and the local
interface MTU *as context, never as a measured path MTU*. Only when this write
**and** a protocol exchange both time out does the overall verdict call it a
probable network-path problem.

This is the only probe that sends bulk data: 24 KiB per pass, of inert
self-labelling filler. Under `--watch` that is 24 KiB every five seconds.

## What it contacts, and what it does not

A normal run can contact external services, even without a target. The
[Reference lists the destinations and what each check sends](https://networkdoctor.dev/docs/reference/#how-it-diagnoses).

- **Turn off the public DNS second opinion:** use `--public-dns=`
  to skip that query. Your system resolver and other checks stay enabled.
- **Skip the built-in external checks as well:** use both `--no-reference-egress`
  and `--public-dns=`. If you give Network Doctor a target, it can still
  use the system's name lookup and contact that target.

These flags change **diagnostic traffic**. Saving a support report changes
what gets written to the file, not what the diagnosis already sent.

Every probe has a time limit. To change it, see `--timeout` in `netdoc --help`.

## Where next

- [Understanding Your Diagnosis](Understanding-Your-Diagnosis): turning a verdict
  into an action.
- [Architecture](Architecture): how this is organised in code.
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ): rows that surprise people.
