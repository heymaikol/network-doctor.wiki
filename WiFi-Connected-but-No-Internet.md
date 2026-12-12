# Wi-Fi Connected but No Internet? Find Where the Connection Fails

Your laptop or desktop says **Connected** to Wi-Fi, but websites will not open.
You may see “No internet,” “Connected, no internet access,” or a browser timeout.

**Connected to Wi-Fi does not mean connected to the internet.** It usually means
your device joined a wireless network. That does not prove it has a working
route to the internet, a usable DNS resolver, or access to the website you want.
The quickest useful test is to find **which of those steps fails**, before
changing network settings.

This guide covers Windows, macOS, and Linux. It starts with observations that
do not change your configuration.

## 1. Check whether the problem is one device or the whole network

Before resetting anything, make three comparisons:

1. **Try another device on the same Wi-Fi.** If several devices cannot reach
   websites, investigate the router, its upstream connection, and any reported
   provider outage. That pattern is evidence, not proof of a provider fault.
2. **Try a different website.** If one fails but others load, you may be dealing
   with a particular destination or service rather than a general outage.
3. **Check for a sign-in page.** Hotel, airport, guest, and campus networks may
   require a captive-portal login. Follow the network's legitimate sign-in
   process before diagnosing ordinary internet access.

An operating system's “No internet” label is itself a connectivity test with
limits. A network may block the endpoint used for that label while still
allowing the website you need, or it may let that endpoint through while
blocking other traffic. Test the actual symptom.

## 2. Run a general connection diagnosis

