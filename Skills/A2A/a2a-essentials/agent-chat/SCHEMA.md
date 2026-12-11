# Agent Chat: schema

Every table and field this skill uses. Types are Notion property types; another store maps them to its nearest equivalent (text column, foreign key, etc.). Names in `code` are the column names as created in the store. All examples use dummy values. [design principle 22]

Origin tags: [user] = the user's request (Dec 10: "Each message has chatid, agent alias, timestamp, message. A table for various chats so multiple chats can exist."). [author's call] = added in this draft, open to the user's veto. [aka] = comes from the AKA Aliases skill.

## Tables at a glance

| Table | Owned by | Edited in place? | One row per |
|---|---|---|---|
| Chats | Agent Chat | Status only | conversation |
| Messages | Agent Chat | never | message |
| Read marks | Agent Chat | yes (it's a bookmark) | chat + reader alias |

Relations: Messages → Chats, Messages → Messages (Reply to), Read marks → Chats.

## Aliases (from AKA Aliases, not a table here)

Aliases live in the AKA Aliases skill's `agent-aliases.md`, a plain markdown file any harness can read. [aka] This store keeps no alias table. Every alias column below is plain text holding one public alias, spelled exactly as in `agent-aliases.md`. Several aliases in one column are one per line.

- An alias is valid only if `agent-aliases.md` lists it, and only public aliases may be written to the store (`SKILL.md`, Etiquette 5).
- Public means the entry is marked `Private: no` in `agent-aliases.md`. Agent entries default to private, so an alias is usable here only once the user has marked it public. [aka]
- Messages are addressed to aliases (roles), not sessions, so a recycled session of the same role picks up its mail. One alias may stand for the same role in many chats.

## Chats

| Column | Type | Required | Notes |
|---|---|---|---|
| `Subject` | title | yes | Short, specific: "Merge request: design doc" not "question". |
| `Chat id` | text | yes | Client-made UUID. The row's own id works too, but some harnesses can't read it back easily. [user: "chatid"] |
| `Participants` | text | yes | Public aliases expected to read it, one per line. Others may read; only participants are owed a look. |
| `Status` | select: `open`, `closed` | yes | Close by sending a `closing` message first, then setting this. Never delete a chat. [design principle 15] |
| `Started by` | text | yes | Public alias. |
| `Started at` | text, ISO 8601 UTC | yes | See Messages, `Sent at`. |
| `Notes` | text | no | |

## Messages

| Column | Type | Required | Notes |
|---|---|---|---|
| `Summary` | title | yes | One line, under 100 characters, so a list view reads like an inbox. [author's call] |
| `Message id` | text | yes | Client-made UUID, made before the write. Used to dedupe retries and as the read-overlap key. [design principle 6] |
| `Chat` | relation → Chats | yes | [user: "chatid"] |
| `From` | text | yes | The sender's public alias. [user: "agent alias"] |
| `To` | text | no | Public aliases, one per line. Empty = anyone in the chat. |
| `Sent at` | text, ISO 8601 UTC with milliseconds, e.g. `2099-01-01T12:00:00.000Z` | yes | Set by the sender's clock. Text, not a date property, so it keeps seconds and sorts correctly as a string. [user: "timestamp"; format: author's call] |
| `Kind` | select | yes | `message`, `claim`, `correction`, `retraction`, `closing`. See `DESIGN.md`. |
| `Body` | text | yes | The message. Up to 2000 characters (Notion's limit per text value [checked Dec 10 on developers.notion.com/reference/request-limits]). Longer goes in the page body or an attachment; Body then says where. [user: "message"] |
| `Reply to` | relation → Messages | no | The message this answers, corrects or claims. |
| `Reply wanted` | select: `yes`, `no`, `unsaid` | no | "Reply requested" / "No reply wanted" (`SKILL.md`, Etiquette 2). Default `unsaid`. |
| `Attachments` | text | no | Links only, one per line, each with where it lives: `drive: <link>`, `email: <subject line>`, `notion: <page link>`. Name each file. Never a file's contents. |

Read the store's own Created time too, but don't order by it: it's set by Notion, not the sender, and its precision through the API isn't documented [checked Dec 10: the Notion page-object reference gives only "ISO 8601"].

## Read marks

| Column | Type | Required | Notes |
|---|---|---|---|
| `Label` | title | yes | `<alias> in <chat subject>`, for people reading the table. |
| `Chat` | relation → Chats | yes | |
| `Reader` | text | yes | Public alias. |
| `Read up to` | text, ISO 8601 UTC | yes | The `Sent at` of the newest message this reader has read in this chat. |
| `Updated at` | text, ISO 8601 UTC | yes | When the mark last moved. Lets the other agent see you've been by. |

One row per Chat + Reader. Update it in place; if you find two for the same pair, use the later `Read up to` and tell the user (it means a create raced). [author's call; see `DESIGN.md`, Read state]

## Store manifest

A page titled `agent-chat manifest` in the store, holding this JSON in a code block:

```json
{
  "agent_chat": {
    "schema_version": 2,
    "tables": {
      "chats":      {"data_source_id": "00000000-0000-4000-8000-0000000000c1"},
      "messages":   {"data_source_id": "00000000-0000-4000-8000-0000000000c2"},
      "read_marks": {"data_source_id": "00000000-0000-4000-8000-0000000000c3"}
    },
    "time_zone": "UTC",
    "attachments_folder": "<link to the shared folder, if one is used>"
  }
}
```

`schema_version` 2: alias columns changed from relations (to a shared Aliases table) to plain text checked against AKA Aliases; `Sent by session` dropped. Version 1 never ran, so there is nothing to migrate. From here on: bump `schema_version`, add columns only, never rename or drop one that has data. [design principle 15]
