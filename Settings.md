Agenoras takes the language and the region formats (dates, numbers, first day of the week, German spelling) from your system; the settings are only needed if you want something different.

The tabs, in this order: **General**, **Accounts**, **Senders & signatures**, **Writing & reading**, **Notifications**, **Appearance**, **Rules**, **Categories**, **Templates** and **AI**. Most settings apply at once; only senders, templates and rules have a **Save** button, because several fields belong together there.

## General

- **Language**: English, German or Match system (applies after a restart). Dates, times and numbers follow your system's region format, also when it differs from the language (e.g. English with Swiss formats: 01.11.2026, 14:05, 1'234.5)
- **Week starts on**: by default like your region (Switzerland and Germany: Monday, USA: Sunday), or a fixed day
- **Default email app**: make Agenoras the app for "Send email to …" links (see [The main window](Main-Window))
- **Open links**: **In the browser** (default) or **In Agenoras**: web links from emails, feeds, tasks and pins then open in a browser column on the right of the main window, with back, forward, reload, **Open in browser** and close. It runs separately from Agenoras in its own session, which is forgotten when Agenoras closes; websites can't use the camera, microphone or location there. Downloads ask where to save the file and then show their progress below the address line (size, percent, speed) with **Pause** and **Cancel**; when finished, **Open** or show the file in its folder. A download keeps running when you close the column, and the status line tells you when it is done.
- **Running in the background**: when closed, Agenoras keeps running in the tray
- **Start when you log in**: Agenoras starts with your computer (Windows, macOS and Linux). With **Start in the background** it only appears in the tray and fetches your mail without opening a window. Available in the installed app, not when started from the source code.
- **Updates** are not here but in **About Agenoras** (gear menu): see below.
- **Transfer settings**: **Export …** saves all settings into one file: email, calendar and address book accounts, feeds, senders and signatures, templates, rules, categories, distribution lists, notifications and the other preferences. Emails, the local copies and private accounts are not included. Passwords are left out unless you tick **Include passwords** and choose a password for the file (at least 8 characters); they are then encrypted with it (AES-256). On the other computer, **Import …** shows what the file contains and, if it carries passwords, asks for the file's password. Accounts that already exist there stay as they are; settings that refer to them are attached to them. Afterwards Agenoras restarts. Accounts imported without a password need it entered under **Settings → Accounts → Edit**.

## Updates

When Agenoras starts, it looks once for a new version. If there is one, a small window says so: **Update** downloads it and then offers **Restart now** (otherwise it is installed the next time Agenoras starts), **Later** asks again at the next start, **Skip this version** stays quiet until the version after it. With the .deb package, **Go to download** opens the download page instead, because installing a .deb needs administrator rights.

Apart from that, **About Agenoras** in the gear menu shows your version, **Look for updates** checks at once, and **Look for new versions at start** switches the check at start off or on.

## Accounts

Add, edit and remove email, CalDAV and CardDAV accounts and RSS feeds (see [First start](Getting-Started)). Under **Edit** you can also change an account's colour and make it private with a PIN.

**Available offline** (IMAP accounts, under **Edit**): by default Agenoras stores only the newest emails of each folder and the ones you opened. Choose **Last 30 days**, **Last 90 days**, **Last year**, **Last 5 years** or **All emails** to keep every email of that period on your computer, with its text and a full-text index (subject, people, text and the names of attachments). Agenoras first loads the headers of all folders, so searching by sender and subject works offline right away, then the texts, newest first. Attachments are loaded only when you open them; of very large emails only the first 512 KB are stored. While it downloads, a line at the bottom of the sidebar shows the folder and how far it is. In the account dialog you see how many emails are stored and how much space they take; **Sync now** starts a run at once (otherwise every 30 minutes). As a guide: 100'000 emails take about 2–3 GB including the index, and a search in them takes well under a second. Searching such an account stays local; with **All emails**, once everything is stored, the server is no longer asked at all, with a shorter period only when you click **Also search on the server**. Going back to **Newest emails only** deletes the account's offline copy and gives the disk space back (the status line says how much); removing an account with an offline copy or a POP3 account does the same. Private accounts are not included. POP3 accounts keep all their emails locally anyway; there you choose instead whether to **Leave a copy on the server**.

