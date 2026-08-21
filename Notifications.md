# Notifications

*Since 1.7.0.*

Fleet and security events delivered to Slack, Telegram, Discord, ntfy, email
and the rest — anything [Apprise](https://github.com/caronc/apprise-api)
supports — from **Settings → Notifications**.

<img src="images/settings-notifications.jpg" alt="Notifications settings with the Apprise endpoint, delivery mode, cooldown and per-event switches" width="100%">

## Setup

Run an Apprise API instance (the `caronc/apprise` Docker image is one
container), point **Apprise API endpoint** at it, and choose a delivery mode:

- **Saved configuration key** — destinations live in Apprise, CortenDesk sends
  to a named config.
- **Apprise URLs** — paste destination URLs straight into CortenDesk.

Either way the endpoint and credentials are encrypted at rest and never shown
again after saving. **Send test** delivers a real message.

## Events

Per-event switches: device pending approval, device offline, device recovered,
failed console sign-in, security alarm, repeated remote connection failure.
Device events can be scoped to chosen groups or devices.

The **cooldown** (default 15 minutes) is per event and subject — a flapping
device cannot flood a channel, and one noisy device cannot silence another's
alarm.

## Delivery history

Recent deliveries show under the settings, with transport URLs and credentials
redacted. History is pruned with the audit logs.

What this is not: invitations, password resets and sign-in codes stay on
[email](Email-and-Invitations) — each is addressed to one person and has to
reach only that person.

## Related

- [Email, invitations and password reset](Email-and-Invitations)
- [Settings reference](Settings-Reference)
