Agenoras talks only to your own mail, calendar and contacts servers. There is no Agenoras cloud and no tracking.

Your data is stored here:

| System | Folder |
|---|---|
| Linux | `~/.config/agenoras/` |
| Windows | `%APPDATA%\agenoras\` |
| macOS | `~/Library/Application Support/agenoras/` |

- **Passwords** are encrypted with your system's keychain. PINs of private accounts are stored only as a protected hash.
- `settings.json` contains signatures, templates, rules and preferences. Back it up if you want to keep them.
- `lists.json` holds your distribution lists. They exist only on this computer – back the file up.
- `rss.json` holds your feeds (addresses and encrypted passwords for protected feeds).
- `cache.db` is a local copy of your mail, tasks and feed articles for fast start and offline reading. It is rebuilt from the server when deleted; what exists only here is lost then: the pin sidebar, and which feed articles are archived or starred.
- `pop3.db` holds the mail of POP3 accounts. If the copy on the server is deleted, this is the only copy – back it up.
- `local.db` holds local calendars, tasks and address books (accounts without a server). This is the only copy – back it up.
- `ai.json` and the folder `ai-models` hold the AI settings and the downloaded model. Delete the model under **Settings → AI**.

HTML emails are shown in a protected area where scripts can't run. External content is only loaded when you allow it. Feed articles are shown in the same protected area; their images are loaded automatically.

The offline AI runs only on your computer. Your texts are never sent anywhere; its only internet access is the one-time download of the model file from Hugging Face.

Spell check: on Windows and Linux the dictionaries come from Google the first time a language is used (that's how Chromium, the engine inside Agenoras, works). With spell check set to **Off** (Settings → Writing & reading) nothing is downloaded.
