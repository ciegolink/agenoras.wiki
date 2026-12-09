Click **New email** in the sidebar. The compose window opens: by default as a separate window, or as a fixed popup over the main window (Settings → Writing & reading → **Compose**). The popup can't be moved; it stays in the middle of the main window, which is darkened behind it.

The toolbar shows icons only; hover over an icon to see what it does.

## Recipients

Type a name or address into **To**, **Cc** or **Bcc**. Agenoras suggests addresses from your contacts and people you have emailed before. Use the arrow keys and **Enter** or **Tab** to pick one. Separate several recipients with **Enter**, a comma or a semicolon. **Backspace** in an empty field removes the last recipient. Type the name of a [distribution list](Contacts#distribution-lists) to add all its recipients at once.

If an address should not be used any more, for example because someone has changed companies, hover over the suggestion and click **Don't use**, or select it with the arrow keys and press **Shift+Delete**. The address is then no longer suggested and is not accepted as a recipient, even when you type it or use **Reply all**. Emails from that address still arrive. You find the list under **Settings → Writing & reading → Addresses not to use**, where you can remove an address again.

Right-click a recipient for **Add as contact** (only for addresses not yet in your address book; the main window opens a new contact with name and address filled in), **Copy email address** and **Edit**, which puts the recipient back into the field so you can fix a typo. Double-clicking a recipient also edits it.

## Sender

Choose the sender address under **From**. When you reply, Agenoras automatically picks the address the email was sent to – also a [dynamic alias](Settings#senders--signatures) that matches a pattern you set. Aliases are set up under **Settings → Senders & signatures**.

## Text and formatting

The editor works like a word processor: paragraph styles, **bold** (Ctrl+B), *italic* (Ctrl+I), underline (Ctrl+U), strikethrough, text color, lists, links (Ctrl+K) and **Clear formatting** (Ctrl+\\): it turns the selected text back into plain paragraphs, without bold, colours, headings, lists or quotes. In a list, **Tab** makes an item a sub-item and **Shift+Tab** moves it back. Text you paste from other programs is cleaned up automatically.

**Images** can be inserted with the image button or by dragging them onto the text (max. 5 MB each).

## Attachments

Click **Attach file** or simply drag files into the window. All attachments together can be up to 25 MB.

Click an attachment to see it in the preview panel on the right (PDFs, images and text; other files show buttons to open or save them). Right-click an attachment for **View**, **Open with app** and **Remove**.

## Priority

Set the priority to **High**, **Normal** or **Low**. Recipients see high-priority emails marked as important.

## Templates

Click the template button to insert a saved template, or **Save as template** to save the current email for later. Templates are managed under **Settings → Templates**.

## Writing with the offline AI

If the offline AI is switched on (**Settings → AI**), the compose window has these extra buttons:

- **Generate text** (✦): describe in a few words what the email should say, e.g. "accept, Tuesday 10 am works, ask about parking", and press **Generate text** or **Ctrl+Enter**. The AI writes a draft that you can **Insert into mail** or **Regenerate**. When replying, it knows the email you are answering and writes in its language, even if your description is in another language. If a signature is in the email, the AI leaves out the closing and your name.
- **Suggest a subject** (✦ next to the subject): three suggestions based on your text.
- **Proofread**: checks spelling, grammar and punctuation of your own text above the signature (not the signature or the quoted email); with a selection only the selection. The small model goes sentence by sentence, which keeps it accurate; Ministral 3 8B reads whole paragraphs. A panel above the text shows the progress, then every correction with the old words struck through and the new ones highlighted. After the AI, the spell checker looks at the words that are still unknown; its suggestions are listed as **Dictionary** and are unticked at first, because names and jargon are often unknown to it. Tick or untick what you want and click **Apply** – only then the text changes. **Ctrl+Z** undoes it.
- **Translate**: select text and click the translate button. It is replaced by its translation into your default language (Settings → AI). **Ctrl+Z** undoes it.

Generating takes about 5–20 seconds. The AI is small and can make mistakes – always read the text before sending.

## Sending to many people individually: placeholders

You can write one email and send a personal copy to each recipient:

1. Add all recipients in **To**.
2. Insert placeholders with the placeholder button, for example `Hello {{FirstName}},`.
3. Click the arrow next to **Send** and choose **Send individually**.

Each recipient then gets their own email with the placeholders filled in from your contacts. Cc and Bcc are ignored in this mode.

| Placeholder | Is replaced by |
|---|---|
| `{{FirstName}}` | First name |
| `{{LastName}}` | Last name |
| `{{Name}}` | Full name |
| `{{Company}}` | Company |
| `{{Email}}` | Email address |
| `{{Date}}` | Today's date |

The German placeholders (`{{Vorname}}` etc.) work as well.

## Sending and undo

Click **Send →** or press **Ctrl+Shift+S**. If an undo delay is set (Settings → Writing & reading → **Sending**, 0–5 seconds), you can click **Undo** (or press Esc / Ctrl+Z) during that time to stop the email and keep editing.

After that the compose window closes right away and the email goes to the **Outbox**, which appears in the sidebar below *All inboxes* while something is in it. It is sent from there in the background, for all accounts; with "individually to each" you see how many are out already. Once the server has the email, it leaves the outbox and you hear the sent sound.

If sending fails (e.g. no connection, server refuses), the email stays in the outbox with the reason, also after a restart. When the internet connection comes back, Agenoras sends failed emails once more by itself. You can also **Send again**, **Edit** it (it opens in a compose window again, with text, recipients and attachments) or **Discard** it. If you quit Agenoras while an email is still being sent, it asks first; the email stays in the outbox either way.

If you close the compose window without sending, Agenoras asks whether you want to discard the draft.
