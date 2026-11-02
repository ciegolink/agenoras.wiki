**"Sign-in failed (check username/password)"**
Check the address and password. For Gmail and iCloud you need an app password. Some providers require you to enable IMAP access in their web settings first.

**"No calendars found" / "No address books found"**
Check the server URL. For Nextcloud it must end in `/remote.php/dav`.

**"The stored password can no longer be decrypted"**
This can happen after a system change or a new keyring. Enter the password again under **Settings → Accounts → Edit**.

**"The event/contact was changed elsewhere in the meantime"**
Someone or another device changed it at the same time. Refresh and make your change again.

**"Access expired or revoked. Please sign in again"**
The sign-in with Microsoft is no longer valid, for example after a password change or when access was removed in the account settings. Open **Settings → Accounts → Edit** and click **Sign in again**.

**Microsoft 365: sign-in works, but sending fails ("SmtpClientAuthentication is disabled")**
Many companies turn off sending from mail programs. Your Microsoft 365 administrator has to enable **Authenticated SMTP** for your mailbox.

**There is no "Sign in with Google" button**
It is not enabled in the official downloads. Use an app password for Gmail.

**One email account keeps losing its connection**
Open **Settings → Accounts → Edit** and check the IMAP and SMTP server. Use the mail server your provider gives for mail programs, not your website's domain: the domain often points to the web server, not the mail server. Some providers also limit how many connections a mailbox may open at the same time. The warning sign in the title bar shows the exact error.

**"No RSS or Atom feed found at this address"**
The page doesn't link to a feed. Look for an RSS icon or a link like `/feed` or `/rss` on the website and enter that address.

**Something doesn't load, or a warning sign appears in the title bar**
Click the warning sign. The problem log shows which server failed and why (e.g. wrong password, server not reachable). **Copy** puts the log on the clipboard for a bug report.

**The AI buttons are missing in the compose window**
The AI is off or its model isn't downloaded yet. Open **Settings → AI**, turn it on and click **Download**.

**The AI is slow or the text is wrong**
The first request after a pause takes longer because the model is loaded first. The AI is small: check its texts before sending, and click **Regenerate** for another version.

**An email shows no images**
External images are blocked on purpose. Click **Load images**.

**The app looks blurry or doesn't start on Linux (Wayland)**
Start it with `AGENORAS_WAYLAND=1` to use native Wayland. `AGENORAS_GPU=1` turns on hardware acceleration, which is off by default on Linux.

**Mail list looks wrong or outdated**
Quit Agenoras, delete `cache.db` in your data folder (see [section 13](Data-and-Privacy)) and start again.

**Still stuck?**
Check the [Wiki](https://github.com/ciegolink/agenoras/wiki) or [report a bug](https://github.com/ciegolink/agenoras/issues). Please include your Agenoras version (gear menu → **About Agenoras**) and your operating system.
