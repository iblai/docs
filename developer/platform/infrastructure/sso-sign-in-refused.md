# SSO Sign-In Refused After an Email Change

## Purpose

This runbook is for support and platform operators. It covers a learner who
signs in through an SSO provider configured in the Data Manager (DM) and is
refused with:

```
Unable to sign in with this account. Please contact support.
```

(HTTP 403 from the SSO callback.)

The most common cause is that the learner's email changed at their identity
provider (IdP) after their first SSO sign-in.

**Operator** (needs DM Django admin and DM logs)

---

## How SSO matches a learner

- On the first SSO sign-in, the DM matches the learner by email and records an
  **SSO identity link**: the provider, the learner's IdP user id (`uid`), and
  the DM account it resolved to.
- Every later sign-in with that IdP user id goes to the linked account only.
- If the IdP now sends a different email than the linked account has, the
  sign-in is refused. The DM does not move the learner to another account on
  its own.

The same message is also shown when:

- no account exists for the email and new-user registration is turned off for
  the instance, or
- the email matches more than one account.

## Step 1: Confirm the cause

Search the DM web container logs for the learner's sign-in time:

```bash
docker logs --since 24h <dm web container> 2>&1 | grep "SSO login refused"
```

| Log line | Cause |
|----------|-------|
| `provider <p> uid <uid> is linked to user <id> but the IdP sent a different email` | Email changed at the IdP (this runbook) |
| `no account for this email and new user registration is disabled` | No account; create one or enable registration |
| `duplicate local EdxUser rows for <email>` | Duplicate accounts; merge or remove the duplicate first |

## Step 2: Verify with the customer

Before changing anything, confirm with the customer's IT or admin contact
that:

- the IdP account (the `uid` in the log) still belongs to the **same person**
  as the linked DM account, and
- the email change is expected.

If the IdP account now belongs to a **different person** (for example an
account or username that was reassigned), do not give them the old account.
Go to Step 3, option B, so they get their own account.

## Step 3: Fix it

### Option A: same person, keep their existing account (preferred)

Change the email on the learner's existing account to the new email, using
your normal account email change process. Once the account email matches what
the IdP sends, the next sign-in succeeds with the existing link, and the
learner keeps their history.

### Option B: remove the identity link

1. Open the DM Django admin: **SSO > SSO identity links**.
2. Search by the `uid` from the log, or by the learner's current account
   email or username.
3. Check the **Provider** column matches, then delete that one row.

On the next sign-in the DM matches the learner by the new email again:

- an existing account with that email is used and linked, or
- a new account is created, if registration is enabled, or
- the sign-in is refused, if registration is disabled. Create the account
  first.

Deleting the link does not delete or change the learner's account.

## Reference

- DM app: `ibl-dm-sso-app` (`ibl_dm_sso`), model `SsoIdentityLink`
- For SSO providers configured on the learning platform itself (Open edX),
  see [edX SSO Setup](edx-sso-setup.md).
