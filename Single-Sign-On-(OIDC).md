# Single Sign-On (OIDC)

Sign in with Keycloak, Authentik, Entra ID, Okta, Google Workspace, or anything
else that speaks OpenID Connect. Covers both the **web console** and the
**RustDesk client itself** — the client needs no modification or custom build.

Step-by-step setup for Entra ID, Keycloak, Google Workspace and Authentik:
[SSO provider examples](SSO-Provider-Examples).

## Setup

**Settings → SSO.**

1. Register two redirect URIs with your provider: the callback URL shown at the
   top of the page (`https://<console>/login/oidc/callback`, for console sign-in)
   and `https://<console>/login/oidc/client-callback` (for sign-in from the
   RustDesk client). With **Sign out of the provider too**, also allow
   `https://<console>/login` as a post-logout redirect.
2. **Provider URL** — the issuer, e.g. `https://idp.example.com/realms/main`.
   `/.well-known/openid-configuration` is appended for you, or paste the full
   discovery URL.
3. **Client ID** and **Client Secret** from the confidential client you created
   at the provider. The secret is encrypted at rest; leaving the field blank on
   a later save keeps the stored one.
4. **Test Connection** proves the console can reach the provider and read its
   signing keys before you switch anything on.
5. Turn on **Enable single sign-on**.

A "Sign in with SSO" button appears on the login page. The label is yours to set.

## Who gets an account

**New users** decides what happens when someone authenticates successfully but
matches no console account:

| Policy | Result |
|---|---|
| Deny | Only existing accounts may sign in |
| Pending | Account is created, but an administrator must approve it |
| Active | Account is created and signed in immediately |

Pending accounts show as **Awaiting approval** under **Users**, with an
**Approve** action and a status filter to find them. *Since 1.16.0;* before
that, nothing in the console could approve them.

You can also set a default group for new accounts and an **allowed email
domains** list. Leave the domain list empty to accept any domain the provider
authenticates.

**Make new SSO users administrators** exists but leave it off unless every
account your provider authenticates should administer this console.

## How accounts are matched

Identity is keyed on the provider's issuer and subject, not the email address —
`sub` is the only claim guaranteed stable and unique, while addresses get
reassigned between people.

An email is used only to link an existing local account on first sign-in. After
that the account is pinned to the provider identity and the address no longer
decides anything.

The provider's `email_verified` claim is ignored by default (*since 0.9.2*).
Entra ID never sends it and Authentik sends `false` for everyone, so refusing on
it locked those providers out entirely. Turn on **Require the provider to assert
email verification** only when your provider lets users choose their own
address; then an unverified or unstated address is refused for linking and for
new accounts.

Linking an existing account does **not** remove its password. That account keeps
both ways in. Only accounts created by the provider are password-less.

## Requiring SSO

**Disable password sign-in** hides the username and password form so SSO is the
only way in. The RustDesk client is covered too: it refuses a username and
password and offers only **Continue with SSO**. *Since 1.14.0; before that the
client still accepted passwords.*

It takes effect only while SSO is enabled **and configured** — meaning the
discovery URL, client ID and client secret are all present. Switch SSO off, or
clear any of those, and the password form returns by itself.

Be clear about the limit of that: it is a check on the stored configuration, not
on the provider. A provider that is **down, unreachable or rejecting requests
while its settings remain filled in does not bring password sign-in back**. For
that case, use the environment override below.

If you need to force it off from the shell:

```
CORTENDESK_OIDC_DISABLED=true
```

in `.env`. That overrides the database setting and cannot be undone from the web
interface.

## Signing out of the provider

**Sign out of the provider too** ends the session at the identity provider on
logout, not just the console session. If the provider is unreachable, logging
out of the console still works.

## SSO in the RustDesk client

Once SSO is enabled, the stock RustDesk client shows a **"Continue with …"**
button in its login dialog. Nothing is installed or patched on the client — it
asks this console what sign-in options to offer, and the console answers.

The button's wording comes from your login-page label, with the leading verb
stripped: set "Sign in with Keycloak" and the client reads "Continue with
Keycloak".

Requirements:

- The device must point at this console as its **API Server**
  (client Settings → Network → API Server), which is normally already the case.
- The user completes the login in their system browser, then returns to the app.

The client's address book and device list are then scoped to that user exactly
as a password login would be.

## Two-factor authentication

SSO sessions are exempt from the console's own 2FA enforcement. The identity
provider performed the authentication, including whatever second factor it
requires, so the console does not ask again.

## Reaching the provider on a different address

If the console reaches your provider over an internal address while your users'
browsers use a public one — container networks, split DNS — set **Browser-facing
provider URL** under Advanced to the browser's origin: scheme, host and port,
no path (`https://idp.example.com`). Only the URLs the browser is sent to are
rewritten; token and key requests keep using the address the console can reach.
The provider must declare the same issuer on both addresses.

Most deployments do not need this.

## Troubleshooting

**No SSO button on the login page.** SSO is not enabled, or one of provider URL,
client ID or client secret is missing.

**No button in the RustDesk client.** The device is not pointing at this console
as its API server. Check client Settings → Network → API Server.

**"The ID token was issued by an unexpected issuer."** The issuer your provider
declares does not match what it returns in tokens. Use Test Connection to see
the issuer the console reads. On Entra ID this means the Provider URL uses
`common` or `organizations`; use your tenant ID. Test Connection passes for
those, so it cannot catch this.

**The provider rejects the redirect URI when signing in from the RustDesk
client.** Register `https://<console>/login/oidc/client-callback` too, not only
the callback shown in Settings.

**"Your account is waiting for administrator approval."** The new-user policy is
**Pending**. Approve the account under **Users** (status **Awaiting
approval**). *Since 1.16.0; before that, nothing in the console could approve it.*

**"Your identity provider has not verified this email address."** Only with
**Require the provider to assert email verification** on. Mark the address
verified at the provider, turn the option off, or have an administrator create
the account first.

**Sign-in stops working after months of use.** The client secret expired at the
provider. Create a new one and paste it into Settings → SSO.

**Sign-in fails and you cannot get in at all.** Set `CORTENDESK_OIDC_DISABLED=true`
in `.env` and restart. Password sign-in returns immediately.
