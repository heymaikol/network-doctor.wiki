# DNS Server Not Responding? Find Out What Actually Failed

If your browser can't find a website or your device says the DNS server isn't
responding, try these checks before installing anything or changing your network
settings. The error alone doesn't tell you what failed.

## 1. Check the scope before changing DNS settings

1. **Check the spelling and try another site.** Open a familiar public website
   you know usually works. If it opens but the first site still fails, start
   with the address or site that fails.
2. **Try the same sites on a second device, if you have one.** Use the same
   Wi-Fi, without relying on mobile data for the test. See [how to test Wi-Fi
   without using mobile data](WiFi-Connected-but-No-Internet#1-check-whether-the-problem-is-one-device-or-the-whole-network). Only open sites you're
   allowed to access on that device. If both devices struggle with several
   sites, the problem may be shared, but that doesn't tell you where it started.
3. **Notice if it happens in only one browser or while using a VPN.** If you're
   allowed to use another browser, compare there. Keep required VPN and DNS
   settings in place.

If the network requires sign-in, use the sign-in page you know belongs to that
network. A sign-in page can affect what the connection test tells you.

[Choose a next step based on what works and what doesn't](#5-choose-a-safe-next-step-from-the-evidence).
Keep private site names and addresses out of public posts.

## 2. Ask the configured resolver what happened

If `nslookup` is available, try the actual hostname that failed:

```sh
nslookup example.com
```

Replace `example.com` with the hostname, without `https://` or a URL path.
The command is available on Windows and macOS and on many Linux systems. If it
is missing, use the Network Doctor checks below rather than installing tools
in the middle of an outage.

The response matters more than the phrase "DNS error":

| Observation | What it tells you | What it does not prove |
| --- | --- | --- |
| One or more addresses returned | That resolver returned an answer | The website or its TCP/TLS service works |
| Nonexistent domain or `NXDOMAIN` | The resolver replied that the name was not found | Every resolver has the same view, especially for private names |
| `SERVFAIL` or another server error | A resolver answered, but could not complete the requested lookup | That internet access or the website itself is down |
| Timeout or no response | This query did not complete in time | Which device, link, policy, or resolver caused it |

An error from `nslookup` is not always the same result your browser sees.
Browsers, VPN clients, local filtering software, and encrypted-DNS settings
can take different resolution paths.

## 3. Use Network Doctor to separate DNS from internet access

On a work, school, or restricted network, check its rules first. Use only
hostnames you’re authorized to test, including private or work names. Unsure?
[Use the no-install checks in Step 1](#1-check-the-scope-before-changing-dns-settings).

Checks can contact the destination, your configured DNS server, a public DNS
resolver, and built-in test services.
[See what Network Doctor contacts](How-Network-Doctor-Works#what-it-contacts-and-what-it-does-not).

If those checks are allowed:

```sh
netdoc example.com
```

[Network Doctor](https://networkdoctor.dev/docs/installation/) is a free,
open-source terminal diagnostic tool for Linux, macOS, and Windows. Ordinary
checks do not need administrator or root privileges.

Replace the example hostname with the failing destination. Network Doctor
examines interface state and independent connectivity evidence, including
system DNS, an optional public DNS second opinion, TCP, TLS, HTTP, and other
applicable checks. Select a row to inspect the recorded result.

Read the results together:

| What Network Doctor shows | Useful interpretation | Next question |
| --- | --- | --- |
| Interface or general egress fails | DNS failure may be downstream of a broader connectivity problem | Is the device connected, routed, and permitted to reach the internet? |
| System DNS fails, public DNS resolves | The configured resolver path may be failing or filtering | Is the system using the intended router, VPN, or local DNS service? |
| Both DNS paths fail or cannot run | The cause is not yet isolated | Does general egress work, and is a public resolver allowed on this network? |
| DNS returns no usable records | The requested hostname did not provide the needed address in this test | Is the name correct, published, or private to another DNS view? |
| DNS works, but TCP or TLS fails | Name resolution succeeded in this test; a later connection step failed | Is the service listening, reachable, or presenting valid TLS? |
| Ordinary DNS works, but encrypted DNS fails | The transports behave differently | Does the browser require a separate secure-DNS provider? |

The public DNS second opinion uses a public resolver by default. Its failure
does not prove the system resolver is broken: some organizations block direct
public DNS, and VPN or corporate names may intentionally have different
answers. Network Doctor reports resolver disagreement as a warning, not an
automatic failure.

If the other checks are allowed but policy or privacy rules prohibit the
public DNS comparison, run:

```sh
netdoc --public-dns "" example.com
```

This disables only the public-DNS comparison. Other probes can still contact
external reference endpoints.

For more detail on what each row means, see
[Understanding Your Diagnosis](Understanding-Your-Diagnosis#dns-the-name-did-not-resolve)
and [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

### Read the homepage demo

The video runs `netdoc printer.invalid` on Linux. `printer.invalid` is a
deliberately invalid example name, not a real printer. The general internet
check passes, but DNS cannot resolve that name, so later checks for that
target are skipped. This result alone cannot tell you whether the name is
missing or the resolver has a problem.

For a real name that fails, check its spelling and try another site that
normally works on the same network. Keep required VPN and DNS settings in
place. The screen offers `d` for a DNS lookup with `dig` and shows
`cat /etc/resolv.conf` to inspect the Linux resolver. Use `R` to retest or
`w` to save a local report. Review it before sharing.

[Download the demo video (MP4)](https://networkdoctor.dev/assets/hero.mp4).

## 4. Inspect your DNS configuration without changing it

The exact configuration screen differs by operating system. These commands
only display information:

**Windows (PowerShell or Command Prompt):**

```powershell
ipconfig /all
```

Find the active adapter's DNS servers. A VPN or corporate network may supply
different servers from your home router.

**macOS (Terminal):**

```sh
scutil --dns
```

Look for the relevant resolver configuration. Multiple scoped or supplemental
resolvers are normal on systems using VPNs.

**Linux using systemd-resolved (Terminal):**

```sh
resolvectl status
```

If `resolvectl` is unavailable, your distribution may use another resolver
manager. Refer to its own network settings rather than assuming
`/etc/resolv.conf` contains the complete active policy.

Compare the listed servers and search domains against the network you intended
to join. Do not post private DNS addresses or internal domain names publicly
when asking for support.

## 5. Choose a safe next step from the evidence

If DNS returns an address but the page still won’t load, [skip to the website connection checks](#dns-resolves-but-the-browser-still-cannot-load-the-page).

### Only one device fails

Check the active network connection, local DNS filtering software, VPN state,
and whether the device received the intended DNS servers. Compare its settings
with a working device where the networks and policies are comparable. Avoid
changing several settings at once, because doing so hides which change helped.

### Every device on your home network fails

Check whether the router has an upstream connection and whether its configured
DNS service is reachable. If you administer the router, a restart may be a
reasonable later step, but it disconnects other devices. On managed networks,
ask the administrator instead of resetting shared equipment.

### Private or work hostnames fail, but public sites work

Check VPN connection state and the DNS or search-domain configuration provided
by your organization. Public resolvers generally cannot answer private names;
replacing corporate DNS with an arbitrary public server can make this worse.
See [VPN Connected but Websites Won't Load?](VPN-Connected-but-Websites-Wont-Load).

### DNS resolves but the browser still cannot load the page

First, try the same URL in another browser, if you’re allowed to use one.
If it fails in both, or you can’t try another browser,
[check the connection to that website](Ping-Works-but-Websites-Wont-Load)
before changing DNS settings. You don’t need to run ping first.

Those checks look beyond DNS: TCP port, TLS, HTTP response, browser proxy,
redirects, or other resource hosts. If the problem affects several sites, see
[Wi-Fi Connected but No Internet?](WiFi-Connected-but-No-Internet).

Flushing DNS caches can help with a *stale cached answer* after the underlying
record or configuration is corrected. It does not fix an unreachable resolver
or an upstream outage, so it is not the first step for an unexplained timeout.

## 6. If the error comes and goes

For intermittent failures, compare a bounded Watch Mode session with the time
the browser error appears:

```sh
netdoc --watch example.com
```

Stop the session after collecting enough evidence. Repeated probes generate
traffic, so follow the network's acceptable-use rules.

For recurring failures and Watch Mode's sampling limits, see
[Internet Keeps Disconnecting?](Internet-Keeps-Disconnecting).

If a trusted technician asks for a support report, you can generate one locally:

```sh
netdoc --support support.ndoc example.com
```

Network Doctor does not upload it. Review the report before sharing, since
hostnames and addresses may describe private parts of your network.
Personal Network Diagnosis does not accept reports through its form or by email.

## Bottom line

**DNS server not responding is a symptom, not the root cause.** First confirm
whether name resolution actually fails and whether general connectivity works.
Then compare the configured resolver, any permitted second opinion, and the
subsequent TCP, TLS, and HTTP checks. Change only the setting supported by
the evidence.

For installation and your first diagnosis, start with
[Getting Started](Getting-Started).

Still stuck with a DNS problem on your home network?
Requests for [Personal Network Diagnosis](https://networkdoctor.dev/personal-network-diagnosis/)
are paused. When open, it offers optional written help, with no report upload or remote access.
