# Multi-Factor Authentication

> Exempt accounts, the *Set up MFA* label and the moved account actions require
> `IRIS-NG-v1.4.1`. On `IRIS-NG-v1.4.0` and earlier the button always reads
> *Reset MFA*, sits **below** the skills catalogue on the profile page, and **every**
> account is subject to enforcement — including the built-in administrator.

A second factor on top of the password, using time-based one-time passwords (TOTP).

Unlike [Single Sign-On](Single-Sign-On), MFA **is** configured in the interface:
**Settings → Server settings → Security → Enforce MFA for all users**.

---

## MFA is not LDAP

These are frequently conflated, partly because the upstream DFIR-IRIS documentation puts
them on one page.

- **LDAP is an authentication *type*** — it decides where the *password* is verified
  (a directory instead of the local database).
- **MFA is a second factor** layered on top of whichever type you use.

They compose rather than compete. When LDAP is the authentication type, MFA enrolment
confirms the user's identity by validating their password against the directory. Local
accounts and LDAP accounts can both carry TOTP.

The one exception is OIDC — see [SSO logins bypass MFA](#sso-logins-bypass-mfa).

## Which authenticator apps work

Any standard TOTP app. The implementation is **TOTP (RFC 6238)** with the universally
supported parameter set — **SHA-1, 6 digits, 30-second period**:

- Microsoft Authenticator
- Google Authenticator
- Authy, 1Password, Bitwarden, KeePassXC, Aegis, and others

Enrolment shows a QR code encoding a standard `otpauth://totp/...` URI, plus the secret
in text form for apps where you would rather type it in. The URI's label is the account's e-mail address; since
`IRIS-NG-v2.49.1` (pyotp 2.12.5) a `/` in it is written `%2F`, so only an address holding `/` reads differently
there. The codes are the same.

---

## Enabling it

Tick **Enforce MFA for all users** under **Settings → Server settings → Security**, then
*Save changes*.

That checkbox is the entire administrative surface, and it applies immediately — no
restart. There is nothing else to configure because TOTP exposes no server-side
parameters here; enrolment is per user and happens at their next login.

It is all-or-nothing: there is no per-user or per-role MFA requirement.

### What a user sees on first login after enforcement

1. They sign in with their password as usual.
2. They are redirected to MFA setup and shown a QR code.
3. They scan it, then enter a current 6-digit code **and their password** to confirm.
4. They are asked for a code again straight away. The code that confirmed the setup does not work a second time
   (since `IRIS-NG-v2.16.0`), so they enter the next one their app shows.
5. Every later login asks for a code after the password.

### The QR code is one click further in

The profile page does **not** show the QR code inline. It shows a button — labelled
**Set up MFA** before you have enrolled, **Reset MFA** afterwards — which links to
`/auth/mfa-setup`, and that page renders the QR code.

The controls are gated on enforcement being on:

- on each user's own profile page, next to *Change password*
- per user under **Settings → Access control → Users**, for administrators

Because they are hidden while enforcement is off, the interface can look as though it
has no MFA support at all before the box is ticked. Nothing is missing — the controls
appear once you save.

## Codes are limited, used once, and an authenticator is replaced only when signed in

Since `IRIS-NG-v2.16.0`:

- **Ten wrong codes lock the second factor for 15 minutes.** Every code entered on the setup
  and verification pages counts against the **account**, not the browser: signing in again
  does not reset the count. The page says *Too many failed attempts. Try again in 15 minutes.*
  (the minutes left). A correct code clears the count, and an administrator's *Reset MFA*
  clears the count and the lock.
- **A code works once.** A code that has been accepted - the one that confirmed a setup
  included - is refused afterwards with *Invalid or already used token. Please try again.*
  Wait for the next code (30 seconds at most).
- **An enrolled account replaces its authenticator only from a signed-in session.** Right
  after the password, before the code, `/auth/mfa-setup` sends the user back to the code
  prompt: the password alone cannot enrol a new authenticator over the user's own. To move to a
  new phone, sign in with a code and use *Reset MFA* on the profile page; a user who has lost
  the old one needs an administrator's *Reset MFA* (below).

The lock is per account, so someone who knows a user's password can lock that user's second
factor for 15 minutes by entering wrong codes. *Reset MFA*, or the unlock command under
[There are no recovery codes](#there-are-no-recovery-codes), lifts it.

### A stored secret IRIS no longer accepts

The library behind the codes (pyotp, since `IRIS-NG-v2.16.0`) refuses a secret shorter than
80 bits (112 bits from `IRIS-NG-v2.16.0` to `IRIS-NG-v2.44.3`) or one that is not valid Base32. IRIS
has always generated 160-bit secrets, so this only concerns a secret written some other way. Such an account can never pass the second
factor: its verification page says *Your MFA setup can no longer be used. Ask an
administrator to reset your MFA* and counts no attempt. An administrator's *Reset MFA*
(**Settings → Access control → Users** → the user) clears it, and the user sets up a new
authenticator at the next sign-in. Since `IRIS-NG-v2.16.1` the message names that path; in
2.16.0 it named one that does not exist.

## Exempt accounts

Two kinds of account are never prompted for a second factor, even with enforcement on.
Their MFA control is shown **disabled with the reason in its tooltip** rather than
hidden, and `/auth/mfa-setup` refuses them, so an exempt account cannot enrol a secret
that nothing would ever check.

| Account | Why |
|---|---|
| **The built-in administrator (user #1)** | A deliberate break-glass account, by maintainer decision. |
| **Service accounts** | They cannot log in interactively at all — `_authenticate_password` rejects them before the password is checked. They authenticate by API key, which has no MFA step. Exempting them in the UI only makes visible what was already true. |

> **Security trade-off, stated plainly.** Whoever holds the built-in administrator's
> password bypasses MFA entirely on the most privileged account in the system. That
> password becomes the whole security boundary for that account — give it a strong
> unique value and restrict who knows it. If you would rather not accept this, keep a
> second administrator account (which **is** subject to enforcement) for day-to-day
> work and reserve user #1 for recovery.

The exemption is keyed to **user #1 specifically**, not to the `server_administrator`
permission — every administrator you create later must enrol like anyone else.

### `IRIS_MFA_ENABLED` only seeds the initial value

The environment variable sets the default for that checkbox **when the settings row is
first created**, and is never read again. On an existing instance, changing it in `.env`
does nothing at all — the GUI owns the value from first boot onward.

---

## SSO logins bypass MFA

An OIDC login is exempt from the MFA check by design.

**If you use SSO, enforce MFA at your identity provider.** Ticking the IRIS checkbox
will not add a second factor for OIDC users. It still applies to local and LDAP logins.
In `oidc` mode the sign-in page offers no password form, whatever
`IRIS_AUTHENTICATION_LOCAL_FALLBACK` says, so every browser sign-in goes through the provider
(see [Single Sign-On](Single-Sign-On#keep-a-way-back-in)).

---

## There are no recovery codes

Before enforcing MFA, understand the recovery story: there is **no self-service
recovery**. A user who loses their authenticator needs an administrator to click
*Reset MFA*. An administrator who loses theirs needs another administrator — or, if
they are the only one, direct database access.

### Full lockout — disable enforcement

The restart is required, not optional: server settings are cached in the process and are
not re-read once loaded.

```bash
docker exec iriswebapp_db psql -U postgres -d iris_db \
  -c "UPDATE server_settings SET enforce_mfa = false;"
docker restart iriswebapp_app
```

### Reset a single user instead

Clears their enrolment so they re-enrol at next login, leaving enforcement on for
everyone else. Since `IRIS-NG-v2.16.0` it also clears the attempt count, the lock and the
last accepted code, as *Reset MFA* does:

```bash
docker exec iriswebapp_db psql -U postgres -d iris_db \
  -c "UPDATE \"user\" SET mfa_secrets = NULL, mfa_setup_complete = false, mfa_failed_attempts = 0, mfa_locked_until = NULL, mfa_last_timestep = NULL WHERE \"user\" = 'analyst';"
```

Prefer the *Reset MFA* button when you still have an administrator session — it does the
same thing through the application.

### Lift a lock without resetting

To let a user try again before the 15 minutes are up, keeping their authenticator
(`IRIS-NG-v2.16.0` and later):

```bash
docker exec iriswebapp_db psql -U postgres -d iris_db \
  -c "UPDATE \"user\" SET mfa_failed_attempts = 0, mfa_locked_until = NULL WHERE \"user\" = 'analyst';"
```

---

## Current limitations

Worth knowing before you roll this out widely:

| Limitation | Detail |
|---|---|
| No recovery codes | The gap most likely to cost you an account. The built-in administrator is exempt, so it doubles as the break-glass route. |
| Issuer name is fixed | Entries appear as **IRIS** in the authenticator app regardless of instance. Running more than one instance makes them hard to tell apart in the app's list. |
| No per-user or per-role policy | Enforcement is global. |
| No parameter control | Digits, period and algorithm are not configurable. |
| Not applied to OIDC | By design — enforce at the IdP instead. |
| The lock is per account | Anyone who knows a user's password can lock that user's second factor for 15 minutes with wrong codes. *Reset MFA* or the unlock command lifts it. |

---

## Troubleshooting

| Symptom | Cause |
|---|---|
| Nothing MFA-related visible in the UI | The controls are hidden until *Enforce MFA for all users* is saved. |
| No QR code on the profile page | Expected — the profile shows a *Set up MFA* / *Reset MFA* button; the QR is on the page it links to. |
| MFA button is greyed out | The account is exempt — the built-in administrator or a service account. The tooltip says which. |
| MFA prompt never appears for SSO users | Expected — OIDC logins skip MFA. Enforce it at the IdP. |
| Changing `IRIS_MFA_ENABLED` in `.env` does nothing | Correct behaviour. It seeds the setting only on first creation; use the GUI checkbox. |
| Codes are rejected as invalid | TOTP depends on clock agreement. Check time sync on both the server and the phone. Since `IRIS-NG-v2.16.0` a code also works only once: after a setup, or a second attempt within the same 30 seconds, wait for the next one. |
| *Too many failed attempts. Try again in N minutes.* | Ten wrong codes locked the account's second factor (since `IRIS-NG-v2.16.0`). Wait, or have an administrator click *Reset MFA* or run the unlock command. |
| *Your MFA setup can no longer be used.* | The stored secret is one pyotp refuses (under 80 bits - 112 before `IRIS-NG-v2.44.4` -, or not Base32). An administrator's *Reset MFA* clears it. |
| `/auth/mfa-setup` sends you back to the code prompt | The account already has MFA set up and the session has not passed the second factor yet. Sign in with a code first, then use *Reset MFA* on the profile page. |
| Enforcement toggled in the database but nothing changed | Server settings are cached in the process — restart the app container. |

Check what the application parsed at startup:

```bash
docker logs iriswebapp_app 2>&1 | grep -iE "MFA (enabled|disabled)"
```

Note this line reflects the **environment variable** read at boot, not the current
database value. After the first boot, the checkbox is the source of truth.

---

## Related pages

- [Single Sign-On](Single-Sign-On) — OIDC and LDAP configuration
- [Security](Security) — hardening checklist and review history
- [Getting Started](Getting-Started) — installation and first administrator account
