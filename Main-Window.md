The buttons at the bottom of the sidebar switch between **Mail**, **Calendar**, **Contacts**, **Tasks** and **Feed** (only shown once you have added a feed); they always stay in place, only the list above them scrolls. A number next to **Feed** shows your unread articles, a number next to **Tasks** the tasks that are new since you last opened that view. **Settings** are in the gear menu at the top right.

- **Columns** can be resized by dragging their edges. Double-click an edge to reset it. Agenoras remembers window size, position and column widths.
- **My day** is a side panel with a small month calendar, today's and tomorrow's events, your tasks and, once you have added a feed, the newest unread feed articles. The buttons at its top show or hide each part. Open or close it with the panel button in the toolbar. Use **+ Event** to add an event. Type a title into **+ Create task** and press Enter: the task dialog opens with today as start date, where you choose the list and can change the dates.
- **Tray icon**: if background mode is on (see [General](Settings#general)), closing the window keeps Agenoras running in the tray. Right-click the tray icon to open the app, write a new email, create an event, task or contact, or quit.
- **Default email app**: Settings → General → *Default email app*. Then links like "Send email to …" on websites and in other apps open a new email in Agenoras, with recipient, subject and text already filled in.
  - macOS and Linux: click *Make default*.
  - Windows 10/11 doesn't let apps set this themselves: the button opens *Settings → Default apps*, choose Agenoras for *Email* (MAILTO) there.
- **About**: gear menu → **About Agenoras** shows the version and links to the wiki and bug reports.
- **Search**: the field in the title bar searches everything, see [Search](#search) below.
- **Pins**: the pin button next to the *My day* button shows the pin sidebar, see [Pin sidebar](#pin-sidebar) below.
- **Offline**: without an internet connection, an **Offline** sign appears in the title bar; emails in the outbox are sent once the connection is back.
- **Printing**: the printer button prints the open email (also in its own window), task, feed article or contact (with photo, all addresses and numbers, birthday and note); for an event it is the printer button at the top right of the event dialog. **Ctrl+P** does the same.
- **Printing an overview**: in Calendar, Tasks and Contacts, the printer button in the title bar (left of the gear) prints an overview: the shown calendar week as a list, day by day with times, places and calendars (hidden calendars are left out), the task list exactly as shown – same list, filter and groups, with a box to tick off on paper – or the contacts as shown (address book, filter) from A to Z with company, email and phone. If several contacts are selected, only those are printed; an open distribution list prints its members. **Ctrl+Shift+P** does the same; in the calendar **Ctrl+P** prints the week too. A preview shows the pages first: choose **A4** or **Letter** and **Portrait** or **Landscape**, then **Print …** opens the system print dialog (printer, copies, pages) or **Save as PDF** saves the pages as a file. The printout has a heading with the important details (sender, recipients and date of an email; due date and progress of a task; time, place and attendees of an event) and page numbers at the bottom. External images are only printed if you loaded them in the email; nothing is fetched from the internet for printing.
- **Problems**: when a connection to a mail, calendar or contacts server fails, a warning sign appears in the title bar, with the number of new problems. Click it to see what went wrong. The log contains errors only, and only lasting ones: once the account works again, its entries disappear by themselves (and the sign too, if nothing else is left). You can **Copy** it (e.g. for a bug report) or **Clear** it. See also [Troubleshooting](Troubleshooting).

## Pin sidebar

Pinned tasks, feed articles and emails appear in their own column on the right of the main window, in every view, so you can keep them in sight while you read mail or work in the calendar.

- Pin a task with right-click → **Pin** or the pin button on the right; pin a feed article with right-click → **Pin** or the pin button in the article.
- Emails can be pinned too (right-click → **Pin**). Their card only shows the subject and the sender; **Open email** opens the email in its own window. Emails of private (PIN-protected) accounts can't be pinned.
- Click a card's title to fold it open or closed; open, it shows the whole text. **×** on the card unpins it. Email addresses in the text are links: click one to write to that person.
- The pin button in the title bar (with the number of pins) shows or hides the column, the pins are kept. When you unpin the last card, the column closes by itself.
- Pinned tasks update when you change them. Feed articles are pinned with their full text; **Open in browser** opens the original.

## Search

The search field in the title bar searches everything: emails (full text on the server), appointments, contacts, tasks and feed articles. Press **Ctrl+K** or **Ctrl+F** to jump into it from anywhere. As soon as you type, the search page opens:

- **Results** (left): **All**, **Mails**, **Appointments**, **Contacts**, **Tasks** and **Feeds**, each with its number of hits. Click one to see only that kind.
- **Mails from** (left): all accounts or a single account. Emails are always searched in all folders.
- The hits are in the middle, an email opens in the preview on the right. Appointments, contacts, tasks and feed articles open in their own view; click into the search field again to get back to the hits.
- The **All**, **Unread**, attachment and star buttons above the hits filter the email results.
- **Local first**: for accounts with an offline copy (**Available offline**, see the account settings) Agenoras searches only that copy, which is instant and works without internet. For accounts set to **All emails** that is everything. With a shorter period, **Also search on the server (older emails)** above the hits asks the server too. Accounts without an offline copy are always searched on the server as well.
- Many hits: all are listed; the list shows 300 at a time and adds more as you scroll down.
- **Search by date**: type a date such as **12.3.2024**, **12.3.** (this year), **2024-03-12** or **12/3/2024**, or a month such as **March 2024** or **Mar 24**. You get the emails of that day or month, plus emails that contain the text.

**Years**: the hits show their date with the year. Under **Year** on the left of the search page, the years of the hits are listed with their number; click one to see only the hits of that year (emails, events, tasks and feed articles; contacts have no date and stay). **All years** shows everything again; a new search starts with all years.

**Search folders**: click **Save as search folder** on the left of the search page to keep the search (with the account chosen under **Mails from**) in the sidebar of the mail view, below the categories. Clicking it runs the search again, so it always shows the current hits; nothing is copied. Right-click a search folder to **Rename** or delete it.

Click **×** in the search field or press **Esc** to close the search and return to where you were.
