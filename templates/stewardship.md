# Stewardship of {community} recordings

This template sets out who holds the recordings of {language}, who decides how they are used, and how that responsibility can pass to {community}. Copy it, replace each `{placeholder}`, and settle every **Decide:** line with the community.

This is not legal advice. Check the legal parts with a lawyer in {country}.

## Three stages

A project can start with one stage and move to the next later, or start at a later stage.

| Stage | Holds the data | Runs the system | Decides |
|---|---|---|---|
| 1. An operator first | {data holder} | {operator} | {data holder}, with {community}'s agreement on every decision in the community questions |
| 2. A charitable trust | {trust} | {operator}, under a written agreement | The trustees of {trust} |
| 3. The community's own | A body set up and run by {community} | {community}, or an operator it chooses | {community}'s own trustees |

The software and the way data flows stay the same at every stage. What changes is who decides and who answers for the data.

**Decide:** which stage to start at, and whether to plan a move to a later one.

**Tell speakers the plan from the first day.** Moving data to a new holder may count as giving it to someone else under {privacy law}. It is easier to defend if speakers were told about it when they agreed. The consent explanation therefore says:

- who holds the data;
- whether, and to whom, it is planned to pass;
- where it is stored and where models are trained.

## The legal vehicle

**Decide:** the legal form of {trust}, with a lawyer in {country}.

Points to compare for each option:

- how many people it needs, and who may serve;
- whether it is a legal entity of its own, or its members hold its assets personally;
- what it costs to set up and to keep;
- what it must file each year;
- whether it can register as a charity, and under which charitable purpose;
- whether it suits a community that wants members who vote.

### Example only: New Zealand

This is one worked example, as researched for one project. It is not a recommendation, and it may be out of date. Check every point with a lawyer and with the registers below.

- A **trust board** under the Charitable Trusts Act 1957 is a separate legal entity with few formalities. It can have one trustee; Charities Services recommends at least three.
- A **trust deed** alone is cheaper to set up, but the trustees hold its assets personally.
- An **incorporated society** suits a community that wants a membership body. It needs more members and a committee.
- A **charitable company** is possible but uncommon.
- Charities Services lists "education, language support and employment services for immigrants and refugees" as a purpose beneficial to the community ([source](https://charities.govt.nz/ready-to-register/need-to-know-to-register/charitable-purpose/purposes-beneficial-to-the-community)).
- Under the Privacy Act 2020, the holder of the data must appoint a privacy officer and report a serious breach to the Privacy Commissioner. A provider that only stores and processes data for the holder is treated as its agent.

## Roles

A small community can give one person several roles, with two exceptions:

- the operator never decides how the data is used;
- the two key holders are different people.

| Role | Who | What they do |
|---|---|---|
| **Trustees** | People from {community}, or with a veto held by {community} | Decide the purpose, the data licence, who may use the data, and each model release |
| **Community guardians** | Respected members of {community}; in a small community they can be the trustees | Advise on cultural and safety questions, and can veto a use. On the server dashboard, a guardian with no other role sees rounded totals only |
| **Privacy officer** | One named person; may be outside the trust | Answers requests from speakers, withdraws a speaker when asked, assesses breaches and reports them |
| **Data steward** | One trusted person | Keeps the register of snapshots, datasets and releases, and checks that every withdrawal is carried out, including destroying old snapshots |
| **Operator** | {operator} | Runs the server, the deployments and the training, on the written instructions of {data holder}. Uses the data for nothing of its own. Joins and revokes phones |
| **Key holders** | Two different people; at least one from the trust and not the operator | Hold the provider account, the domain name and the backups, so that no single person can lock the community out |

[server-roles.md](server-roles.md) says which dashboard role each of these holds, and what each can see.

**Decide:** how many trustees, and how many must come from {community}.

**Decide:** how many community guardians, how they are chosen, and whether they can veto a use.

**Decide:** who fills each role. Do not ask for names in a public meeting. People can put themselves forward privately. Names go in the trust's own records, not in a public repository.

Name a data steward and the community guardians from the start, even in stage 1.

## Who decides what

| Decision | Who decides |
|---|---|
| Release a new model to phones | **Decide:** who approves, and who can stop a release |
| Give anyone outside {data holder} access to data | **Decide:** who, with whose advice. Only data from speakers who agreed to **share** can ever be given |
| Carry out a withdrawal | Nobody decides: it is automatic on the phone and the server. The data steward checks that snapshots and datasets are destroyed too |
| Change the provider or region | **Decide:** who, and how speakers are told |
| Publish a new version of the language pack | **Decide:** who. A new version can change the consent explanation speakers hear |
| Report a breach | **Decide:** who reports it. For example the privacy officer, told at once by the operator |

## Moving to a new holder

When the data moves from one holder to the next, for example from stage 1 to stage 2:

1. **Set up the new body** and register it, if it is to be a charity.
2. **Sign an operating agreement** between the new holder and the operator. Under it the operator:
   - acts only on the holder's instructions;
   - uses the data for nothing of its own;
   - reports breaches to the holder;
   - keeps the data secure;
   - returns or deletes the data when the agreement ends;
   - binds the provider to the same terms.
3. **Transfer the assets:** the provider account, the domain name and the backups. Change the key holders at the same time.
4. **Tell speakers** through a new version of the consent explanation. Anyone who would rather not move withdraws in the usual way.

If the server itself must move, the operator sets up the new server with the same storage bucket, stops the old one, takes a backup of its database and restores it on the new one. If the new holder will not run a server, the data is handed over as a snapshot in the app's export format. Whoever keeps a snapshot takes on the data holder's duties, including carrying out withdrawals.

## Setting up your own

1. **Agree the purpose** and who fills each role.
2. **Set up the legal body** and register it, if it is to be a charity.
3. **Adopt a data licence.** Read examples written for community data, such as the CARE principles for Indigenous data governance and the Kaitiakitanga Licence, and ask their authors before you base yours on them.
4. **Choose a provider and region** (see [provider-selection.md](provider-selection.md)).
5. **Write a language pack** for {language}: the language, the script, the font, the phrases and the consent explanation (see [language-pack.md](language-pack.md)). The pack is data, and needs no developer.
6. **Deploy the server.** The operator needs a domain name, a small server, an S3-compatible bucket with versioning off, and two people with passkeys to be the first dashboard users.
7. **Invite the dashboard roles** (see [server-roles.md](server-roles.md)).
8. **Publish the language pack** on the dashboard, so that phones joining the server can add it.

- TODO: add a template trust deed and a template operating agreement once a community has used them and agreed to share them.
