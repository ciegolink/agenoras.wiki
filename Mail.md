## Folders and inboxes

The sidebar shows **All inboxes** (a unified inbox for all accounts) and below it a folder tree for each account, with unread counts. Click the arrow next to a folder to expand or collapse it; Agenoras remembers your choice.

**Inbox groups** (optional): if you have several accounts that belong together, for example the sales and support addresses of one business, you can combine just their inboxes. Right-click **All inboxes** and choose **New inbox group…**, give it a name and tick the accounts that belong in it. The group appears below *All inboxes*, with its own unread count; it works like *All inboxes*, only for those accounts. New emails are written from the group's first account. Right-click a group to change its accounts, rename it or delete it. Deleting a group leaves the accounts and their emails as they are, and the single inboxes stay in the folder tree as before. Once you have a group, you can hide **All inboxes** if you don't need it: right-click it and choose **Hide “All inboxes”**. To bring it back, right-click a group and tick **Show “All inboxes”**. If you delete the last group, *All inboxes* comes back by itself.

New mail arrives live without refreshing. To check manually, press **F5**. A folder first shows its newest 50 emails; scroll to the end of the list and the next older ones load (from the offline copy at once, if the account has one, otherwise from the server). They stay in the list until you open another folder.

Right-click a folder for:

- **Mark all as read** – every folder
- **Empty trash** – the trash folder, after you confirm; this deletes the mails permanently
- **Move all to trash** – the spam folder, after you confirm
- **New subfolder** – creates a folder inside this one on the server (IMAP accounts)
- **Rename** – renames the folder on the server; its subfolders move along, and mail rules that move into it are updated
- **Delete folder** – deletes the folder with its emails on the server, after you confirm (the question tells you how many emails it holds). Folders with subfolders can't be deleted; delete or move the subfolders first.

Right-click the account name for **New folder** at the top level. Type the name and press **Enter** (**Esc** cancels). The inbox and special folders like Sent, Drafts, Trash, Spam and Archive can't be renamed or deleted. POP3 accounts have no folders on the server.

## Reading mail

Click an email to show it in the reading pane. **Double-click** opens it in its own window.

An opened email counts as read after 3 seconds, so quickly clicking through the list doesn't mark everything as read. You can change this to **Immediately**, another delay or **Only by hand** under **Settings → Writing & reading → Mark as read**.

In the list, an arrow next to the date shows emails you have **replied to** (↩) or **forwarded** (→). Agenoras sets this mark on the server after sending, so other mail programs see it too, and it shows marks set by them. Open such an email and a small grey line above it says when and to whom you replied ("You replied on … – to …"). **View reply** (or **View forward**) opens your reply in its own window. Agenoras finds replies in your sent emails, including ones written in another program, once it has loaded the Sent folder; until then the line shows without the link.

**Links**: hover over a link in an email or feed article and its real address appears at the bottom left, with the domain in bold, so you can check where it leads before clicking. If the visible text names a different domain than the link actually goes to (for example "www.bank.ch" that leads to bank-login.example), a red warning says so: a typical sign of phishing. Right-click an email address in the text (a link or just written out) for **Write to …** and **Copy address**, which opens a new email from the account the email came to; right-click a web link for **Copy link**.

Buttons in the email header: **Reply**, **Reply all**, **Forward**, a reaction button (😊), **Archive**, **Delete**. Newsletters get an **Unsubscribe** button in the bar above the email, next to **Load images** (or in a bar of its own): it opens the newsletter's unsubscribe page (in your browser or the browser column, as set under **Open links**), or prepares the unsubscribe email if the newsletter only offers that. Agenoras takes the address from the newsletter's standard unsubscribe header, otherwise from a link in the text such as "unsubscribe" or "abmelden".

## Email files (.eml)

Double-click an `.eml` file on the desktop or in your file manager, or choose **Open with → Agenoras**: it opens in a mail window, also when Agenoras is already running. You can also drag `.eml` files onto the main window or a mail window (other files dropped on the main window still start a new email with them as attachments). An email attached to an email opens in Agenoras as well when you click it.

The email is shown like any other, with attachments, **Reply**, **Forward** (with its attachments) and **Print**. It isn't added to any account. To make Agenoras the default app for `.eml` files, choose it in your system's settings or in the file manager's **Open with** dialog (installed app; on Linux, Windows and macOS Agenoras registers itself for `.eml`).

## Import and export (.eml)

Emails can be saved to your disk as `.eml` files and `.eml` files can be added to a folder – both in the **Import / export** window. Open it from the gear menu (**Import / export emails**), by right-clicking selected emails (**Export as .eml …**) or by right-clicking a folder (**Import .eml files …**).

- **Export**: select the emails in the list first (Ctrl+click, Shift+click, Ctrl+A), choose a folder on your disk and click **Export**. Each email becomes its own file named by date and subject, exactly as the server has it, with attachments.
- **Import**: choose the target folder (any account and folder), click **Choose .eml files …**, pick one or more files and click **Import**. The emails are added as read, with their original date; on IMAP accounts they are stored on the server.

## Source of an email

