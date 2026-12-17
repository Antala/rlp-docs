# Where {community} recordings go

This template follows a recording of {language} from the phone to a trained speech model, and shows how a withdrawal reaches every copy. Copy it, replace each `{placeholder}`, and settle every **Decide:** line with the community.

It describes the Refugee Language Project software as its documentation stood when this template was written. Ask the developers of rlp-app, rlp-backend and rlp-asr to confirm a detail against their current documentation before you rely on it.

## The path

```
phone  ──upload──▶  server  ──snapshot──▶  dataset  ──▶  training  ──▶  a person approves  ──▶  phones
```

1. **Phone.** A speaker records on the phone.
2. **Server.** When the phone is online, it uploads what the speaker allowed to the server run by {operator} for {data holder}, at {provider} in {region}.
3. **Snapshot.** The operator takes a snapshot of what the server holds, in the same format as the app's export.
4. **Dataset.** A dataset is built from the snapshot, with only the recordings allowed for training.
5. **Training.** A speech model is trained on the dataset at {training provider} in {training region}, and scored on speakers it did not train on.
6. **Approval.** A person approves each new model before it reaches phones.

## On the phone

- Recordings are short: at most 30 seconds, one channel, 16 kHz.
- Each recording belongs to a speaker, known only by a random number such as `spk-3fa29c`.
- The phone stores no names, phone numbers, locations or phone ids. Dates are days only, with no time of day.
- Recordings are left out of the phone's own backups to Google or iCloud.
- Nothing leaves the phone until it joins a server, except in an export made by hand.

## What leaves the phone, and when

**A phone joins a server once.** The operator makes a join code on the dashboard: a QR code that works once, within an hour. The phone shows the server's name and asks before it joins. Join a phone only to the server of the data holder that the consent explanation names.

**Once joined, the phone uploads** when the app opens, when it comes back to the front, and after every change, whenever it is online. If an upload fails, it tries again later. Uploads go over an encrypted connection (HTTPS).

**What it uploads:** for each speaker who agreed to **training** or **share**:

- the speaker's record: number, variety, choices, the day they agreed and the version of the explanation they heard;
- their recordings, with the text and English where there is any;
- their spoken consent;
- checks, where both the checker and the speaker checked agreed to **training** or **share**.

**What stays on the phone:** a speaker who agreed to **phrasebook** alone, their recordings and their spoken consent. These are never uploaded. Only a speaker who agreed to **training** or **share** may check others' recordings, so every check can leave the phone with the recording it judges.

**An export by hand** is a zip file made on the phone. It holds the speakers who agreed to training or sharing and have not withdrawn, with their recordings, spoken consent and each check whose checker and checked speaker both leave the phone, plus a withdrawal line for every speaker who has withdrawn. A phrasebook-only speaker's recordings are never in it; if they withdraw, their withdrawal line is. It is only for {data holder}. The phone deletes its copy as soon as it has been passed on.

**Decide:** whether exports by hand are used, who may make them, and how they reach {data holder}.

**A phone that is lost or retired:** the operator revokes it on the dashboard, and it can upload nothing more. Anything it had not uploaded is lost with it.

## On the server

**The server checks** every upload. It refuses one from a phone that has not joined, from a speaker who has withdrawn, and from a speaker who agreed to neither **training** nor **share**.

**The server keeps:**

- audio, in storage at {provider} in {region};
- the records of speakers, recordings and checks, in a database;
- a backup of the database each day, kept for 30 days and then deleted. Backups hold records, not audio;
- a note of each speaker who has withdrawn: their number, variety, the day they agreed, the version of the explanation they heard and the day they withdrew, so they are never uploaded again;
- a register of snapshots, and which speakers each holds;
- an audit log of what each dashboard user did, by day.

**The server never stores:**

- names, phone numbers, addresses or locations;
- a phone's hardware id. Each phone gets an id from the server when it joins;
- the internet address or browser details of anyone who connects;
- which pages were asked for.

