# Changelog Archiver — Review evidence

Evidence for Discord’s privileged-intent review of the Changelog Archiver application: a weekly snapshot of `#changelog`, posted as JSON to `#docs`.

Prepared 31 December 2026 · REX/M2EX Discord server · App ID `1556829846351515648`

## 1. Archive posts in `#docs`

Changelog Archiver reads the server’s designated `#changelog` channel and posts weekly JSON snapshots to `#docs`. The screenshot below shows the snapshots posted on 20 and 27 December 2026 (2,098 and 2,148 messages). The bot’s post has a short summary line and attaches the full JSON file.

![Discord screenshot of the REX/M2EX #docs channel showing two Changelog Archiver posts dated 20 and 27 December 2026. Each post has a summary line and a changelog JSON file attachment. The JSON previews are covered by panels reading "JSON preview redacted".](evidence/docs-archive.png)

**Discord — REX/M2EX → #docs.** Screenshot taken 31 December 2026. The inline JSON previews are covered because they contain archived message text and Discord user/message IDs; the attached files are the live archive exports. Only the bot and channel header are shown; no member usernames or avatars appear.

> The archive files are the real files posted by the bot. The redaction only covers the inline preview in this public evidence page; it does not alter what the bot posts in Discord.

## 2. What the archive contains

The JSON export has one object per message in the channel. Below is a redacted example of the field structure; the IDs, username and message text are placeholders, not real data.

```json
[
  {
    "id": 123456789012345678,
    "channel_id": 111111111111111111,
    "date": "2026-12-27T00:04:36.611000+00:00",
    "author_id": 222222222222222222,
    "author_name": "example-user",
    "reply_to_msg_id": null,
    "has_media": false,
    "attachments": [],
    "text": "Example changelog entry: fixed a crash in the campaign UI."
  }
]
```

The exporter also records optional fields when present: attachment filenames and media-type markers, reply/forward references, poll questions and answers, sticker names, and Discord system-event labels. It does not download attachment, image, video or voice contents.

Fields recorded by the exporter: message text · message ID · channel ID · timestamp · author ID + username · reply/forward references · attachment filenames and types · poll/event metadata.

## 3. Why Message Content is required

The archive is made of ordinary messages written by many different server members in `#changelog`. The bot must read their message text, identifiers, attachment metadata and reply/forward context. Without the Message Content intent, Discord returns the content, embeds, attachments and other gated fields empty when the bot fetches channel history, leaving the archive with only bare IDs and timestamps.

Slash commands can trigger an export, but they cannot provide the text of the historical messages the archive consists of. The bot does not read direct messages, member lists, presence, or any channel other than the designated `#changelog` channel. It does not use the content for moderation, advertising, profiling, or AI training.

## 4. Where it runs and how the data is kept

The app is installed in REX/M2EX with the permission of the server owner. It is also present in the operator’s own server, where it has no commands and does not read or post messages. Its weekly job stores JSON snapshots locally on the operator’s encrypted personal computer and posts copies to the access-controlled `#docs` channel. The archive is not public on the internet and is not sent to an AI or analytics service.

Read the public privacy policy: [PRIVACY.md](PRIVACY.md).
