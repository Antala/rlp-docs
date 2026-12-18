# A language pack for {language}

The app knows nothing about any language until a phone adds a language pack. A pack is a file, `pack.json`, and the files it names: fonts, pictures and recordings of the consent explanation. It holds the phrases, the scripts, the consent explanation and the speech models for one language. A phone downloads it from a web address when it adds the language, and then works offline, though it may later download a new version of it.

This template describes the pack format, how to check a pack and how to publish it. Start from the starter pack in [language-pack-starter](language-pack-starter/pack.json): it has the app's phrases in English, with the text left empty, and pictures from the app's own library. Settle every **Decide:** line with {community} first: the pack carries what speakers are told, so nobody is recorded with it until the community has agreed it.

A pack never holds a recording of a speaker, a name, a phone number or a location. The consent explanation is the only recording in it, and it is the community's reading of the explanation, not a speaker's.

## The pack directory

```
pack.json
fonts/my-script-regular.ttf
fonts/my-script-bold.ttf
fonts/my-script-licence.txt
consent/qaa.m4a
pictures/market.jpg
```

`pack.json` is at the top. Every other file is listed in `pack.json`'s `files`, with its size and checksum, and is found at that path relative to `pack.json`. Nothing else may be in the directory when it is uploaded to the server.

## pack.json

A short example:

```json
{
  "format": 1,
  "id": "my-language",
  "version": "2027-01-15",
  "name": "My language",
  "files": [
    {"path": "fonts/my-script-regular.ttf", "bytes": 48212, "sha256": "…"},
    {"path": "fonts/my-script-licence.txt", "bytes": 4400, "sha256": "…"},
    {"path": "consent/qaa.m4a", "bytes": 310877, "sha256": "…"},
    {"path": "pictures/market.jpg", "bytes": 61230, "sha256": "…"}
  ],
  "consent_explanation": {
    "version": "2027-01-15",
    "english": "This project collects recordings of …",
    "languages": {"qaa": {"text": "…", "audio": "consent/qaa.m4a"}}
  },
  "sources": [
    {"id": "own-photos", "name": "Photos taken for this pack", "licence": "CC-BY-4.0"}
  ],
  "languages": [{"code": "qaa", "name": "My language"}],
  "scripts": [{"code": "Qaaa", "name": "My script",
               "font": {"name": "My Script Sans",
                        "files": ["fonts/my-script-regular.ttf"],
                        "licence": "fonts/my-script-licence.txt"}}],
  "asr_models": [],
  "topics": [{"id": "greetings", "english": "Greetings", "icon": "greetings", "text": {"Qaaa": "…"}}],
  "prompts": [
    {"id": "good-morning", "topic": "greetings", "english": "Good morning", "text": {"Qaaa": "…"}},
    {"id": "market", "topic": "greetings", "english": "Where is the market?", "text": {"Qaaa": "…"},
     "picture": {"file": "pictures/market.jpg", "source": "own-photos", "credit": "Photo by a volunteer, CC BY 4.0"}},
    {"id": "clock", "topic": "greetings", "english": "Clock", "text": {"Qaaa": "…"},
     "picture": {"library": "clock.jpg"}}
  ]
}
```

Text must not be empty or only spaces, unless this template says it may be. The app ignores keys it does not know, so a `note` or `todo` key can carry a remark for the people who edit the pack.

### The pack itself

