Agenoras talks only to your own mail, calendar and contacts servers. There is no Agenoras cloud and no tracking.

Your data is stored here:

| System | Folder |
|---|---|
| Linux | `~/.config/agenoras/` |
| Windows | `%APPDATA%\agenoras\` |
| macOS | `~/Library/Application Support/agenoras/` |

- **Passwords** are encrypted with your system's keychain.
- `settings.json` contains signatures, templates, rules and preferences. Back it up if you want to keep them.
- `lists.json` holds your distribution lists. They exist only on this computer – back the file up.
- `rss.json` holds your feeds (addresses and encrypted passwords for protected feeds).
- `cache.db` is a local copy of your mail and feed articles for fast start and offline reading. You can delete it at any time; it is rebuilt from the server.

HTML emails are shown in a protected area where scripts can't run. External content is only loaded when you allow it. Feed articles are shown in the same protected area; their images are loaded automatically.
