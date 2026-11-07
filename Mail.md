## Folders and inboxes

The sidebar shows **All inboxes** (a unified inbox for all accounts) and below it a folder tree for each account, with unread counts. Click the arrow next to a folder to expand or collapse it; Agenoras remembers your choice.

New mail arrives live without refreshing. To check manually, press **F5** or **Ctrl+R**. A folder first shows its newest 50 emails; scroll to the end of the list and the next older ones load (from the offline copy at once, if the account has one, otherwise from the server). They stay in the list until you open another folder.

Right-click a folder for:

- **Mark all as read** – every folder
- **Empty trash** – the trash folder, after you confirm; this deletes the mails permanently
- **Move all to trash** – the spam folder, after you confirm

## Reading mail

Click an email to show it in the reading pane. **Double-click** opens it in its own window.

An opened email counts as read after 3 seconds, so quickly clicking through the list doesn't mark everything as read. You can change this to **Immediately**, another delay or **Only by hand** under **Settings → Writing & reading → Mark as read**.

In the list, an arrow next to the date shows emails you have **replied to** (↩) or **forwarded** (→). Agenoras sets this mark on the server after sending, so other mail programs see it too, and it shows marks set by them. Open such an email and a small grey line above it says when and to whom you replied ("You replied on … – to …"). **View reply** (or **View forward**) opens your reply in its own window. Agenoras finds replies in your sent emails, including ones written in another program, once it has loaded the Sent folder; until then the line shows without the link.

**Links**: hover over a link in an email or feed article and its real address appears at the bottom left, with the domain in bold, so you can check where it leads before clicking. If the visible text names a different domain than the link actually goes to (for example "www.bank.ch" that leads to bank-login.example), a red warning says so: a typical sign of phishing. Right-click an email address in the text (a link or just written out) for **Write to …** and **Copy address**, which opens a new email from the account the email came to; right-click a web link for **Copy link**.

Buttons in the email header: **Reply**, **Reply all**, **Forward**, a reaction button (😊), **Archive**, **Delete**. Newsletters get an **Unsubscribe** button in the bar above the email, next to **Load images** (or in a bar of its own): it opens the newsletter's unsubscribe page (in your browser or the browser column, as set under **Open links**), or prepares the unsubscribe email if the newsletter only offers that. Agenoras takes the address from the newsletter's standard unsubscribe header, otherwise from a link in the text such as "unsubscribe" or "abmelden".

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

Click an attachment to open it, or use **Save** to store it. For your safety, executable files (such as `.exe`) are never opened directly; save them instead.

## External images

Images from the internet are blocked by default, because they can tell the sender that you opened the email. Click **Load images** to show them for this email, or **Always load from …** to trust this sender permanently.

## External senders

If you turn on **Mark external senders** (Settings → Writing & reading), emails from outside your own domains get an **External** tag in the list and a warning in the email. You can add more internal domains there.
