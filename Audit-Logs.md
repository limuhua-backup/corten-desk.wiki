# Audit logs

Five log screens, under **Logs**. All of them filter and export to CSV.

<img src="images/logs-connections.jpg" alt="Connection Log listing remote sessions with the controlled device, operator, type, IP address and duration" width="100%">

| Screen | What it records | Source |
|---|---|---|
| **Connections** | Remote sessions: who connected to which device, when, when it closed, how it connected, and the session note | Reported by the RustDesk client and the server |
| **File transfers** | Files sent and received during sessions | Reported by the RustDesk client |
| **Alarms** | Security events — see below | Client and console |
| **Logins** | Console sign-ins, successful and failed | Console |
| **Console audit** | Administrative actions taken in the console | Console |

Connections, File Transfers and Alarms are visible with **View** on the Logs
role area. Logins and Console audit require **Manage** — they are the record of
administrator activity, so they are held one level higher. See
[Roles](Roles-and-Delegated-Administration).

CSV exports put an apostrophe in front of any value that starts with `=`, `+`,
`-`, `@`, a tab or a carriage return, so a spreadsheet shows it as text instead
of running it as a formula. Device names, file paths and notes come from remote
clients and could otherwise carry one. *Since 1.10.0.*

## Session notes

*Since 1.10.0.*

A RustDesk client can ask for a note when a session ends. Turn on **Ask for
note at end of connection** in the client's **Settings → General**. The client
only asks while it is signed in to the console. A note typed with the **Note**
button during a remote-control session is stored too.

