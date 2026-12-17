# Server roles for {community}

This template records which role each person holds on the server's dashboard, and what each role can see and do. Copy it, fill in the last table, and keep the filled-in copy private to {data holder}: it names people.

## What the dashboard is

The server that phones upload to has a dashboard for the people who look after the data. It shows totals, never recordings. It never shows recording text, audio or a list of speakers. The only speaker numbers on it are those of speakers who have withdrawn.

People sign in with a passkey on their phone or laptop. There are no passwords. Each person should set up a passkey on two devices, so that losing one does not lock them out. Once signed in, each person adds their second passkey from the dashboard.

Nobody can give themselves a role on the dashboard. Whoever runs the server invites each person, with their roles, from the server's command line. An invitation works once, until the end of the day after it was made (UTC), and the operator can revoke one that has not been used.

## The four roles

| Role | Can see and do |
|---|---|
| **operator** | The overview, with exact numbers. Joins phones with a QR code, makes a code for a phone to rejoin, renames and revokes phones, and sees each phone's uploads and the last day it was seen |
| **data-steward** | The overview, with exact numbers. Follows each withdrawal to the end. Keeps the register of snapshots, and marks each one destroyed. Reads the audit log |
| **privacy-officer** | The overview, with exact numbers. Withdraws a speaker by their number. Follows each withdrawal. Keeps the breach log. Reads the audit log. Publishes the language pack, which carries the consent explanation speakers hear |
| **guardian** | The overview's totals only, rounded (below), when guardian is the person's only role |

One person can hold several roles.

**Decide:** whether the operator also holds any other role. The operator runs the system but does not decide how the data is used.

## What a guardian sees

A person whose only role is guardian sees only these totals: speakers, speakers withdrawn, recordings, recordings with audio, hours, and checks. There is no breakdown by variety, by choice or by status, so nobody can work out a small group by subtracting one number from another.

- Each total is rounded to the nearest 5.
- A count from 1 to 4 shows as "fewer than 5". Zero shows as 0.
- Hours are rounded to the nearest whole hour, and hidden when the count behind them is from 1 to 4.

The other roles see exact numbers and every breakdown.

## Following a withdrawal

The Withdrawals page shows each withdrawal's progress:

- **server copies:** done once the speaker's audio is deleted, which happens at once;
- **snapshots:** each snapshot taken before the withdrawal is done once the data steward marks it destroyed;
- **backups:** done 30 days after the day of the withdrawal, when the last backup holding the speaker is deleted.

## The language pack

The server publishes one language pack, which phones download with no sign-in when they add the language (see [language-pack.md](language-pack.md)). The privacy officer uploads it on the Language pack page, because it carries the consent explanation. The server checks it first, and keeps the pack it published before if anything is wrong.

**Decide:** who may publish a new version of the pack.

## The audit log

The server keeps a log of every change, sign-in and sign-out, and of invitations, revoked invitations, admin removals, role changes, phone joins, language pack uploads, published or refused, withdrawals and restores made from the command line. Each entry records the day, the person, the action and what it acted on. It records no address and no time of day. Nobody can change or delete it.

## Who holds which role

**Decide:** how many community guardians have dashboard access.

**Decide:** who holds each role. Fill in this table in the private copy only.

| Person | operator | data-steward | privacy-officer | guardian | Passkey on two devices |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

When someone leaves a role, update the table the same day. The operator removes their access on the server with `admin remove --id N`, which deletes their passkeys and ends their sessions, and changes someone's roles with `admin roles --id N --role ROLES`; `admin list` shows each admin's number. Neither leaves a role with no admin unless told to.

## Check the current software

This template matches rlp-backend's documentation when it was written. Ask its developers to confirm a detail against the current dashboard before you rely on it.
