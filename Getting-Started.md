
# Getting Started

New to Network Doctor? Start with step 1 below. To skip installation, [find a free guide for your symptom](Troubleshooting-and-FAQ). Already know the tool? [Find a command or flag](https://networkdoctor.dev/docs/reference/#usage-details).

<nav class="guide-sequence" aria-label="First diagnosis steps">
  <ol>
    <li><a href="#1-install">Install</a></li>
    <li><a href="#2-run-it">Run it</a></li>
    <li><a href="#3-read-the-screen">Read the screen</a></li>
  </ol>
</nav>

## 1. Install

<p class="guide-actions"><a href="https://networkdoctor.dev/docs/installation/">Choose Windows, macOS, or Linux</a></p>

After installing, check that Network Doctor starts. The package is called `network-doctor`; the command is `netdoc`.
Already installed? [Run your first diagnosis](#2-run-it).

<p class="command-title">Package manager or Go install · Verify installation</p>

```sh
netdoc --version
```

**Windows ZIP:** In PowerShell, run `.\netdoc.exe --version` from the extracted folder.

**Standalone Mac or Linux:** In the download folder, run `./FILENAME --version`
using the full filename. Use the same `./` path for your first diagnosis.

You should see a version line like `netdoc 2.5.0` (your version may differ).
That tells you the command starts, not that any network check passed.

<p id="command-not-found"><strong>“Command not found” or “not recognized”?</strong></p>

- **Windows ZIP:** In Explorer, open the extracted folder containing
  `netdoc.exe`. Type `powershell` in the address bar and press Enter. Run
  `.\netdoc.exe --version`.
- **Package manager:** Open a new terminal and run `netdoc --version`.
  Still stuck? [Check your installation](https://networkdoctor.dev/docs/installation/#check-your-installation).
- **Standalone Mac or Linux:** If the executable still won’t start, see the
  [standalone instructions](https://networkdoctor.dev/docs/installation/#prebuilt-binaries-go-install-and-building-from-a-clone).

## 2. Run it

Open Terminal on macOS, a terminal app on Linux, or PowerShell on Windows.
For Windows ZIP, open PowerShell in the extracted folder.
For a standalone Mac or Linux download, use the same `./filename` that printed your version in place of `netdoc` below.
If the command won’t start, [check your installation](#command-not-found).

> **First, check what your network allows.** On a work or school network,
> follow its testing rules. If you’re unsure whether you can test, ask first.
> If your network allows the built-in online checks, [skip to the online examples](#online-checks-if-allowed).
>
> If your rules allow these diagnostics but not the built-in online checks,
> use the commands below. They can still contact your configured DNS server
> and any target you name.
>
> These commands skip the built-in online checks and the public DNS comparison.
> With no target, these checks do not test internet reachability.
> [See what the flags change](https://networkdoctor.dev/docs/reference/#usage-details).

- **If netdoc worked by name during Install:**<br />
  `netdoc --no-reference-egress --public-dns=`
- **Windows download (ZIP):**<br />
  `.\netdoc.exe --no-reference-egress --public-dns=`
- **Standalone example** (Linux x64, only if this is your exact filename):<br />
  `./netdoc_2.5.2_linux_amd64 --no-reference-egress --public-dns=`

### Online checks, if allowed

These examples can contact Network Doctor’s built-in test services and a
public DNS resolver. If your network allows those checks, choose one. If only one site has trouble, choose **One site**.
If several sites have trouble or you’re not sure, start with **This computer**.

**This computer**

- Installed command:<br />
  `netdoc`
- Windows ZIP:<br />
  `.\netdoc.exe`

**One site** (replace `github.com` with the site giving you trouble)

- Installed command:<br />
  `netdoc github.com`
- Windows ZIP:<br />
  `.\netdoc.exe github.com`

## 3. Read the screen

**A run can finish with a failed check.** For example, Network Doctor 2.5.0 reported “The interface list could not be read; the link state is unknown.” That is a completed check result, not proof that the connection is down. Select a **FAIL** row to see what was observed and what to try next.

| State | Meaning |
|---|---|
| **✓ PASS** | It worked. |
| **! WARN** | It worked, but something was impaired. |
| **✗ FAIL** | It didn’t work. |
| **⊘ SKIP** | The check didn’t run; it has no result. |
| **– N/A** | This check doesn’t apply. |

[Understand the result](Understanding-Your-Diagnosis), or press `?` for keyboard help.
If the text is hard to read, press `T` and choose **contrast**. Press `D` to read the selected check's full evidence.

## 4. Get proof, not just a verdict

A diagnosis row is *evidence*. When you want to see the real thing, Network
Doctor runs the actual tools for you as cancellable, streaming jobs: several at
once, with `tab` switching between them. The hotkeys map to whatever each OS
ships: `ping`, `dig`/`nslookup`, `curl`, `traceroute`/`tracert`, `mtr`/`pathping`,
`ss`/`netstat`, `ip route`/`route print`, and `nmap`.

The exact per-OS command each key runs is in the Reference’s
[Drill-down tools](https://networkdoctor.dev/docs/reference/#drill-down-tools)
table. Three things about them are worth remembering:

- Tool output is size-limited, and terminal control sequences are made inert.
  This does not remove private network details.
- The two *active* probes, the `nmap` port scan and the LAN map, are gated
  behind an explicit confirmation before they send anything.
- Nothing escalates privilege, and commands are built as argument slices, never
  as shell strings.

`netdoc --toolbox [host]` opens straight into the toolbox without running the
diagnosis first, for when you already know what you want to look at.

## 5. The three workflows worth knowing

### The intermittent failure

[Watch the Watch Mode demonstration (37 seconds)](https://youtu.be/t8G7p20Nuxc)

See how Network Doctor detects a simulated local device losing connectivity, records the incident, and observes recovery while general internet access remains healthy.

```sh
netdoc --watch host
```

Re-runs continuously, five seconds apart. The TUI keeps a strip of the last 20
states per check plus a failure count, so a check that fails one pass in twenty
is visible, which is exactly the failure you cannot catch by staring at a single
run.

### The bug report, or the script

```sh
netdoc --json host
```

Runs headless and prints one JSON document. Field names, the status vocabulary
(`PASS`/`WARN`/`FAIL`/`SKIP`/`N/A`), and the verdict vocabulary are **stable and
safe to script against**. `failed_stage` names the first check that failed, which
is usually enough to route a bug report without reading any prose.

Combined with `--watch` it streams one compact JSON object per line (NDJSON) with
an added timestamp, until interrupted:

```sh
netdoc --json --watch host | jq -c 'select(.ok | not) | {ts, failed_stage, summary}'
```

The full JSON schema, including every optional per-check field, is in the
Reference’s [JSON output](https://networkdoctor.dev/docs/reference/#json-output)
section.

> **For public issues**, don’t attach raw diagnostic output or a full report.
> See [what to share instead](Development-and-Contributing#before-opening-an-issue).

### The narrowed run

```sh
netdoc --check dns,target_tcp,tls example.com
netdoc --skip internet_tcp,quic_udp_443 example.com
```

`--check` limits the run to those probe IDs *plus everything they depend on*.
`--skip` removes probes and anything that then has no prerequisite. These flags
help you focus on particular checks, but they do not restrict which addresses
or services a remaining check may contact. On a restricted network, see the
[restricted-network instructions](#2-run-it) above.

The probe IDs are stable. An unknown one is rejected before any diagnostics start,
and the error message lists every valid ID, which is the fastest way to see the
current set.

## Exit codes

For a normal diagnosis, `0` means it finished and none of the checks that ran
failed. `1` means a check failed or you quit before the diagnosis finished.
A failed check does not tell you what caused it. If the command exits with
`2`, read the error rather than treating it as a connectivity result. For comparisons and other modes, see the
[full exit-code table](https://networkdoctor.dev/docs/reference/#exit-codes).

## First-run details

- **Verify a download:** Releases carry signed build attestations. See [Verify your download](https://github.com/heymaikol/network-doctor/blob/main/README.md#verify-your-download) for `gh attestation verify`.
- **Installing the simulator:** The project’s prebuilt Linux packages (`.deb`, `.rpm`, and `.apk`) and the two community AUR packages include both `netdoc` and `netdoc-sim`. Homebrew installs only `netdoc`, even on Linux. On Mac or Windows, use a Linux container for Challenge Mode. See [Simulator Overview](Simulator-Overview).
- **What a check can show:** With default settings and no target, Network Doctor checks local interfaces, direct internet reachability, proxy, DNS, encrypted DNS and Wi-Fi. A named target adds checks relevant to that destination, such as DNS, TCP, TLS, HTTP and path MTU. A target can be a hostname, a hostname with a port, an IP address, or a URL. The port or URL scheme can change which checks run. For example, `netdoc host:22` uses SSH banner checks rather than TLS.
- **Status and controls:** WARN does not count as failure or change the exit code. Some checks don’t apply, such as DNS against an IP literal. Machine-readable output also includes a verdict. Use `netdoc --keys vim` for `gg`/`G`, `ctrl+b`/`ctrl+f` and `ctrl+u`/`ctrl+d`.
- **Look up a command:** See the [command and flag reference](https://networkdoctor.dev/docs/reference/#usage-details) or run `netdoc --help`.

## Where next

- [Understanding Your Diagnosis](Understanding-Your-Diagnosis): the verdict, and
  what to do about it.
- [How Network Doctor Works](How-Network-Doctor-Works): why the probes are laid
  out the way they are.
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ): rows that surprise people.