To see who an email really went to and which way it took, click the **code button** (`</>`) above the email, press **Ctrl+U** or choose **Show source** in the right-click menu. The whole email appears as plain text in the column on the right: all header lines (To, Cc, Delivered-To, the Received chain, Return-Path …) and the content as the server has it. **Save** in the column stores it as an `.eml` file. This also works in an email opened in its own window and for opened `.eml` files.

## Right-click inside an email

Right-click anywhere in the text of an email for:

- **Reply** and **Reply all**
- **Reply only to** a single person in the conversation (sender, To or Cc)
- A row of **reactions** (👍 ❤️ 😂 😮 😢 🙏 🎉)
- With selected text: **Copy**, and **Translate → *language*** if the offline AI is on (see [Writing emails](Writing-Emails))

The translation opens in a small panel next to the text, with a **Copy** button. The target language is set under **Settings → AI → Default translation**.

## Reactions

Hover over the 😊 button (or right-click in the email) and pick an emoji. Agenoras sends it right away as a short reply mail to the sender, with the original message quoted below, so it works with every mail program.

Click on a sender or recipient name for more options: write an email, copy the address or name, or **Add as contact**.

## Selecting several emails

- **Ctrl+click** (Cmd+click on macOS): add or remove single emails
- **Shift+click**: select a range
- **Ctrl+A**: select all emails in the list
- **Esc**: clear the selection

Selected emails are highlighted, unread ones too. You can then drag them onto a folder or category, or use the right-click menu.

**Move to folder**: press **Ctrl+Shift+V**, click the folder button above the email or choose **Move to folder** in the right-click menu. Type a few letters of the folder name, pick it with the arrow keys and press **Enter**. This works for the selected emails or the open one, within one account.

## Right-click menu

Right-click an email (or a selection) to:

- Mark as read / unread
- **Mark as important** (star) or remove the star
- Assign or remove a **category**
- **Move to spam** or **Not spam – move to inbox**
- Archive, move or delete
- Open in a new window
- **Create rule …** from this email (see [Rules](Rules))
- **Pin** the email to the [pin sidebar](Main-Window#pin-sidebar) (subject and sender)
- **Create event from it** or **Create task from it**: opens a new event or task with the subject as title and the sender, date and text of the email as description. Nothing is saved until you click Save.

## Conversations

Click the conversation button in the list header (next to the filters) to group replies for the open account. The button is shown when a single account or folder is open and is switched on or off per account.

- A conversation shows as one row with its newest email and a counter. Click the counter to expand or collapse the older emails; an open conversation is lightly highlighted.
- The row is bold when its newest email is unread; unread older emails colour the counter instead.
- Dragging a collapsed conversation onto a folder moves all its emails.

Emails belong together when one answers another. Conversations are grouped per folder, so your own replies (in **Sent**) are not shown in the inbox. During a search and in **Important** and categories the list is not grouped.

## Deleting

**Delete** (or the **Del** key) moves emails to the trash. In the **Trash** folder, deleting removes them permanently after you confirm.

Deleted something by mistake? **Ctrl+Z** moves the emails back to the folder they came from. This also undoes moving, archiving and **Move to spam**, step by step for up to 20 steps, until you quit the app. Permanently deleted emails can't be restored.

## Filters and quick filter

The bar above the list filters the current folder:

- **All** or only **Unread** emails
- the paper clip: emails with an attachment; the star: **Important** (starred) emails
- **Filter …** narrows the list instantly by sender, recipient and subject. It only looks at the emails already loaded in this folder and doesn't search the message text. If nothing matches, click **Search everywhere for "…"** to run the full [search](Main-Window#search); when there are matches, the link below the list does the same. **Esc** clears the field.

Contacts, tasks and feeds have the same filter bar. To search all folders, accounts, appointments, contacts, tasks and feeds, use the [search in the title bar](Main-Window#search).

## Categories

Categories are colored labels for your emails, such as "Customer" or "Invoice".

- Create and edit them under **Settings → Categories**.
- Assign one by right-clicking an email or dragging emails onto the category in the sidebar.
- A category appears in the sidebar under **All inboxes** as soon as it contains emails. Click it to see all emails in that category, from every folder. Recent emails show at once; older ones that Agenoras has not stored locally are looked up on the server.

## Attachments

Click a PDF, image or text file to see it in a **preview panel** on the right of the window (also in an email opened in its own window); the eye on the attachment does the same. The panel has buttons to **open it with an app** and **save** it; **Esc** or **×** closes it. Click an image in the panel to switch between fitted and original size. Other files open with their app. If you prefer to open every attachment with its app, switch the preview off under **Settings → Writing & reading → Attachments**.

Right-click an attachment for **View**, **Save …**, **Open with app** and, with several attachments, **Save all**. **Save all** (also above the attachments) stores every attachment in a folder you choose. For your safety, executable files (such as `.exe` or scripts) are never opened directly; save them instead.

## External images

Images from the internet are blocked by default, because they can tell the sender that you opened the email. Click **Load images** to show them for this email, or **Always load from …** to trust this sender permanently.

## External senders

If you turn on **Mark external senders** (Settings → Writing & reading), emails from outside your own domains get an **External** tag in the list and a warning in the email. You can add more internal domains there.
