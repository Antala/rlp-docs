# rlp-docs

Templates for a community that wants to collect recordings of its own language, safely, with the Refugee Language Project software.

The templates cover consent, who holds the data, where the data goes, how to choose a cloud provider, the decisions to make before anything is recorded, and how to run the first meetings. They are for community leaders, organisers and whoever will run the server. You do not need to be a developer to use them.

None of this is legal advice. Check the legal parts with a lawyer in your own country.

## The software

| Repository | What it does |
|---|---|
| [rlp-app](https://github.com/Antala/rlp-app) | A phone app for Android and iPhone. It works offline. It has a phrasebook, pictures to point at, recording, checking of other people's recordings, consent and withdrawal, and uploads to a server. |
| [rlp-backend](https://github.com/Antala/rlp-backend) | The server that phones upload to. It checks consent, carries out withdrawals, takes snapshots of the data for training, and has a dashboard for the people who look after the data. |
| [rlp-asr](https://github.com/Antala/rlp-asr) | Tools that turn the data into a training dataset, keeping only recordings the speaker allowed for training, measure how well a speech model works, improve a model with the dataset, and prepare it for phones once a person approves it. |

Each language is a language pack: a data file with its own font, pictures and consent recordings, which phones download from the community's server or another web address. The same app serves any community, and adding a language needs no developer. Where a template describes what the software does, it was checked against the software's own documentation when it was written. The software changes: ask its developers to confirm a detail against its current documentation before you rely on it.

## Use the templates in this order

1. [community-questions.md](templates/community-questions.md): the decisions the community must make before anyone is recorded. Read it first, so you know what the other templates leave open.
2. [meeting-outline.md](templates/meeting-outline.md): how to brief organisers and run a community meeting to make those decisions.
3. [consent.md](templates/consent.md): what a speaker is told and agrees to, on the phone.
4. [stewardship.md](templates/stewardship.md): who holds the data, who decides, and how that can pass to the community.
5. [server-roles.md](templates/server-roles.md): which dashboard role each person holds, and what each can see.
6. [data-flow.md](templates/data-flow.md): where the data goes, from the phone to a trained model, and how a withdrawal reaches every copy.
7. [provider-selection.md](templates/provider-selection.md): how to choose the company that stores the data and trains the models.
8. [language-pack.md](templates/language-pack.md): how to write the language pack phones download, check it and publish it, starting from the [starter pack](templates/language-pack-starter/pack.json).

Nothing is recorded until the community has made the decisions in step 1 and agreed them in writing.

## How to adapt them

1. **Copy** the templates into your own place, such as a repository or a shared folder the community controls. Each file stands on its own.
2. **Replace the placeholders** below with your own words.
3. **Decide every marked choice with the community.** A line starting **Decide:** is a choice the templates do not make for you. There are no defaults. Until a choice is made, leave it marked as open, for example with `TODO`.
4. **Translate** what speakers will hear or read into their language, and have speakers check it.
5. **Keep a record** of each decision and the day it was made.

Never put a speaker's name, voice, transcript, phone number, location or consent in a template, a repository, an issue or a message. A speaker is known only by the random number the app gives them.

## Placeholders

| Placeholder | Replace with |
|---|---|
| `{community}` | The community the project serves |
| `{language}` | The language being recorded |
| `{variety}` | The variety or dialect of the language |
| `{script}` | The writing system the app shows |
| `{data holder}` | The organisation that holds the data and answers for it under privacy law |
| `{operator}` | The person or organisation that runs the server for the data holder |
| `{trust}` | The trust or other body the data passes to |
| `{provider}`, `{region}` | The company and region that store the data and run the server |
| `{training provider}`, `{training region}` | The company and region where models are trained, if different |
| `{data licence}` | The licence that says who else may use the data, and on what terms |
| `{privacy law}` | The privacy law or laws that apply to the data holder |
| `{regulator}` | The privacy regulator a serious breach is reported to |
| `{privacy contact}` | How a speaker reaches the privacy officer, for example a phone number or address of the organisation, never of a speaker |
| `{country}` | The country where the data holder is set up |

## Licence

These templates are under [CC BY 4.0](LICENSE). You may copy and change them for any purpose, as long as you credit the Refugee Language Project.

The software is under AGPL-3.0, published by Antala. Speech models it can download keep their own licences.
