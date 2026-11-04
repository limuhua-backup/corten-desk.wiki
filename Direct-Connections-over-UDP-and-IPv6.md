# Direct connections over UDP and IPv6

*Since 1.20.0 (CortenDesk Server 1.4.0).* RustDesk 1.5 can connect two devices
directly with a UDP hole punch, or straight over IPv6 when both ends have public
IPv6. Either way the session goes device to device instead of through the relay.
The ID server only sets it up. It never sees session traffic.

These sit next to the TCP hole punch and [WebRTC](WebRTC-Connections). When none
of them connects, the session uses the relay, as before.

## Turning it on

1. **Upgrade** to CortenDesk 1.20.0, or to CortenDesk Server 1.4.0 if you run
   `hbbs` yourself.
2. **Open UDP 21116** on the server's firewall and publish it from the container
   (`-p 21116:21116/udp`). Devices already need it to come online, so most
   servers have it.
3. **On the device you connect from**, open **Settings → Network** and tick
   **Enable UDP hole punching** and/or **Enable IPv6 P2P connection**. Both are
   off by default with a self-hosted server. The device you connect to needs
   nothing. [Strategies](Strategies-(Device-Policies)) can't push these: they
   leave network settings alone.

Both sides need RustDesk 1.5.0 or newer. With an older client on either end the
server answers the way it always has.

## Server settings

| Variable | Default | What it does |
|---|---|---|
| `UDP_PUNCH` | `Y` | `N` turns UDP hole punching off. The server then sends no UDP reply for it at all. |
| `IPV6_PUNCH` | `Y` | `N` stops passing IPv6 addresses between devices. |

The startup log shows both: `UDP_PUNCH=Y, IPV6_PUNCH=Y`. Set them on the
CortenDesk container, or on `hbbs` if you run it yourself.

## What the server does

- It answers the connecting device's UDP NAT test with its public port, so the
  device knows what to tell the other side. That answer is a few bytes, and it
  is rate-limited per address and overall.
- It passes that port, and the device's public IPv6 address, to the device being
  connected to, only for a 1.5 client that didn't ask for the relay and only
  when nothing forces the relay (WebSocket on either end, `always-use-relay`).
- The other device answers over UDP. The server accepts that answer only for a
  request it just passed on, from the address that device registered from, and
  only once. It sends the result to the connecting device over its TCP
  connection, never as UDP.
- A device found running an older client is remembered for 7 days and gets the
  plain TCP punch.

So the server never sends UDP to an address it has no request for, and a forged
packet can't redirect a session.

## Checking that it is used

Set `CORTENDESK_LOG_LEVEL=debug` and connect. The ID server logs, in order:

```
Punch hole "123456789" ... request from 203.0.113.20:51234
Punch route 203.0.113.20:51234 -> 123456789: udp true, ipv6 false
UDP punch hole response to 203.0.113.20:51234 from 198.51.100.7:40112
```

The third line means the UDP punch got through the server. For IPv6 you see
`IPv6 address of 123456789 back to ...` instead.

On the connecting device, the RustDesk log (macOS:
`~/Library/Logs/RustDesk/`, Windows: `%APPDATA%\RustDesk\log\`) shows
`UDP NAT test ... success=true` and then `Hole Punched <id>`.

The session is direct when `hbbr` logs no `got paired` for it and the console's
connection log shows no relay session.

## When it falls back

- **No `UDP punch hole response` line.** The other device's UDP answer didn't
  reach the server: UDP 21116 is blocked, or that device sends UDP from a
  different address than it registered from (multi-WAN). The session uses the
  relay after a few seconds.
- **`success=false` or `port=0` on the connecting device.** The NAT test got no
  answer: UDP blocked, or the rate limit.
- **It connects, but `hbbr` logs `got paired`.** The punch failed, usually
  because one side is behind symmetric NAT (mobile data, phone hotspots). The
  relay took over. That is expected. [WebRTC](WebRTC-Connections) with a TURN
  server is the better bet on those networks.
- **Tailscale or another VPN on either machine** changes which addresses the
  devices see. Turn it off when testing.

To switch it off: `UDP_PUNCH=N` and/or `IPV6_PUNCH=N`, then restart.

## Related

- [WebRTC connections](WebRTC-Connections)
- [Audit logs](Audit-Logs) — how each session connected
- [RustDesk server in Docker](RustDesk-Server-in-Docker) — ports
