# Wi-Fi Connected but No Internet? Find Where the Connection Fails

Wi-Fi can be connected even when the internet isn’t working. Start here before installing anything or changing network settings.

## 1. Check whether the problem is one device or the whole network

1. **Open a different, familiar website on this device.** If it opens, focus on the site that still won’t load.
2. **Try both sites on another device on the same Wi-Fi.** Check that the network name matches on both devices.

   If you use a phone and need mobile data now, leave it on and use another device if you can. Otherwise, keep Wi-Fi on and temporarily turn mobile data off: **Settings > Cellular > Cellular Data** on iPhone, or search Settings for **Mobile data** on Android. Turn mobile data back on after the test if it was on before.

**On guest Wi-Fi?** Check for the network’s legitimate sign-in page first, for example at a hotel or airport.

**What happened?**

- [Several devices fail](#if-every-device-on-the-wi-fi-fails)
- [Only one device fails](#if-only-one-device-fails)
- [Only some sites fail](#if-some-sites-work-and-others-do-not)

No second device? Trying another site still helps, but it can’t tell you how many devices are affected.

## 2. Run a general connection diagnosis

Still stuck? Network Doctor is a free tool you run by typing a command. Open the [first-run guide](Getting-Started#1-install) and choose Windows, macOS, or Linux. If this device is offline, use a working device to download the right file and transfer it.

Once installed, open PowerShell on Windows or Terminal on macOS or Linux. Ordinary checks don't need administrator rights. Windows ZIP users should open PowerShell in the extracted folder and use `.\netdoc.exe` instead of `netdoc` in the examples. For a standalone macOS or Linux download, use `./` followed by the downloaded filename instead of `netdoc`.

For your own home network, start with this command. It can contact built-in test services and a public DNS resolver. It doesn't check your Wi-Fi password, signal strength, or router hardware.

```sh
netdoc
```

If the command isn't found, use [Check your installation](https://networkdoctor.dev/docs/installation/#check-your-installation). If only one site fails, run `netdoc example.com`, replacing `example.com` with a site name you're allowed to test. This can contact the target and your configured resolver.

<details markdown="1">
<summary>Work or other restricted networks</summary>

Follow the network's rules. With permission, this skips built-in reference checks and public DNS comparison. It checks the local connection but cannot establish internet reachability:

```sh
netdoc --no-reference-egress --public-dns=
```

If you name a target, Network Doctor can still contact it and use your configured resolver.

</details>

## 3. Read the first failed layer, not just the overall label

Start with the summary and first **Fail**. Select that row to see the evidence and what to check next. **Warn** is not a failure, and **Skip** means the tool couldn't run that check.

- **Interface failed:** Check Wi-Fi or airplane mode on this device.
- **Internet check failed:** Compare another device and check the router or provider status. This alone doesn't identify what's at fault.
- **DNS failed:** The device couldn't turn the name into a usable address. Check the spelling or see [DNS Server Not Responding?](DNS-Server-Not-Responding).

<details markdown="1">
<summary>Technical details: read the check-by-check table</summary>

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

The operating system's “No internet” indicator and Network Doctor each test a sample. A passing sample doesn't guarantee every website works. An HTTP error such as 403 or 503 means something responded, unlike a failed connection. The native checks and the environment-proxy check use separate paths. See the [command reference](https://networkdoctor.dev/docs/reference/#usage-details) for exact flags and protocols.

</details>

## 4. Choose the next safe step from the evidence

### If every device on the Wi-Fi fails

Check your internet provider's outage page using another connection if you have one. Several devices failing together doesn't prove the provider is at fault.

If you manage your home router and it's safe to take everyone offline briefly, **restart it without resetting it**. Unplug its power cable, wait about 30 seconds, then plug it back in. Wait for the usual lights to come back before trying the same sites again.

**Don't press the Reset button.** A factory reset can erase your Wi-Fi name, password, and other settings. If you're unsure which box or cable to use, check your provider's instructions. On a managed network, contact the administrator instead.

### If only one device fails

If you can use another trusted Wi-Fi network, try the same public sites on the device that fails. Success there points you back to how the device connects at home. If it fails on both, check the device or app next. Neither comparison proves the cause. If you can’t compare, try a different public website on this device.

If you have a working device on the same Wi-Fi, compare its Wi-Fi, VPN, and proxy settings with the failing device’s. Don't disable required protections or change several settings at once. If you see a DNS error, start with the [DNS guide](DNS-Server-Not-Responding).

<details markdown="1">
<summary>Optional: check how a site name is resolved</summary>

On a network where you have permission, `nslookup example.com` shows what the configured resolver returns for the site name. An answer doesn't prove that the website accepts connections. Internal names on a managed network may intentionally get different results from public DNS.

</details>

### If some sites work and others do not

Test the hostname that actually fails. See [Ping Works but Websites Won't Load?](Ping-Works-but-Websites-Wont-Load) or [VPN Connected but Websites Won't Load?](VPN-Connected-but-Websites-Wont-Load) if either fits.

### If Network Doctor passes but the browser still fails

Try the exact URL in another browser. Compare proxy settings, extensions, and redirects. A successful check doesn't reproduce a whole browser session or prove a login works.

## 5. Capture a failure that comes and goes

Write down when it dropped, what stopped working, and whether another device lost access at the same time.

<details markdown="1">
<summary>Optional: watch for drops or save a support report</summary>

Only run checks the network allows. On restricted networks, add `--no-reference-egress --public-dns=` before the target. The target and your configured resolver can still be contacted.

To watch a site you are allowed to test, replace `example.com` with its hostname. When you have enough evidence, press `q` on the interactive results screen to stop Watch Mode. Each check can generate traffic, and a short drop can happen between checks.

```sh
netdoc --watch example.com
```

For a separate, one-time support report, stop Watch Mode first:

```sh
netdoc --support support.ndoc example.com
```

A later report cannot reconstruct a missed drop. Network Doctor writes it locally and does not upload it. Support reports redact some details but aren't anonymous. Review it and share only what you're authorized to disclose. For more on intermittent failures, see [Internet Keeps Disconnecting?](Internet-Keeps-Disconnecting).

</details>

## Bottom line

Find out whether it's one site, one device, or several devices. Start with the free checks above. For help reading your result, see [Understanding Your Diagnosis](Understanding-Your-Diagnosis) and [Troubleshooting and FAQ](Troubleshooting-and-FAQ). For installation and first use, see [Getting Started](Getting-Started).

Tried the free steps and still stuck on your own home network? Requests for the [optional introductory $25 written diagnosis](https://networkdoctor.dev/personal-network-diagnosis/) are paused. For a workplace or managed network, contact your IT team instead.
