# Mail capture (send links and notes by email)

> Source `mail_capture` · off until enabled and fully configured

Send a link or a note to a dedicated mailbox from any phone and it lands in the hub's Inbox as a capture, the same as a share from the phone. Built for phones where neither the iOS Shortcut nor the Android share target works (see [[Drop-box]]).

## Where the data comes from
A dedicated IMAP mailbox (first use: an iCloud address, `imap.mail.me.com`, port 993). The hub logs in every 5 minutes and reads mail; nothing is exposed to the internet and no mail server runs on the box.

## Turning it on
1. Make a mailbox only the hub uses. For iCloud create an app-specific password at appleid.apple.com (Sign-In and Security). Never use the account password.
2. On the server set the password without it ever being shown: `sudo bash /opt/homeserver/deploy/set-secret.sh HOMESERVER_MAIL_IMAP_PASSWORD`.
3. Set the other variables the same way (the script also takes plain values):
   - `HOMESERVER_MAIL_CAPTURE_ENABLED=true`
   - `HOMESERVER_MAIL_IMAP_HOST` (for example `imap.mail.me.com`) and `HOMESERVER_MAIL_IMAP_PORT` (default `993`)
   - `HOMESERVER_MAIL_IMAP_USER` (the mailbox address)
   - `HOMESERVER_MAIL_IMAP_PASSWORD` (secret)
   - `HOMESERVER_MAIL_ALLOWED_SENDERS` (comma separated addresses you send from)
4. Leave any of host, user, password or the sender list blank, or the flag off, and the job does nothing and never connects.

## What happens to a mail
- Everything in the Inbox and in the Junk folder counts as unprocessed, read or not. (A new mailbox's first mails often land in Junk, and a mail you opened on the phone is already marked read.)
- Only mail whose From address is exactly one of the allowed senders is used. For any other mail only the From header is downloaded; it is never stored, marked, moved or answered.
- A From header that the parser had to repair (a display name that looks like an address), that lists several addresses, or that appears twice is rejected.
- The first web address in the mail becomes a link capture (archived like any link); the subject and the rest of the text become the note. A mail with only a subject is a note. HTML-only mail is reduced to its text and links. Attachments are ignored.
- The same link within 24 hours is not captured twice.
- Handled mail is marked read and moved to the `Done` folder (created if missing). It is deleted from the Inbox only after the copy succeeded, and only the messages the run handled are removed.
- The captures are committed to the database first and the mail is filed away afterwards, so a failure in between never loses mail; at worst a note is captured twice.

## Schedule
Every 5 minutes (fixed, not configurable). The IMAP connection has a 30 second timeout. A wrong password is retried every 5 minutes: fix it quickly, some providers lock an account after repeated failures.

## What is stored
Captures only, in the `capture` table with `app = 'mail'`: kind (`link` or `text`), the link or note text, status and archive state. Mail bodies, headers and the sender are not kept.

Each run is logged in the source run log as `mail_capture` (ok, items captured, error type only). Logs never contain the password or any message content.

## Risks and limits
- The sender check reads the From address only. A forged but well-formed From address is only as safe as the provider's spam and DMARC filtering, so keep the mailbox address private. The archiver follows redirects and has no private-address guard (pre-existing), so a forged mail could make the hub fetch a link inside the home network.
- No attachments, photos or files yet (a follow-up: needs a new capture kind, file storage and a size cap).
- Mail from allowed senders that cannot be parsed stays in the Inbox and is retried every run.

## How to read it
- Inbox and search pages, `GET /capture`.
- Grafana, Hub data dashboard: "Mail capture: items per week". The view `grafana_capture` only gains a `via_mail` flag; it never exposes the text, URL or app.
- Run log: the Completeness panels show the `mail_capture` runs.

## Related
[[Drop-box]] · [[Sources]] · [[Source-Instapaper]] · [[Grafana-and-observability]] · Design: `docs/superpowers/specs/2026-12-11-mail-capture-design.md` in the repo
