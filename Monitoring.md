# Monitoring

**New in 2.0 (beta).** *Since 2.0.0-beta.1.* Very early, for testing only. Not
recommended for production. The stable release is 1.23.0.

> **Monitoring and the agent are completely optional.** CortenDesk works
> exactly the same without them: the console, the ID server, the relay, the
> web client and stock RustDesk clients need no agent. Monitoring is off until
> you turn it on, and nothing is installed on any machine unless you install
> the agent there yourself.

Monitoring adds the [CortenDesk Agent](https://github.com/marcpope/cortendesk-agent),
a small service for Windows, macOS and Linux that reports health and inventory
to the console, and can upgrade RustDesk, install OS updates and reboot when
you allow it.

## Trying the beta

1. Back up first: **Settings > Backups**, then **Back up now**.
2. Run the `beta` image tag instead of `latest` or a version number:
   `marcpope/cortendesk:beta` or `ghcr.io/marcpope/cortendesk:beta`. Pin
   `2.0.0-beta.1` if you'd rather not move to the next beta automatically.
3. Turn on **Settings > Monitoring > Enable Monitoring**.

**Going back:** set the image tag back to `1.23.0`. Your data stays, because
the beta only adds tables and columns. 1.23.0 ignores them.

## Settings

All under **Settings > Monitoring**.

| Setting | Default | What it does |
|---|---|---|
| Enable Monitoring | Off | Shows the Monitoring menu and lets agents report. When off, the agent endpoints don't answer; stored agents and history are kept. |
| Report interval | 60 seconds | How often agents report, 30 to 900 seconds. Agents pick it up on their next report. |
| Keep history for | 14 days | Report history older than this is deleted nightly, up to 365 days. |
| Agent connection URL | Empty | The address and port agents use to reach the console, when it differs from the one you browse to (another name, a non-443 port, a proxy). Empty uses this console's own address. |
| Allow remote commands | Off | Lets users with the Remote commands permission upgrade RustDesk, install updates and reboot. |
| Update agents automatically | On | Agents older than the version this console ships update themselves. |

## Adding machines

**Monitoring > Add agent** walks through it:

1. **Pick an enrollment token**, or create one. A token is an install key: one
   command enrolls any number of machines, which suits rolling out through
   Group Policy, Intune or an RMM script. Each machine swaps it for its own key
   on first contact, so revoking or expiring a token never affects machines
   already installed. A token can put new machines in a device group, which
   decides who sees them, and can expire or be limited to a number of uses.
2. **Install**: pick Windows, macOS or Linux and run the one-line command it
   shows, as Administrator or with `sudo`. The page also has a manual download
   with each file's sha256, and the commands to check status and uninstall.
3. **Check it reports**: new machines appear on the page within seconds.

Install options:

- `--no-commands`: the machine refuses remote commands. It still reports and
  still updates the agent.
- `--ca-file <pem>`: trust a private certificate authority, for a console with
  a certificate from your own CA. There is no option to skip certificate
  checks.

The agent runs as SYSTEM on Windows and as root on macOS and Linux. It opens no
listening ports. Windows builds are signed by Marcus Pope, macOS builds are
notarized.

### https or plain http

Agents use https. Plain http works only when the console's address is on a
private network: 10.x, 172.16-31.x, 192.168.x, 100.64-127.x (carrier-grade NAT,
Tailscale) or IPv6 `fd..`. The agent checks the real address on every
connection, so a name that points at a public address is refused. Over http
the token and the agent's traffic are not encrypted, so use it only on a
network you trust. The Add agent page warns when agents can't use the address.

## The dashboard

- **Overview**: what needs attention, RustDesk versions across the fleet
  (older versions in amber, with a link to the machines behind), and fleet
  health tiles.
- **Machines**: every agent with its state and key numbers, filters (offline,
  needs attention, older RustDesk and more), and bulk actions.
- **A machine's page**: CPU, memory, disk and network charts, disks, network,
  RustDesk state, security (antivirus, firewall, disk encryption, SMART,
  pending updates), hardware and software inventory, local admins, and its
  command history. Each agent links to its RustDesk device when the RustDesk ID
  matches, so the device page shows the same data.

A machine counts as offline after three report intervals without a report.

### Needs attention

| Issue | When |
|---|---|
| Firewall is off | The OS firewall is disabled |
| *name* is off / out of date | An antivirus product is disabled or its definitions are old |
| SMART warning on *drive* | A drive reports a SMART problem |
| *mount* below 10% free | A disk is nearly full |
| *service* stopped | A service you asked it to watch isn't running |
| Updates failed | Recent OS updates failed to install |
| RustDesk is not running | RustDesk is installed but its service isn't running |

**Acknowledge** an issue you accept, such as a firewall you keep off on
purpose. It drops out of Needs attention on the machine and on the dashboard,
and stays acknowledged until you restore it from the **Acknowledged** list.

**Watch services** on a machine's page lists services to check, one per line:
the service name on Windows (`MSSQLSERVER`), the launchd label on macOS, the
systemd unit on Linux.

## Remote commands

With **Allow remote commands** on, the machine's page and the Machines bulk bar
offer:

| Command | What it does |
|---|---|
| Upgrade RustDesk | Installs the official RustDesk release you pick. The agent builds the GitHub download URL itself and checks the sha256 the console sends before anything runs. Windows uses the MSI or the EXE to match how RustDesk was installed; macOS swaps the app and restarts its service; Linux uses the deb or rpm. |
| Install system updates | Windows Update, `softwareupdate`, or apt/dnf/yum/zypper. Can reboot afterwards if an update needs it. It can take an hour or more, and on Apple silicon Macs, macOS updates may need someone to sign in. |
| Reboot | Now, or in 5, 15 or 60 minutes, with an optional message to signed-in users. |

The agent runs only these built-in commands. It never runs scripts or a shell.
Commands run one at a time in the background, so reports keep coming, and each
result shows in the machine's command history and the console log.

## Agent updates

With **Update agents automatically** on, older agents update themselves to the
version this console ships. You can also update one from its page. Every
update is checked against an Ed25519 signature and its sha256, then makes one
test report before it replaces the running agent. If the new version can't
report within 10 minutes of starting, the agent puts the old one back, reports
the failure, and skips that version for 24 hours.

## Permissions

Two role permissions control it (see
[Roles and delegated administration](Roles-and-Delegated-Administration)):

- **Monitoring**: *View* shows the dashboard and agent details; *Manage* adds
  enrollment tokens, Add agent, and disabling, linking and deleting agents.
- **Remote commands**: *View* shows a machine's command history; *Manage*
  queues upgrades, updates and reboots, when Settings allows remote commands.

Which agents someone sees follows their device-group access, the same as
devices.

## Checking and removing an agent

| OS | Status | Remove |
|---|---|---|
| Windows (PowerShell as Administrator) | `& 'C:\Program Files\CortenDesk Agent\cortendesk-agent.exe' status` | `& 'C:\Program Files\CortenDesk Agent\cortendesk-agent.exe' uninstall` |
| macOS | `sudo '/Library/CortenDesk Agent/cortendesk-agent' status` | `sudo '/Library/CortenDesk Agent/cortendesk-agent' uninstall` |
| Linux | `sudo cortendesk-agent status` | `sudo cortendesk-agent uninstall` |

Logs: `C:\ProgramData\CortenDesk Agent\agent.log` on Windows,
`/Library/Logs/CortenDesk Agent/agent.log` on macOS, journald on Linux
(`journalctl -u cortendesk-agent`).

## Reporting problems

Open an [issue](https://github.com/marcpope/cortendesk/issues) with
"2.0 beta" in the title. Include the OS and, for agent problems, the agent log.
Most useful right now: Linux with dnf, yum or zypper, OS updates and reboot on
macOS, machines behind a proxy, and consoles with a private CA.