**Times of day.** Records about speakers, recordings, checks and dashboard actions carry days only. A time is kept in only these places:

- the logs. The server logs each failed request by its route, its status and how long it took, and a few fixed lines such as a failed backup. It writes no time, but the system that runs it adds one to each line. Its log is kept in at most two files of 1 MB, so old lines are overwritten. The web server in front of it writes no log of requests;
- dashboard sign-ins. A sign-in ends after 8 hours without use, so the server keeps when each was last used until it ends. It keeps this in memory only, never on disk or in a backup, so a restart signs everyone out;
- phone join codes, which keep the time they expire until they are used or deleted. The server deletes expired codes when it starts and every hour, and never puts a join code in a backup.

None of these names a speaker, an internet address or a page. Dashboard invitations keep only the day they were made.

**A phone can only upload.** Its access cannot list or download anything from the server.

**The dashboard** shows totals, never recordings or a list of speakers. See the server roles template.

**Decide:** where the server runs: {provider} in {region}. See the provider selection template.

## Snapshots, datasets and training

- **Snapshot.** The operator takes a snapshot when a dataset is needed. It holds everything the server holds. Treat it as the recordings themselves: keep it encrypted, keep it in as few places as possible, and destroy it when it is no longer needed. The data steward keeps the register of snapshots.
- **Dataset.** rlp-asr builds a dataset from a snapshot. It keeps only recordings whose speaker agreed to **training** and has not withdrawn.
- **Training.** A model is fine-tuned on the dataset. Score it on a fixed set of speakers kept out of training, so scores can be compared over time. When this template was written, rlp-asr built datasets and scored models, but did not yet fine-tune them.
- **Approval.** A person approves each release before it reaches phones. Phones check the size and fingerprint (SHA-256) of every model file before they install it.

**Decide:** who approves a release.

**Decide:** who may receive a snapshot or a dataset, and whether data from speakers who agreed to **share** is ever given outside {community}, under {data licence}.

## Withdrawal

A speaker can withdraw on the phone they were recorded on, or by asking the privacy officer, who withdraws their number on the dashboard.

| Where the data is | What happens |
|---|---|
| The phone | Deleted at once: recordings, spoken consent, and every check they took part in. Any export file still on the phone is deleted too |
| The server | Deleted at once when the withdrawal arrives: audio, spoken consent, recordings and checks. The server keeps a note of the number, variety, the day they agreed, the explanation version and the day they withdrew, so the speaker is never uploaded again |
| Backups | Gone within 30 days, as each backup ages out. If a backup is restored, the server applies every later withdrawal again before it answers anyone. Phones then send again what the restore lost, and the withdrawals of speakers they had sent. Keep the server's storage in a bucket, not on the server's own disk, so the record of withdrawals survives losing the server |
| Snapshots | Each snapshot taken before the withdrawal must be destroyed. The data steward marks each one destroyed on the dashboard |
| Datasets | Rebuilt from a new snapshot into an empty folder, and the old dataset deleted |
| Exports by hand | Whoever holds one must delete it, or remove the speaker from it |
| Trained models | **Decide** (below) |

A withdrawal made on the phone reaches the server the next time the phone is online. A withdrawal made by the privacy officer reaches a phone only when that phone next sends something for that speaker, which may be never. The privacy officer should also withdraw the number on each phone they know the speaker was recorded on.

**Decide:** what happens to a model already trained on a speaker who later withdraws. Removing one voice from a trained model is not practical. The options are to retrain without them at the next release, or to retrain at once. A model already given out cannot be recalled.

## Stronger protection, if wanted

The phone could encrypt each speaker's audio with a key of its own before upload, so the provider never holds audio it can read. Destroying that key would make every copy unreadable, backups included. The software does not do this. It would also make unattended training harder, because training must read the audio.

**Decide:** whether to ask for this before collecting.
