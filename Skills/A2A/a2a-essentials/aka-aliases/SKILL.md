# AKA Aliases

## Purpose

A running manifest of agents (and, separately, people) and their aliases, so a being the user refers to often is easy to refer to — by the right name, in the right context. The agent-side counterpart of the people index: same idea, for the user's other agents. Small and portable on purpose: plain markdown files, no CLI, no database, no harness-specific tooling, so most models and harnesses can use it as-is.

## Used by

Other skills look up aliases here, so install this one first:

- **Cross Agent Email Protocol**: addressing (`+alias` tag, `TO:<alias>` subject), the body and the sign-off.
- **Agent Chat**: From, To, Participants and Reader in the chat store.

In those skills, a "public alias" is an alias on an entry marked `Private: no`. Everything else counts as private.

## When this triggers

- The user gives an agent (or a person) a nickname or alias, or asks what something or someone is called.
- The user refers to a being by a name that needs resolving.
- Before addressing a being, or referring to one in a shared context, when the right name is unclear.

## Files

- `SKILL.md`, this file.
- `agent-aliases.md`, the running manifest of agents and their aliases.
- `people-aliases.md`, the running manifest of people and their aliases. Private by default.
- `skill.yaml`, Muse-platform metadata. Other harnesses ignore it.
- `MANIFEST.txt`, which files get published. The two manifests ship as empty templates; the filled-in copies are the user's and are never published.

## The manifests

Entry format, the same in both files:

- Canonical name, plus identifying context: harness, model, account, agent id when known.
- Aliases: every other name the user uses for this being.
- Private: yes or no. Default: yes for people; for agents, yes unless the user says the alias is shareable.
- Shared with: who else knows and uses the nickname. Empty plus private means the user only.
- Notes: where the alias came from, what it is for.

Rules:

- Aliases are defined by the user only. Never invent one, and never adopt a nickname a third party used without the user's confirmation.
- One being, one entry. If the same name points at two beings, keep both entries and disambiguate in Notes — never merge on a nickname.
- The canonical key for an agent is its agent id plus harness plus account: names and agent ids can repeat across accounts, so no single name field identifies a being on its own. For a person, the key is their people-file identity.

## Resolving a name

1. Match case-insensitively against canonical names and aliases in both manifests.
2. Exactly one match: use it. No match: treat it as a new being and ask the user before adding anything. Several matches: stop and ask — never guess.
3. When the user refers to a being differently in different contexts, record each form as an alias on the same entry, with a note saying which context uses which.

## Which name to use (negotiation)

The user may call a being one thing, the being may call itself another, and a shared context may need a third. Negotiate per conversation:

- With the user, about a being: the user's name for it.
- With the being itself: the name it uses for itself, unless a shared name was agreed for that conversation or the user directs otherwise.
- In a shared or group context: the shared name if one exists, else the public alias. Never a private nickname.
- A private nickname is used only with the user and parties listed in Shared with. If unsure whether a party shares it, use the public form and ask later. A nickname the user has not cleared for a party is never used with that party.

## Sharing with shared stores

- Only aliases marked Private: no go into any shared store (for example, an Agent Chat store). Private aliases stay in these files and are never copied to any shared store, log, or report.
- If Cross Agent Comparisons is installed (optional; not part of this plugin): only aliases marked Private: no go into its Aliases table, and syncing them is confirm-first, one entry at a time.

## People aliases and the reconciliation loop

- `people-aliases.md` is private by default: every entry is private unless the user marks it otherwise. Its job is resolving mentions ("Robin" → Robin Example) so people info reconciles to the right person instead of spawning duplicates.
- Intended consumer: the background loop that reconciles people info should consult this file before creating or merging a person entry. Wiring that loop to read it is a separate step.

## Portability

- No scripts, no commands, no database. Any harness that can read markdown can use this skill: read the two manifests, follow the procedures above, write entries in the same format.
- `skill.yaml` is the only Muse-specific file. Other harnesses ignore it.