Notes show in the Note column of the connection log with the console user who
wrote them, under the session on the device page, in the CSV export (`Note`,
`Note By`) and in the [Automation API](Automation-API#audit-payloads). The
search box matches note text.

## Files copied through the clipboard

*Since 1.11.0.*

<img src="images/logs-file-transfers.jpg" alt="File Transfer Log with three clipboard rows showing a Clipboard badge and the file names in place of a path, above ordinary transfers with full paths" width="100%">

The RustDesk client logs files copied and pasted between machines with an
empty path. The log shows their names instead, with a **Clipboard** badge, and
search matches the names. The client names up to the 10 largest files of a
job; the Files column has the full count. The CSV export adds a `File names`
column.

## Alarms

Alarms come from two places. The RustDesk client reports its own security events,
and the console raises its own for sign-in abuse.

<img src="images/logs-alarms.jpg" alt="Alarm Log showing console brute force and password spraying events alongside client-reported alarms, each with severity and details" width="100%">

Reported by clients:

- IP whitelist block
- Many failed attempts (>30)
- Rapid access attempts
- IPv6 prefix attempts exceeded
- Terminal login backoff
- Terminal login concurrency
- Session scope violation
- ID whitelist block: RustDesk 1.5.0 and later, when the controlled device's ID
  whitelist refuses the device connecting to it. *Since 1.11.0; before that it
  showed as "Type 10".*

Raised by the console:

- **Console brute force** — repeated failed sign-ins against one account
- **Console password spraying** — repeated failed sign-ins from one address
  across accounts

The console's sign-in limiter is per-account *and* per-address, so an attacker
spreading attempts across many usernames still trips the address limit. Both
raise an alarm, and both are rate-limited so a sustained attack does not flood
the log with thousands of identical rows.

## How each session connected

*Since 1.19.0, with CortenDesk Server 1.3.0.* The Connections log has a
**Path** column and filter, the device page shows it on each recent
connection, and the dashboard shows the split under the connections chart.

| Path | Meaning |
|---|---|
| **Relay** | The session ran through the relay. Hover it for the amount it carried. |
| **Direct** | Peer to peer, set up by a punch hole. |
| **Direct / WebRTC** | Peer to peer: direct TCP/UDP or WebRTC. See below. |
| **LAN** | Both on the same network, connected over local addresses. |
| — | Not reported. See below. |

**Relay** comes from the relay itself: it reports every session it carries
to the console, so it works with any client version. RustDesk 1.5 clients
race several connection attempts and keep whichever connects first; a relay
attempt that loses that race is not counted.

The other paths come from the ID server. It tags each request it sends a
device, and RustDesk 1.5 devices send the tag back with their connection
record. Older clients don't, so their direct sessions show —.

What the server can't know:

- **TCP or WebRTC.** When the controlling client offers WebRTC, the server
  passes on both and only the controlling client sees which one won. These
  show as **Direct / WebRTC**. The client's Quality Monitor shows the
  transport during a session.
- **WebRTC through a TURN server.** That relay is the TURN server's, not this
  server's, so it also shows as **Direct / WebRTC**.
- **Direct IP access.** No server is involved, so nothing is reported.
- **A relay that is not the bundled one.** With your own `hbbr` from upstream,
  only the ID server's tag is there: a session it set up as a relay shows
  **Relay**, a punch hole that fell back to relay shows **Direct**.

The CSV export has **Path** and **Relayed Bytes** columns.

## Active sessions

Connections that are still open appear on the dashboard, where an administrator
can end one. See [Dashboard and active sessions](Dashboard-and-Active-Sessions).

## Duplicate records from RustDesk 1.5.0

RustDesk 1.5.0 clients post an audit record again unless the server's answer
is empty. Up to 1.10.1 CortenDesk answered `{}`, so every connection, file
transfer and alarm from a 1.5.0 client was stored three times. The extra
connection rows stayed on the dashboard as active sessions that never ended.

1.11.0 answers the way the client expects and ignores a repeated record. To
remove the copies stored before you upgraded, run
[`cortendesk:dedupe-audits`](Command-Line-Reference#remove-duplicate-audit-records).

## Streaming to a log shipper

*Since 1.19.0.* With `CORTENDESK_AUDIT_LOG=true`, every audit record is also
written as one JSON line to the container log, so Loki, Elastic, Graylog or a
SIEM that already collects container output gets it without polling the API.
The database stays the record of truth.

```json
{"cortendesk_audit":1,"ts":"2026-11-04T09:12:03.000000Z","source":"connection","event":"connection.authorized","id":812,"device":"123456789","from_peer":"web-3","from_name":"Alice","conn_type":0,"conn_id":7,"session_id":"42","path":"punch","transport":"direct","ip":"192.0.2.20"}
```

- Every line starts with `{"cortendesk_audit":1,`, so a shipper can tell it
  from nginx, php-fpm and `hbbs` output. Lines are at most 8000 bytes and never
  split.
- `source` is `console`, `login`, `connection`, `file_transfer`, `alarm` or
  `api_token` (each admin-API call, and each refusal with its HTTP status).
  `ts` is when the event happened, in UTC.
- Left out: passwords, hashes, tokens, device uuids, session notes, and on a
  failed sign-in a typed name that matches no account (`unknown_user: true`
  instead).
- `transport` on a connection line is best-effort: the relay link is made
  later, when the relay reports the session. The connection log has the final
  answer.
- `CORTENDESK_AUDIT_LOG_STREAM` sends the lines to a file instead of the
  container log.

Based on a contribution by @alee-ibrahim.

## Retention

**Settings → Maintenance → log retention days.** Default **365**. Set it to
**0 to keep everything forever**.

Retention covers all five logs. Pruning runs nightly on a schedule and deletes in
chunks so it does not lock the tables on a large install. There is also a **Prune
now** button in Settings, which reports how many rows it removed.

The nightly job needs the scheduler running:

- **Docker** — already running inside the container, nothing to do.
- **Manual install** — you must add the cron entry, or nothing is ever pruned.
  See [Install on a VM](Install-on-a-VM).

## Related

- [Settings reference](Settings-Reference)
- [Roles and delegated administration](Roles-and-Delegated-Administration)
- [Command-line reference](Command-Line-Reference)
