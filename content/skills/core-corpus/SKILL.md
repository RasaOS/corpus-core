---
name: core-corpus
description: Find, read, cite and add to the core corpus — locate each store with the rasa CLI, cite entries as corpus:core/<store>/<slug>, and write only to write stores.
---

# core-corpus

How a brain uses this corpus. (Template: a fork renames this skill
`<name>-corpus` and describes its own stores.)

## Behavior contract

- Data lives in the corpus, not in the prompt or the brain's rules. Read it where it is.
- Every claim drawn from the corpus cites its entry: `corpus:core/<store>/<slug>`.
- Only `write` stores are written to. `read` stores are pinned copies.

## Process

1. Run `.rasa/bin/rasa corpus show core` to see the stores and where each is.
2. Run `.rasa/bin/rasa corpus path core entries` to get the folder. Search it (grep, glob) rather than reading everything.
3. Quote or summarise the entries you use, with their citations.
4. To record something new, write it under `.rasa/bin/rasa corpus path core notes`, with the same frontmatter shape as an entry.
5. If an entry in a `read` store is wrong, say so and propose the fix upstream (`/promote`). Don't edit the pinned copy.

## What NOT to do

- Don't hard-code a store's path; ask `rasa corpus path`.
- Don't copy corpus data into the brain's rules or into the prompt.
- Don't write to a `read` store, and never put a connection string or credential in a file.

## Done when

- Every corpus-derived statement has a `corpus:` citation.
- Anything new is in a `write` store, and `.rasa/bin/rasa check` passes.
