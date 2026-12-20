# Ping Works but Websites Won't Load?

A server answers `ping`, but its website times out, refuses the connection, or never finishes loading. Is the browser broken?

Not necessarily. **A ping reply doesn’t tell you whether the website can load.**

## 1. Start with the exact failing website

If the affected site works again before you can test, [check what stops working during the next drop](https://github.com/heymaikol/network-doctor/wiki/Internet-Keeps-Disconnecting#1-work-out-what-actually-disconnects). A passing check after recovery does not explain the earlier failure.

Ping tests ICMP, while loading a website involves DNS, a connection to the service, TLS for HTTPS, and an HTTP exchange. These steps can behave differently. A successful ping does not prove any of those later steps work. A failed ping does not prove a website is unreachable, either. The useful question is not whether ping passes. It is **which part of the actual website connection fails**.

Before changing DNS servers, turning off a firewall, or resetting your browser, write down:

- The exact website or service that fails, including any unusual port
- Whether every website fails or only one
- Whether the problem affects one browser, one device, or everyone on the network
- The browser error or HTTP status and approximately when it appeared
- Whether the behavior changes with a VPN or proxy connected

These differences matter. One broken website is not evidence that your entire internet connection is down. A corporate internal site may use DNS and routing that a public site does not.

If you have [Network Doctor](https://networkdoctor.dev/docs/installation/) installed, diagnose the **same host** that fails. A normal run may also contact built-in references and a public DNS resolver.

**On a work or restricted network?** Follow your network's rules first. Replace `example.com` with a host you are allowed to test:

```sh
netdoc --no-reference-egress --public-dns= example.com
```

This skips the built-in reference checks and public DNS comparison. It can still use the system resolver and contact the named target. Fewer checks leave less evidence about where the failure is. Keep both flags on later `netdoc` commands.

**When those extra checks are allowed**, run:

```sh
netdoc example.com
```

If the extra checks are allowed and the service uses a nonstandard HTTPS port, specify it:

```sh
netdoc https://example.com:8443
```

Ordinary diagnostics do not need root access. See the [command reference](https://networkdoctor.dev/docs/reference/#usage-details) for exact target syntax and network options.

## 2. Find the first layer without a successful result

Select a check in Network Doctor to inspect its evidence and suggested next action. A **Warn** is not the same as a **Fail**, and **N/A** means that a check was not applicable or could not establish a meaningful result.

| What you observe | What you know | What remains possible |
| --- | --- | --- |
| DNS does not resolve the hostname | The lookup did not return a usable destination | Wrong name, resolver settings, split DNS, temporary resolver failure |
| DNS resolves but TCP fails | An address was found, but this service connection did not complete | Route or policy issue, filtered port, unavailable listener, service outage |
| TCP connects but TLS fails | The port accepted a connection, but the secure handshake did not succeed | Certificate validation, hostname mismatch, interception, TLS configuration |
| TLS works but HTTP fails | A secure connection was established, but the HTTP exchange did not succeed | Service behavior, premature close, request handling, intermediary |
| HTTP responds with 403, 404, or 503 | An HTTP-speaking component answered | Permissions, requested path, upstream service, application availability |
| Network Doctor passes, but the browser still fails | The sampled target checks worked at that moment | Browser settings, extensions, redirects, other resource hosts, proxy differences |

An HTTP error response is not necessarily a transport failure. Network Doctor treats **receiving an HTTP response** as evidence that the HTTP exchange reached a responding component; whether the application can fulfill your request is a separate question.

Similarly, a TCP timeout does not prove that a firewall blocked the traffic. The target service, route, address selection, filtering, and return path all need consideration.

## 3. Understand why ping can disagree

`ping example.com` sends ICMP Echo requests to an address resolved for the hostname. Websites generally use TCP port 443 and TLS for HTTPS, and browsers may also use HTTP/3 over QUIC. Those are different protocols and can encounter different network policies or endpoint behavior.

Also, a hostname can resolve to several IP addresses. A ping reply from one address does not prove the website connection to another address will succeed.

Consider three **illustrative patterns**, not actual observations from your machine:

1. **Ping replies, but TCP fails.** The host or another address answered ICMP. The website port may still be unreachable or not listening. Check the selected destination, port, service health, and applicable network policy.
2. **Ping replies, TCP connects, but TLS fails.** The path can carry a connection, but HTTPS still needs a valid handshake. Examine Network Doctor's certificate or handshake evidence before changing anything.
3. **Ping times out, but DNS, TCP, TLS, and HTTPS pass.** The tested website path is working despite the missing ICMP reply. The host or network may simply decline ping requests.

This is why [Network Doctor's verdicts do not depend on ICMP](How-Network-Doctor-Works). It tests the service path itself instead of using ping as proof that a website should work.

## 4. Compare independent tools without assuming they test the same thing

If you want a second view, check name resolution with `nslookup example.com` or, where available, `dig example.com`. An answer only establishes what that resolver reported. It does not prove the returned endpoint accepts connections.

For an HTTPS request, `curl` can provide useful detail:

```sh
curl --verbose --max-time 15 https://example.com/
```

Replace the hostname with the real failing site. The output can help distinguish a connection failure, certificate verification error, and received HTTP response. **Review verbose output before sharing it**, since headers, URLs, or other details may be sensitive.

If `curl` works but the browser does not, do not immediately reset the whole network. Compare the exact URL, redirects, proxy behavior, certificate handling, and browser extensions. The browser's developer-tools Network panel can show whether a script, API, login request, or image from a *different hostname* is actually failing.

Network Doctor is not a browser simulator. Its native target checks deliberately bypass configured proxies, while an environment-proxy check reports proxy reachability separately. A passing diagnosis cannot prove that a complete browser session, all embedded resources, or authentication will work.

## 5. Catch failures that come and go

On a restricted network, add `--no-reference-egress --public-dns=` to either command below.

If the failure comes and goes, watch the same target briefly:

```sh
netdoc --watch example.com
```

Write down when the browser failed and compare that time with the diagnostic results. A passing check before or after the incident does not disprove it. Watch Mode repeats network requests, so use it only where those requests are authorized.

If you need to send evidence to an administrator or support person, create a local support report:

```sh
netdoc --support support.ndoc example.com
```

Network Doctor does not upload the file. Review it before sharing, especially if the target or network contains internal names or addresses.

## Bottom line

**Ping working does not mean the website works.** It means a particular ICMP test received a reply. The next useful step is to test the name, service port, secure handshake, and HTTP exchange independently, then inspect browser-specific behavior if those checks pass.

Use [Getting Started](Getting-Started) to run your first Network Doctor diagnosis and [Understanding Your Diagnosis](Understanding-Your-Diagnosis) to interpret a result. If the problem happens only over a VPN, see [VPN Connected but Websites Won't Load?](VPN-Connected-but-Websites-Wont-Load) for tunnel-specific DNS, routing, and path-MTU considerations.
