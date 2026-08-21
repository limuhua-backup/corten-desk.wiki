# Devices and device groups

Every machine running a RustDesk client that points at CortenDesk as its **API
Server** appears here. Devices register themselves — you do not add them by hand,
though you can pre-register one before it ever connects.

<img src="images/devices-list.jpg" alt="CortenDesk Devices screen listing a fleet with online status, device group, owner, client version and last-seen time, with toolbar links for choosing columns and exporting to CSV" width="100%">

## How a device appears

The client sends a heartbeat to CortenDesk roughly every 15 seconds, and a
`sysinfo` payload with its hostname, platform and version. A device CortenDesk
has never seen is created on its first heartbeat.

If nothing shows up, the client's API Server is not set or cannot reach the
console. See [Troubleshooting](Troubleshooting).

## Presence

A device counts as **online** when its last heartbeat is inside the online
window — `online_window`, **60 seconds** by default, in **Settings → Server**.
Raise it if you have flaky links and devices flicker between states.

The summary chips above the list are filters — click **Online** or **Offline**
to narrow the list, **Devices** to clear it. The active one is outlined. A
**Pending** chip appears when the approval gate is holding something. *Since
1.8.0; before that the chips were display-only.*

The status dropdown in the toolbar does the same thing, and the recycle bin has
its own link above the table.

## Choosing columns

*Since 1.1.0.*

<img src="images/devices-columns.jpg" alt="Column picker open above the device table, with IP, CPU and Memory columns added and their values showing" width="100%">

The table opens with ID, Device, Alias, Group, Owner, Version, Last Seen and
Status. **Columns** (above the table) adds more: **OS**, **User**, **IP**,
**CPU**, **Memory**, **UUID** and **First Seen**, or removes ones you don't
need. ID, Status and the action links are always present.

Click a column heading to sort, again to reverse; blanks sort last, and the
choice is saved to your account. *Since 1.6.0.* The Device cell's small print
only shows what has no column of its own on screen — enable OS and User and it
is just the hostname. *Since 1.8.0.*

The selection is saved to your account, so it survives signing out and follows
you between browsers. **Defaults** puts the original set back. The Owner column
is admin-only. On phones the card list keeps its fixed layout regardless.

CPU, memory and the rest arrive from the client's `sysinfo` report, so a
freshly pre-registered device shows them empty until it first connects.

## Exporting to CSV

*Since 1.1.0.*

**Export CSV** downloads the list as a spreadsheet — exactly the current view,
so the search box, the status/group/owner filters and your own device
visibility all apply. A non-administrator exports only the devices they can
see, and every export is recorded in the console audit log.

The first fifteen columns match the device export of `lejianwen/rustdesk-api`
byte for byte:

```
row_id, id, cpu, hostname, memory, os, username, uuid, version,
last_online_time, last_online_ip, group_id, alias, created_at, updated_at
```

so tooling built against that format keeps working unchanged. CortenDesk
appends `group_name`, `owner`, `status` and `note` after them.

For scripted, repeated pulls prefer the [Automation API](Automation-API) —
device payloads carry the same inventory as JSON.

## Bulk actions

*Since 1.1.0.*

<img src="images/devices-bulk-actions.jpg" alt="Three devices selected with the bulk actions bar showing Add to Address Book and Delete" width="100%">

Tick the checkbox on a row — or the header checkbox for the whole page — and a
bulk bar appears with two actions:

- **Add to Address Book…** opens a picker listing your personal book plus any
  shared book you can add entries to (read/write or better under its
  [share rules](Address-Books)). Each new entry carries the device's alias,
  hostname, platform and user; devices already in the chosen book are skipped,
  and the result tells you how many of each.

  <img src="images/devices-add-to-book.jpg" alt="Popup asking which address book to add the three selected devices to" width="100%">

- **Delete** moves the selection to the recycle bin — one confirmation for the
  batch, restorable as ever.

Selection is deliberately scoped to the page you are looking at: it clears
whenever you change filters, search or pages, so a bulk delete can never touch
rows that are not in front of you. It composes with the filters — filter to a
group, select the page, add it to a book.

## The device detail page

*Since 1.8.0.*

<img src="images/device-detail.jpg" alt="Device detail page showing hardware facts, note, address book membership and recent connections for one device" width="100%">

Click a device's name (or the eye icon on its row) for the full picture: OS,
CPU, memory, client version and user, last and first IP, UUID, first and last
seen, group, owner and strategy. The note is editable in place. Below that:
which address books carry the device, and its recent connections, file
transfers and alarms, each linking into the full log filtered to this device.

The activity sections follow the audit permission, like the log screens they
excerpt. **Registered from** is the address the device first appeared from —
captured once and never rewritten, unlike the IP column, which tracks the
current address. Devices that registered before 1.8.0 show it blank.

## Editing a device

Open a device to set:

| Field | Notes |
|---|---|
| **Alias** | A friendly name. Shown instead of the hostname throughout the console. |
| **Device group** | The "folder" it belongs to. Drives access — see below. |
| **Assigned user** | The owner. A non-admin sees their own devices. |
| **Strategy** | A [device policy](Strategies-(Device-Policies)) pinned to this device. |
| **Note** | Free text. |

The RustDesk ID itself is only editable when pre-registering.

Clicking a device ID opens `rustdesk://<id>`, which hands off to the installed
desktop client. The web client is launched from the same row.

## Device groups

Device groups are folders **and** the unit of access control. A device belongs to
at most one group.

<img src="images/device-groups.jpg" alt="Groups screen showing device groups, each acting as a folder with a device count" width="100%">

Access is granted two ways:

- directly to a **user**, or
- to a **user group**, which grants it to every member

An administrator always sees everything. A non-administrator sees their own
assigned devices plus any device group granted to them or to a user group they
belong to. This scoping applies to the console **and** to the RustDesk client
API, so a user's client only ever receives devices they are entitled to.

Read [Users and access scoping](Users-and-Access-Scoping) before designing your
group layout — the two features only make sense together.

## Pre-registration

Create a device before it exists by entering its RustDesk ID. Set the alias,
group, owner and strategy up front. When the real client first heartbeats with
that ID it adopts the record instead of creating a new one.

Useful when you image machines and want them landing in the right folder with the
right policy from their first connection.

## The approval gate

**Settings → Security → require device approval**, off by default.

With it on, a device that registers for the first time is created with status
`pending` instead of `active`. Pending devices are held in a separate tab and do
not appear in the normal list until an administrator approves them. Rejecting one
removes it.

Turn this on when you do not want an unknown machine appearing in the fleet just
because someone pointed a client at your server. Devices already approved are
unaffected when you toggle it.

## Recycle bin

Deleting a device is a soft delete. It moves to the recycle bin, where it can be
**restored** or **permanently deleted**.

A recycled device stays invisible to the console and its heartbeats are
deliberately ignored — the client keeps running and keeps trying, but presence is
not recorded and nothing is created. That is what stops a deleted machine
reappearing on its own 15 seconds later. Restore it and presence resumes.

## Related

- [Users and access scoping](Users-and-Access-Scoping)
- [Strategies (device policies)](Strategies-(Device-Policies))
- [Automation API](Automation-API) — create, assign, enable and disable devices
  from scripts, including the client's `--assign` flag
