# Community tools

Tools built by people who use CortenDesk. They are not part of CortenDesk and
are maintained by their authors: report problems with them on their own
project pages.

Built something that works with CortenDesk? Post it in
[Show and tell](https://github.com/marcpope/cortendesk/discussions/categories/show-and-tell).

## rdterm

[rdterm](https://github.com/frankhommers/rdterm) by
[@frankhommers](https://github.com/frankhommers) opens a device's RustDesk
terminal in your own terminal app (Ghostty, iTerm, Terminal and others),
instead of a browser window. It is the same shell as the
[web client's terminal](Web-Client#terminal-from-the-device-list), over your
ID server and relay: no SSH server on the device and no open ports.

```bash
rdterm login https://console.example.com   # once; password or single sign-on
rdterm ls                                  # devices you can see
rdterm windows-box                         # by name, hostname or RustDesk ID
```

- Needs Node.js 22.13 or later on your computer, and RustDesk 1.4.1 or later
  on the device with the terminal allowed.
- It signs in like the RustDesk client and shows up as its own device
  (`you@your-mac (rdterm)`). With
  [approved devices only](Server-Access-Control) on, approve it once.
- A shell only: no file copying and no port forwarding.
- AGPL-3.0.

**Where it keeps passwords.** On macOS, your CortenDesk sign-in and device
passwords go in the keychain. On Windows and Linux they are saved to
`~/.config/rdterm/secrets.json`, a plain file readable only by your user
account. Use it on your own computer, not on a shared one.
