On first start, open **Settings → Accounts**. Agenoras has four kinds of accounts. Add only the ones you need.

## Email account (IMAP or POP3)

Click **+ Email account**. For Microsoft accounts (Outlook.com, Hotmail, Microsoft 365) click **Sign in with Microsoft** at the top: your browser opens, you sign in there, and Agenoras sets up the account by itself – no password and no server settings needed. To renew the sign-in later, open the account with **Edit** and click **Sign in again**. Microsoft 365 work accounts may need a one-time approval by your IT administrator.

Gmail is set up by hand with an [app password](https://myaccount.google.com/apppasswords). Sign-in with Google is implemented in the [source code](https://github.com/ciegolink/agenoras/blob/main/docs/DEVELOPMENT.md#oauth-microsoft-and-google) but not enabled in the official downloads, because Google requires a paid yearly security assessment for full Gmail access.

Otherwise fill in:

- **Display name**: the name others see as the sender (e.g. your name or company)
- **Email** and **Password**
- **Incoming**: **IMAP** (recommended) or **POP3**, with server and port
- **SMTP server** with port
- **SSL/TLS**: on for port 465, off for STARTTLS on port 587
- **Colour**: pick one of the colours or a custom colour. The account is marked with it in the sidebar and the mail list.

Click **Connect →**. Agenoras checks the login right away and loads your folders.

**POP3** only fetches the inbox, every 2 minutes. Folders, read status, stars and sent mail then exist only on this computer. Choose whether to **Leave a copy on the server** and whether to delete the server copy after a number of days. If you also read your mail on other devices, use IMAP instead.

## Private account with a PIN

Tick **Private account – visible only with a PIN** and enter a PIN of 4–8 digits. While the account is locked it is invisible: no mails, no search hits, no notifications.

- Unlock it with **Unlock private** in the sidebar and your PIN; **Lock private** locks it again.
- **Lock automatically** locks it after a few minutes without use.
- After a restart every private account starts locked. Locking removes the mails stored on this computer; they are loaded again after unlocking.

## Calendar account (CalDAV)

Click **+ CalDAV account**, enter a name, the **Server URL**, your username and password. All calendars and task lists on that server appear automatically.

## Contacts account (CardDAV)

Click **+ CardDAV account** and fill in the same fields as for CalDAV.

## RSS feed

Click **+ RSS feed** and enter the address of a feed or simply of a website. See [Feeds](Feeds).

## Calendar, tasks and contacts without a server

Don't have a CalDAV or CardDAV server? Choose **Only on this computer (no server)** when adding the account. Events, tasks or contacts are then stored only on this computer (file `local.db`, see [Your data and privacy](Data-and-Privacy)). They are not synced to other devices, so include the file in your backup.

## Server addresses for common providers

| Provider | Settings |
|---|---|
| Gmail | IMAP `imap.gmail.com`, SMTP `smtp.gmail.com`. Use an [app password](https://myaccount.google.com/apppasswords), not your normal password. |
| Nextcloud | CalDAV and CardDAV: `https://<your-server>/remote.php/dav` |
| iCloud | CalDAV `https://caldav.icloud.com`, CardDAV `https://contacts.icloud.com`. Use an app password from your Apple ID settings. |

> **Not supported yet:** calendars and contacts from Google or Microsoft. Microsoft email works with **Sign in with Microsoft**, Gmail with an app password (see above).

To change an account later, click **Edit** next to it. Leave the password field empty to keep the current password.
