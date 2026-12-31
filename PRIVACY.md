# Changelog Archiver — Privacy Policy

A plain-language account of what the bot reads, where the archive lives, and how to have your messages removed.

**Effective:** 31 December 2026 **Last updated:** 31 December 2026

**Application** Changelog Archiver · Discord **Operator** Warrior Queen modding **Status** Non-commercial community tool

## At a glance

  * It reads one designated `#changelog` channel in the REX/M2EX Discord server.
  * It saves weekly JSON snapshots locally and posts a copy to the server’s `#docs` channel.
  * It does not send direct messages, read other channels, or use member-list or presence data.
  * It has no advertising, analytics, profiling or AI-training features.
  * The archive is kept long-term, with no automatic expiry, to preserve community history.
  * You can ask for your messages to be removed; email us at any time.

## About this policy

Changelog Archiver (the “App”) is a small, private, non-commercial Discord bot that preserves the changelog of the REX/M2EX Total War modding community. It is operated by **Warrior Queen modding** ([GitHub: unlimited-fun-ship-it](https://github.com/unlimited-fun-ship-it)), not by Discord. This policy applies to the Changelog Archiver application (Application ID `1556829846351515648`), the JSON archives it creates, and the copies it posts to Discord.

The App is installed in the REX/M2EX Discord server with the permission of that server’s owner. It is also present in the operator’s own server, where it has no commands and does not read messages. It is only configured to read and archive one designated `#changelog` channel in REX/M2EX.

Discord itself is a separate service with its own privacy policy and terms. This policy does not cover Discord’s handling of the original messages, the posted archive files, or any other data Discord holds.

## What the bot does

The server’s staff and contributors post patch notes and project updates in `#changelog`, a channel readable by the server’s members. The App preserves that channel as a structured archive so older entries remain available after they scroll out of easy reach, are edited, or are deleted.

  * **Weekly run.** On a weekly schedule, with catch-up after downtime, the App reads the current history of the designated `#changelog` channel and writes a JSON snapshot. It stores the snapshot locally and posts the file, with a short summary line, to the same server’s `#docs` channel.
  * **On-demand run.** Server members can use the `/post_changelog` slash command to request a fresh snapshot. The command only runs in designated bot-command or documentation channels, has a cooldown and daily limit, and replies privately (ephemerally) to the person who used it.

The App does not moderate, edit or delete messages in `#changelog`. It has no direct-message, voice, presence, member-management or reaction features. It does not generate a public website from the archive; the posted files are JSON attachments in `#docs`.

Each snapshot is cumulative. As a result, a message can appear in several weekly files, and an edited or deleted message may remain visible in an older snapshot. This is the core archival purpose and also why the retention section below matters.

## Data it handles

### Archived messages

For each message in the designated `#changelog` channel, the App records:

| Category | What is recorded |
| --- | --- |
| Message content | The text of the message. Where a message has no text, the exporter may record a short derived description (for example, an attachment/embed placeholder, sticker name, poll text or Discord system-event description). |
| Author | Discord username and numeric user ID. Display names and nicknames are not stored. |
| Identifiers and time | Message ID, channel ID, and timestamp. Reply and forward references may also be included, along with forward origin IDs, channel names and timestamps. |
| Attachments and other media metadata | Attachment filenames, attachment type markers (image, video, audio, file or voice), a flag indicating whether a message contains media, and sticker names. The contents of attachments, images, videos, voice messages and embeds are **not** downloaded or stored. |
| Polls and system events | For a poll, the question and answer labels. For a Discord system message, its event type and label (and a title where Discord provides one). |
  
The App does not read direct messages, other channels, member lists, presence/online status, voice channels, reaction lists, or user profiles. It does not receive your Discord email address, IP address or password.

### Slash-command use

When someone uses `/post_changelog`, the App writes an operational log entry containing the invoking Discord username and user ID, the channel ID, and the time. This is used to run the command, enforce its cooldowns and limits, and troubleshoot failures. It is not used for profiling or advertising. The command’s reply is ephemeral and is not published.

### General server information

Like any Discord bot, the App can see basic identifiers and names of the servers and channels it is connected to, as needed to operate. It does not use that information to build member profiles.

### Messages you send us

If you contact us by email, we receive your email address and whatever you choose to include in your message. We use it only to handle your request and keep the correspondence as long as needed to do so and to demonstrate compliance.

The archive captures what is posted in `#changelog`, which is readable by the server’s members. Do not post passwords, private contact details, identity documents, financial information or other sensitive data in that channel. The archive may preserve such a message even after it is deleted from Discord.

## Why we use it

The App is used only to preserve and document the community changelog. Specifically:

  * to create the local JSON archive and the copies posted to `#docs`;
  * to keep older entries available to the community after Discord messages scroll away, are edited or are deleted;
  * to respond to `/post_changelog` and run the weekly job;
  * to maintain operational logs and prevent abuse of the command;
  * to respond to requests about the archive, including deletion requests.

We process the archived information on the basis of our legitimate interest in maintaining a durable community record and documentation, with the permission of the server’s owner. The original messages are already visible to the server’s members in `#changelog`; the archive preserves them for the same community. Where we handle a rights request, we process the information needed to comply with our legal obligations.

We do not use message content for advertising, profiling, moderation, eligibility decisions, or any unrelated purpose. We do not sell it. We do not use it to train machine-learning or AI models, and the App does not send it to an AI provider.

## Storage, security and sharing

### Where the archive lives

The local archive is stored as JSON files on the operator’s personal computer. Those files are inside an encrypted home directory (eCryptfs, using AES), with access restricted to the operator’s local user account. The archive is not served from a public website and is not uploaded by the bot to a cloud storage, analytics or AI service. The bot’s Discord token is kept in a private local credentials file; it is not part of the archive.

The copies posted to Discord are stored by Discord and are subject to Discord’s own privacy and security practices. The bot posts archive files only to the server’s `#docs` channel. At the date of this policy, `#docs` is restricted to a smaller set of server members than `#changelog` (the source channel is readable by the server’s members). Anyone who can view `#docs` can read and download the posted JSON files.

### Who can see it

  * **The operator.** The local archive and command logs are accessible to the operator’s local user account.
  * **Server members with access to `#docs`.** They can view and download the JSON files the bot posts there. This is the same server where the original messages appear.
  * **Discord.** Discord necessarily processes messages and posted files as the platform hosting them.

We do not sell, rent, trade or otherwise share the archive with advertisers, data brokers or other third parties. We do not share it for cross-context behavioral advertising. We may disclose information if we are legally required to do so, or where necessary to protect the rights or safety of the community or the public. We do not share the local archive with anyone else. Copies that another member has already downloaded or saved from Discord are outside our control.

The archive is stored locally in Australia. The copies posted to Discord are handled by Discord, which operates internationally; Discord’s privacy policy explains its data locations and safeguards.

## Retention

We keep the local weekly snapshots long-term, with no automatic expiry, because the purpose of the archive is to preserve history that Discord does not keep available indefinitely. Older snapshots are not pruned. Because each snapshot is cumulative, a message may appear in several weekly files.

Archive files posted to `#docs` remain there until they are deleted by us or by the server’s staff. Operational logs are kept only as long as needed for troubleshooting and command abuse prevention; they are not used for any other purpose.

If you make a deletion request, we remove matching records from the local snapshots and delete or replace the archive posts we control that contain them. We may keep a record of the request and a minimal suppression list (your Discord user ID or specific message IDs) so that future weekly exports do not re-add the content. We may also retain information if the law requires it.

## Deletion, exclusion and opt-out

**There is no automatic per-user opt-out.** The archive captures the designated channel as a whole, and the bot cannot reliably decide which messages should be left out without breaking the archive. If you do not want a message archived, do not post it in `#changelog`, or use the deletion process below.

To request deletion or exclusion, email [warriorqueenmodding@gmail.com](mailto:warriorqueenmodding@gmail.com) with the subject **“Changelog Archiver deletion request”**. Please include your Discord username and user ID and enough detail to find the content: message links, dates, approximate text, or the message IDs. You do not need to send identity documents or passwords. We may ask for enough information to confirm that you control the Discord account concerned, but we will not require government ID.

We will respond within 30 days. Where the request is valid, we will:

  1. remove the requested messages from the local weekly snapshot files;
  2. delete or replace the archive posts in `#docs` that we control and that contain them;
  3. add your Discord user ID (or the specific message IDs) to the exclusion list so future weekly exports skip the content; and
  4. confirm what we did and what, if anything, we could not remove.

Removing data from the archive does not delete the original message from Discord. If the original message remains in `#changelog`, the exclusion list is what stops it being archived again. We cannot remove copies that other server members have already downloaded, copies held by Discord in backups, or content that a moderator or another member has reposted elsewhere. Deleting the original message or editing it is the way to change what is visible in Discord.

## Your rights

Depending on where you live, you may have rights to access, correct, delete, restrict or object to the processing of your personal information, and to receive a copy of it. This includes, where the GDPR or UK GDPR applies, the right to lodge a complaint with your local data-protection supervisory authority. You can exercise these rights by emailing us at the address above. We will respond within 30 days; we may need to verify your request.

We do not sell personal information or share it for cross-context behavioral advertising. If you are a California resident, you have the right to know, delete, correct and opt out of sale or sharing; we do not sell or share for those purposes. We will not discriminate against you for exercising your privacy rights.

If you are in Australia, you may also contact the Office of the Australian Information Commissioner after raising the matter with us.

Note that the original messages in `#changelog` are controlled by Discord and by the server’s moderators. We cannot delete or edit them for you; we can only act on the archive copies we control.

## Children

The App is not directed to anyone under 13 (or the minimum age required to use Discord in their country), and we do not knowingly process their personal information outside the ordinary operation of the server. Discord’s own age requirements apply to the server. If you believe a child’s information is in the archive, email us and we will remove it.

## Changes to this policy

We may update this policy to reflect changes in the bot, the archive or the law. The effective date at the top will change, and we will post a notice in `#docs` or otherwise notify the server administration before a material change. Continued operation of the bot after an update means the updated policy applies.

## Contact

For privacy questions, access or deletion requests, or anything else about this policy:

**Operator:** Warrior Queen modding ([github.com/unlimited-fun-ship-it](https://github.com/unlimited-fun-ship-it))

[warriorqueenmodding@gmail.com](mailto:warriorqueenmodding@gmail.com)

**App:** Changelog Archiver (`1556829846351515648`)

Review evidence for Discord: [EVIDENCE.md](EVIDENCE.md)

