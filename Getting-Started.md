On first start, open **Settings → Accounts**. Agenoras has four kinds of accounts. Add only the ones you need.

## Email account (IMAP/SMTP)

Click **+ Email account**.

**Microsoft (Outlook.com, Hotmail, Microsoft 365):** click **Sign in with Microsoft** at the top. Your browser opens, you sign in there, and Agenoras sets up the account by itself – no password, no server settings. To renew the sign-in later, open the account with **Edit** and click **Sign in again**. Microsoft 365 work accounts may need a one-time approval by your IT administrator.

**Gmail:** set it up by hand with an [app password](https://myaccount.google.com/apppasswords). Sign-in with Google is implemented in the [source code](https://github.com/ciegolink/agenoras/blob/main/docs/DEVELOPMENT.md#oauth-microsoft-and-google) but not enabled in the official downloads, because Google requires a paid yearly security assessment for full Gmail access.

**All other providers:** fill in:

- **Display name**: the name others see as the sender (e.g. your name or company)
- **Email** and **Password**
- **IMAP server** and **SMTP server** with ports
- **SSL/TLS**: on for port 465, off for STARTTLS on port 587

Click **Connect →**. Agenoras checks the login right away and loads your folders.

## Calendar account (CalDAV)

Click **+ CalDAV account**, enter a name, the **Server URL**, your username and password. All calendars and task lists on that server appear automatically.

## Contacts account (CardDAV)

Click **+ CardDAV account** and fill in the same fields as for CalDAV.

## RSS feed

Click **+ RSS feed** and enter the address of a feed or simply of a website. See [Feeds](Feeds).

## Server addresses for common providers

| Provider | Settings |
|---|---|
| Gmail | IMAP `imap.gmail.com`, SMTP `smtp.gmail.com`. Use an [app password](https://myaccount.google.com/apppasswords), not your normal password. |
| Nextcloud | CalDAV and CardDAV: `https://<your-server>/remote.php/dav` |
| iCloud | CalDAV `https://caldav.icloud.com`, CardDAV `https://contacts.icloud.com`. Use an app password from your Apple ID settings. |

> **Not supported yet:** calendars and contacts from Google or Microsoft. Microsoft email works with **Sign in with Microsoft**, Gmail with an app password.

To change an account later, click **Edit** next to it. Leave the password field empty to keep the current password.
