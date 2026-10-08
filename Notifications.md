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

## Retries

*Since 1.11.0.*

A send that looks like a temporary failure is tried again: a timeout, a
connection error, or HTTP 429, 424 or 5xx from Apprise. The Apprise API answers
424 when it reached Apprise but a destination such as Slack failed. Other HTTP
errors mean the request or the configuration is wrong and are not retried.

- Three attempts in all: the first send, another about a minute later, and a
  last one about five minutes after that. The scheduler runs them, so a manual
  install needs its cron entry.
- Nothing older than 30 minutes is retried.
- A retry is dropped when a newer event replaces it, and shows as
  **superseded**. An offline alert is never sent once the device is back.
- A retry is also dropped when its event has been switched off, or the device
  is snoozed under **Presence alert maintenance**.
- **Send test** is not retried.

Apprise answers only after it has posted to the destination, so a slow Slack or
mail hop makes Apprise slow. Sends the scheduler makes (offline and recovery
alerts found by the per-minute check, and every retry) wait up to 15 seconds.
Set `CORTENDESK_NOTIFY_TIMEOUT` (1 to 60 seconds) to change that. Sends made
while the console handles a request, such as a failed sign-in or a security
alarm, wait 3 seconds so a slow Apprise cannot hold up the web server.

## Delivery history

<img src="images/notifications-deliveries.jpg" alt="Recent deliveries list with one notification retrying on attempt 1 of 3, one failed after 3 attempts, one superseded and several sent" width="100%">

Recent deliveries show under the settings, with transport URLs and credentials
redacted. The device page lists the ones about that device. A delivery waiting
for another attempt is marked **retrying**, with the attempt number and when
the next one is due. History is pruned with the audit logs.

What this is not: invitations, password resets and sign-in codes stay on
[email](Email-and-Invitations) — each is addressed to one person and has to
reach only that person.

## Related

- [Email, invitations and password reset](Email-and-Invitations)
- [Settings reference](Settings-Reference)
