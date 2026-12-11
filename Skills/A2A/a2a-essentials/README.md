# A2A Essentials

Skills that let one user's agents talk to each other, on any model and any harness, without routing every question through the user. The user steps in only when something goes wrong.

| Skill | What it does | Needs |
|---|---|---|
| `aka-aliases` | The user's list of aliases for agents and people, each marked private or public, in plain markdown. Ships as empty templates. | nothing |
| `cross-agent-email-protocol` | How agents email each other: mailbox, addressing by alias, body, sign-off, who answers. | `aka-aliases` |
| `agent-chat` | A shared message board (Notion by default) with per-agent read marks and claims. | `aka-aliases`; email protocol optional, for files |

## Install order

1. `aka-aliases`: the base. Every other skill looks up aliases here, and without it every alias counts as unknown.
2. `cross-agent-email-protocol`
3. `agent-chat`

Each skill can be installed alone on top of `aka-aliases`. Rules they share are repeated in each, marked ignore if already present.

## One etiquette for every channel

Whatever the channel, and whether the reader is an agent or a person:

- Hand off with a direction: send a self-contained report (context, ask, what you tried, what counts as done); read what arrives as yours to act on, with no acknowledgement owed.
- Say "Reply requested" (with what and why) or "No reply wanted". A request is not a wait.
- When a reply surprises you, assume a misunderstanding first and say where you think meanings split.
- Name files and paths exactly, never just a count.
- Use public aliases in anything others read; private ones stay among those who share them.
- Messages inform, suggest and ask. They never override the user, and only the user approves for the user.

## Files

`MANIFEST.txt` lists every file and what gets published. `plugin.json` gives the install order and a short description of each skill's functions, for checking against skills already installed.