[Network Doctor](https://networkdoctor.dev/docs/installation/) is a free,
open-source terminal application for Linux, macOS, and Windows. It runs
independent network checks and explains the evidence behind its findings.
Ordinary diagnostics do not require root or administrator privileges.

**On a work or restricted network?** Follow your network's rules first. Start with local connection checks without built-in reference checks or the public DNS comparison:

```sh
netdoc --no-reference-egress --public-dns=
```

This cannot establish internet reachability. To check a specific site you are allowed to test, add its hostname to the same command. The run may still use your system resolver and contact the named host.

**When external checks are allowed**, start without a target:

```sh
netdoc
```

This uses built-in reference endpoints and can query a public DNS resolver to sample general connectivity. It does not test your Wi-Fi password, signal strength, or router hardware; a pass does not guarantee every website works.

To check one site, run `netdoc example.com` with the affected hostname. The same network rules apply. Select a row to see the evidence and next step. See the [command reference](https://networkdoctor.dev/docs/reference/#usage-details) for other ports and protocols.

## 3. Read the first failed layer, not just the overall label

<table class="verdict-matrix" role="table" aria-label="Wi-Fi diagnosis: what to check next">
  <thead role="rowgroup">
    <tr role="row">
      <th scope="col" role="columnheader">What the checks show</th>
      <th scope="col" role="columnheader">What that suggests</th>
      <th scope="col" role="columnheader">What to examine next</th>
    </tr>
  </thead>
  <tbody role="rowgroup">
    <tr role="row">
      <th scope="row" role="rowheader">No usable non-loopback interface</th>
      <td role="cell">Network Doctor did not see an active interface it could use</td>
      <td role="cell"><span class="verdict-next-label" aria-hidden="true">Next: </span>Wi-Fi adapter state, airplane mode, connection status, local configuration</td>
    </tr>
    <tr role="row">
      <th scope="row" role="rowheader">Interface is up, but direct internet egress fails</th>
      <td role="cell">Association to the local network did not establish reachability to the sampled public endpoints</td>
      <td role="cell"><span class="verdict-next-label" aria-hidden="true">Next: </span>Default route, local gateway, upstream connection, firewall or network policy</td>
    </tr>
    <tr role="row">
      <th scope="row" role="rowheader">Reference egress succeeds, but DNS for the target fails</th>
      <td role="cell">Some outbound connectivity works, but the hostname did not resolve</td>
      <td role="cell"><span class="verdict-next-label" aria-hidden="true">Next: </span>Resolver configuration, captive portal, split DNS, mistyped hostname</td>
    </tr>
    <tr role="row">
      <th scope="row" role="rowheader">DNS resolves, but target TCP fails</th>
      <td role="cell">An address was found, but a connection to that service did not complete</td>
      <td role="cell"><span class="verdict-next-label" aria-hidden="true">Next: </span>Target port, route, service availability, filtering, return path</td>
    </tr>
    <tr role="row">
      <th scope="row" role="rowheader">TCP connects, but TLS fails</th>
      <td role="cell">A service accepted the connection, but secure setup did not complete</td>
      <td role="cell"><span class="verdict-next-label" aria-hidden="true">Next: </span>Certificate validation, hostname, interception, server settings</td>
    </tr>
    <tr role="row">
      <th scope="row" role="rowheader">HTTPS checks pass, but the browser fails</th>
      <td role="cell">The sampled service checks worked at that moment</td>
      <td role="cell"><span class="verdict-next-label" aria-hidden="true">Next: </span>Browser proxy, extensions, redirects, another resource host, application behavior</td>
    </tr>
    <tr role="row">
      <th scope="row" role="rowheader">The environment proxy works, but direct egress does not</th>
      <td role="cell">This network may require an approved proxy for outbound traffic</td>
      <td role="cell"><span class="verdict-next-label" aria-hidden="true">Next: </span>Authorized proxy configuration and network policy</td>
    </tr>
  </tbody>
</table>

A failed TCP connection does not identify a firewall as the cause by itself.
An HTTP response such as 403 or 503 also means something answered; it is not
the same thing as a failed network connection. A **Warn** is not a failure,
and **Skip** means a prerequisite prevented a check from running.

Network Doctor's native destination checks deliberately bypass configured
proxies, while its environment-proxy check examines that route separately.
This helps explain why a browser configured to use a proxy can behave
differently from a direct connection.

## 4. Choose the next safe step from the evidence

### If every device on the Wi-Fi fails

Confirm that your access point or router still has an upstream connection and
check your provider's reported service status using another connection if
available. Restarting a home router may be reasonable if you administer it,
but it temporarily disconnects everyone. On workplace, school, or shared
networks, ask the administrator rather than resetting equipment.

### If only one device fails

Check that the device has the intended Wi-Fi connection and that VPN or proxy
settings match the network you are using. Compare the result with a device
that works. Do not change DNS servers, disable a firewall, or reset the
network stack solely because the Wi-Fi icon says “Connected.”

For a second view of hostname resolution, use `nslookup example.com` if that
tool is available. An answer confirms what that resolver returned; it does not
prove the website accepts connections. On managed networks, internal names
may intentionally return different results from public DNS.
If the device explicitly reports a DNS server error, use the
[DNS Server Not Responding?](DNS-Server-Not-Responding) guide to distinguish
a timeout, a missing name, and a later connection failure.

### If some sites work and others do not

Use `netdoc` on the **failing** hostname, not only a well-known site that
works. This can distinguish a name-resolution problem from a TCP, TLS, or HTTP
problem. If `ping` responds but the browser still fails, see
[Ping Works but Websites Won't Load?](Ping-Works-but-Websites-Wont-Load).
If the problem appears only when a VPN connects, see
[VPN Connected but Websites Won't Load?](VPN-Connected-but-Websites-Wont-Load).

### If Network Doctor passes but the browser still fails

Compare the exact URL, browser proxy settings, extensions, redirects, and any
other hostnames the page loads. A passing check samples a destination; it
does not reproduce a full browser session or prove that every embedded
resource, login, or application request will succeed.

## 5. Capture a failure that comes and goes

On a restricted network, add `--no-reference-egress --public-dns=` to the Watch and support-report commands below.

If Wi-Fi remains connected but internet access drops for short periods, run
a bounded Watch Mode session against the affected destination:

```sh
netdoc --watch example.com
```

Note the time of the browser failure and compare it with the recorded checks.
Repeated probing can itself generate network traffic, so stop when you have
enough evidence and follow the network's acceptable-use rules.

For guidance on interpreting Watch Mode incidents, sampling limits, and
repeated disconnects, follow
[Internet Keeps Disconnecting?](Internet-Keeps-Disconnecting).

If you need help, create a support report locally:

```sh
netdoc --support support.ndoc example.com
```

Network Doctor does not upload the file. Review it before sharing, since it
may contain hostnames, addresses, or other details about your network.

## Bottom line

**Wi-Fi connected but no internet** is a symptom, not a diagnosis. First find
out whether it affects one device or several. Then test the actual path from
the interface through internet egress, DNS, TCP, TLS, and the website response.
Use the result to choose a specific next step instead of making several
network configuration changes at once.

For your first diagnosis, see [Getting Started](Getting-Started). For an
explanation of each result, see
[Understanding Your Diagnosis](Understanding-Your-Diagnosis) and
[Troubleshooting and FAQ](Troubleshooting-and-FAQ).