## Senders & signatures

For each account you can set the sender name, add **aliases** (other addresses you send from) and give each address its own **signature**, as plain text or HTML. Click **Load HTML file …** to import a ready-made HTML signature; images in it are embedded and sent along.

With many senders the list stays compact: only one signature is open for editing at a time, each account can be collapsed, and from five senders on a search field finds a sender or signature quickly.

Your mail server must allow you to send from an alias address.

**Dynamic aliases**: if you give every shop or service its own address (e.g. *shop-name@your-domain* with a catch-all, or *you+name@gmail.com*), you don't have to add each one. Open a sender and enter a pattern under **Dynamic aliases (pattern)**: a regular expression for the whole address, e.g. `shop-.*@example\.com` or `max\+.*@gmail\.com` (case is ignored). When you reply to an email that was sent to a matching address, Agenoras sends from exactly that address, with the name and signature of this sender. Agenoras looks at **To** and **Cc** first; if your alias isn't there (Bcc, mailing lists, some newsletters), it uses the address the server delivered the email to (*Delivered-To*, *X-Original-To*). This works for emails loaded with this version or later. The address appears in **From** as *dynamic alias*; you can still pick another sender there. With **Reply all**, addresses that match your patterns are not added as recipients. Only enter patterns that match your own addresses, and check that your mail server lets you send from them.

## Writing & reading

- **Compose**: **Separate window** (default) or **Popup over the main window**
- **Sending**: delay for undo (0–5 seconds)
- **Mark as read**: when an opened email counts as read (immediately, after 1–10 seconds, or only by hand)
- **Spell check**: red underlines while writing and the dictionary part of proofreading – **Off**, **System language** or one language of your choice (on macOS the system's spell checker chooses the language itself)
- **External emails**: mark external senders, additional internal domains
- **Attachments**: show PDFs, images and text files in the preview column (on by default) or open every attachment with its app
- **Addresses not to use**: addresses that are no longer suggested or accepted as recipients, one per line

## Notifications

- **Play a sound for new email**, with a default sound, volume and a sound per account
- **Sound when sent**
- **Desktop notification for new email** (when the window isn't in front), also per account

To use your own sounds, click **Open folder for your own sounds**, put `.ogg`, `.mp3` or `.wav` files into it and reopen the settings.

## Appearance

- **Colour scheme**: Dark, Light or Match system
- **Text size**: Small, Medium or Large
- **Show mailboxes as** name or email address

## Rules

See [section 6](Rules).

## Categories

Create categories, choose their colors, rename or delete them. Changes are saved right away. Deleting a category asks first and keeps the emails.

## Templates

Create, rename and delete email templates. A template saved from the compose window keeps its formatting; editing it here turns it into plain text.

## AI

The optional offline AI writes email drafts, suggests subjects, proofreads and translates. It runs entirely on your computer – no cloud, your texts never leave the device.

- **Enable mini AI (offline)** and click **Download** next to the model. The model is [Ministral 3 3B](https://huggingface.co/mistralai/Ministral-3-3B-Instruct-2512) by Mistral AI (Apache 2.0), about 2 GB, downloaded once and checked with SHA-256. You can cancel the download or delete the model again here.
- While working it needs about 3 GB of RAM; after 5 minutes without use the memory is freed again.
- On computers with 16 GB of memory or more, **Ministral 3 8B** is offered as well: more accurate, but about 2–3 times slower and about 7 GB of RAM while working (download about 4.7 GB). Pick the model you want to use; both can be downloaded and deleted separately.
- **AI language**: the language for generated texts and subject suggestions, independent of the app language – *Same as the mail*, German (Switzerland, with "ss"), German (Germany), English, French or Italian. Replies are always written in the language of the email you answer. German follows the spelling of your region (Switzerland: "ss", Germany and Austria: "ß"), also with an English interface, unless you choose a German variant here. The same applies to proofreading and to translations into German.
- **Default translation**: the target language for **Translate** (right-click in an email, translate button when writing); by default the system language. All languages the model supports are available: German, English, French, Italian, Spanish, Portuguese, Dutch, Chinese, Japanese, Korean and Arabic.