| Key | Required | What it holds |
|---|---|---|
| `format` | yes | The pack format, a whole number. This template describes format `1`. An app that reads only older formats refuses the pack and asks for the app to be updated. |
| `id` | yes | The pack's name for the software: lower-case letters, digits and `-`, starting with a letter or digit, at most 64 characters. The phone keeps recordings under it, so never change it once anyone has recorded. |
| `version` | yes | This version of the pack, at most 64 characters, such as the day it was made. Give every published version a new `version`. |
| `name` | yes | The language's name as the app shows it. |
| `files` | yes | Every file in the pack other than `pack.json`. May be empty. See [Files](#files). |
| `consent_explanation` | yes | What a speaker hears before agreeing to anything. See [The consent explanation](#the-consent-explanation). |
| `languages` | yes | At least one language or variety a speaker can choose. |
| `scripts` | yes | At least one script the text is written in. |
| `asr_models` | yes | Speech models a phone can download. May be empty. |
| `topics` | yes | At least one group of prompts, in the order the app shows them. |
| `prompts` | yes | The phrases to read, record and point at. |
| `sources` | no | Where the text and the pack's own pictures come from, and under which licence. |
| `regions` | no | Countries that some prompts are for. |
| `badges` | no | Pictures for milestone badges, used in turn. |
| `completion_badge` | no | The picture for having recorded every prompt. |

**Decide:** which variety or varieties go in `languages`, and which script or scripts in `scripts`.

### Files

Each entry in `files`:

| Key | What it holds |
|---|---|
| `path` | Where the file is, relative to `pack.json`. |
| `bytes` | Its size in bytes, more than zero. |
| `sha256` | Its SHA-256 checksum, as 64 lower-case hex digits. |

A path is made of lower-case letters, digits, `.`, `_` and `-`, in parts separated by `/`. Each part starts with a letter or digit, so no path starts with `/` and none goes up with `..`. A path is not `pack.json`, and no path is listed twice. Paths are lower case because iPhones do not tell `Market.jpg` from `market.jpg`.

Every path the pack names elsewhere, for a font, a font licence, a consent recording or a picture, must be listed here. A listed file that nothing names is allowed.

A phone checks the size and checksum of every file before it keeps the pack, and keeps nothing of a pack that fails. The server refuses one too.

To find a file's size and checksum on macOS or Linux:

```sh
wc -c < fonts/my-script-regular.ttf
shasum -a 256 fonts/my-script-regular.ttf
```

`shasum` prints the checksum first. On Windows, PowerShell's `Get-FileHash` prints it in capitals: write it in lower case.

`pack.json` may be at most 2 MiB, and the other files at most 64 MiB together.

### The consent explanation

`consent_explanation`:

| Key | Required | What it holds |
|---|---|---|
| `version` | yes | This version of the explanation, at most 64 characters, with no space at either end. The app records it with each speaker who heard it. |
| `english` | yes | The explanation in English. |
| `languages` | yes, unless a placeholder | The explanation in each language in `languages`, keyed by its code. Each has `text`, the written explanation, and `audio`, the path of its recording, which must be listed in `files`. |
| `placeholder` | no | `true` while the community has not agreed the explanation. A placeholder may leave out languages and recordings, and the app refuses to register anyone with it except in a development build. |

The text follows the consent template ([consent.md](consent.md)). The app shows the speaker where the explanation came from, the address the pack was downloaded from.

**Decide:** the wording of the explanation, and the data holder, provider and region it names.

**Decide:** who records the explanation in each language, and who checks that the recording says the same as the text.

Whenever the explanation changes, give `consent_explanation.version` a new value as well as the pack's `version`. Each speaker keeps the version they heard, so a speaker who heard the old explanation is never recorded as having heard the new one.

### Languages and scripts

Each entry in `languages` has a `code` and a `name`. The code is an ISO 639-3 code, such as one from [the ISO 639-3 tables](https://iso639-3.sil.org/). A variety with no code of its own can use one of `qaa` to `qtz`, which are set aside for local use. The app keeps `und`, `other` and `unknown` for itself.

Each entry in `scripts` has:

| Key | Required | What it holds |
|---|---|---|
| `code` | yes | An ISO 15924 code, such as `Latn` for Latin. A script with no code can use one of `Qaaa` to `Qabx`, set aside for private use. |
| `name` | no | The script's name as the app shows it. The code is shown when it is left out. |
| `font` | no | A font for this script, for when phones do not have one. Leave it out to use the phone's own font. |

A `font` has a `name`, the font's own name; `files`, the paths of its TrueType (`.ttf`) files, such as a regular and a bold weight; and `licence`, the path of its licence text, which the app shows with its other licences. Every path must be listed in `files`. Use only a font whose licence allows it to be passed on, such as the SIL Open Font License.

**Decide:** which font, if the phones people use do not show the script well. Check on the phones people actually have.

### Topics and prompts

Each entry in `topics`:

| Key | Required | What it holds |
|---|---|---|
| `id` | yes | The topic's name for the software, unique in the pack. |
| `english` | yes | Its name in English. |
| `icon` | no | One of the icon names the app knows, such as those in the starter pack. Any other shows a default icon. |
| `text` | no | Its name in each script, keyed by script code. |

Every topic needs at least one prompt.

Each entry in `prompts`:

| Key | Required | What it holds |
|---|---|---|
| `id` | yes | The prompt's name for the software, unique in the pack. Recordings are kept under it, so keep a prompt's id when you correct its text. |
| `topic` | yes | The id of its topic. |
| `english` | yes | The prompt in English. |
| `text` | yes | The prompt in each script, keyed by script code. Text may be empty while nobody has written it yet. |
| `keywords` | no | English words a search for the prompt might use that its English does not. |
| `regions` | no | Codes of the countries the prompt is for. Leave it out for a prompt that suits any country. |
| `picture` | no | A picture to point at. See [Pictures](#pictures). |

Each entry in `regions` has a `code`, two capital letters from ISO 3166-1, and a `name`. The first is the default.

**Decide:** which prompts to keep, which to add, and which need a country of their own.

### Pictures

A prompt's `picture`, each of the `badges` and the `completion_badge` are pictures. Each is either a picture from the app's library or one of the pack's own files, never both.

- **From the library:** `{"library": "clock.jpg"}`. The name is a file in the app's [picture library](https://github.com/Antala/rlp-app/tree/main/assets/pictures/photos). The app carries the credit for each library picture, in that directory's `credits.json`, so the pack gives none.
- **The pack's own:** `{"file": "pictures/market.jpg", "source": "own-photos", "credit": "…"}`. `file` is a listed path, `source` is the id of one of `sources`, and `credit` is the credit the picture's licence asks for, such as its title, author and licence. Every picture of the pack's own needs a credit.

The starter pack uses library pictures only. A picture must show nobody who could be identified.

**Decide:** whether to add pictures of local places and foods, who takes them, and under what licence.

**Decide:** which symbols to use for badges, and which to avoid. A pack without badges shows a star.

### Sources

Each entry in `sources`:

| Key | Required | What it holds |
|---|---|---|
| `id` | yes | The source's name for the software, unique in the pack. |
| `name` | yes | Its name as the app shows it. |
| `licence` | yes | Its licence, as an SPDX identifier such as `CC-BY-4.0`. |
| `url` | no | Where it comes from. |
| `attribution` | no | The credit its licence asks for, shown with the app's licences. |

A prompt may carry a `source` key naming where its English came from, as the starter's prompts do.

### Speech models

Each entry in `asr_models` is a speech model a phone can download when someone asks for it:

| Key | What it holds |
|---|---|
| `id` | The model's name for the software. |
| `languages` | The codes, from `languages`, of what it was trained on. |
| `url` | The web address the files are downloaded from. Each file is at `<url>/<name>`. |
| `files` | Each file's `name`, `bytes` and `sha256`. A phone checks both before it uses the file. |
| `licence` | The model's licence, as an SPDX identifier. |
| `size_mb` | Its total size in megabytes, shown before the download. |

Model files are not in the pack. They stay where `url` says. Each new model is approved before it reaches phones (see the data flow template).

## Check a pack

The server software, [rlp-backend](https://github.com/Antala/rlp-backend), checks a pack before it publishes it. It can also check one on any computer, with no server running:

```sh
rlp-backend pack check my-language/
rlp-backend pack check my-language.zip
```

It prints `ok`, the pack's id and version and how many files it has, or one problem a line, naming the prompt, the field or the file. It cannot check library picture names, because the library is in the app: a phone refuses a pack that names a library picture the app does not have, and says which.

## Publish a pack

A phone adds a language from a web address, typed, pasted or scanned from a QR code. There are two ways to publish one.

- **On the community's server.** Zip the directory, with `pack.json` at the top of the zip, and upload it on the dashboard's Language pack page. The server checks it and refuses it, saying why, if anything is wrong, including any file in the zip that `pack.json` does not list. Otherwise it replaces the pack it published before. The pack is then at `<server>/v1/pack/pack.json`, open to anyone with no sign-in, and a phone that scans the server's join code adds it before joining. The audit log records every upload, published or refused.
- **On any HTTPS web host.** Put the directory there and give phones the address of its `pack.json`. The host must serve each file at its path relative to `pack.json`, with no redirect. Phones refuse a plain `http` address.

Whoever runs the host sees each phone's internet address, and when it downloads the pack. A phone contacts the host when it adds the language, and may do so again to look for a new version. It sends no speaker number, no phone id and nothing else about the person. The community's own server, as the software sets it up, writes no log of downloads that succeed. Another web host may keep one, and may be in another country, so choosing where the pack lives is a privacy decision.

**Decide:** where the pack is published, until the community's own server runs.

**Decide:** who may publish a new version of the pack. It carries the consent explanation, so a new version can change what speakers are told.

## Check the current software

This template matches the software's documentation when it was written. Ask its developers to confirm a detail against the current app and server before you rely on it, and how and when phones take up a new version of a pack.
