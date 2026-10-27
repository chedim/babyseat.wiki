# How it works

A short tour. The full version is in the [docs folder](https://github.com/chedim/babyseat/tree/main/docs), starting with `entity-field.md`.

## The field

Memory is not a pile of text chunks. It is a **field of entities** with positions, mass, relations and life stages (nursery, live, dormant). Run `membrane state` to see the shape of a running field.

## Surprise does the learning

Each new message is split into what the field already knows plus the news. The news is the **surprise**, measured as a number. That difference adjusts memory and the next prediction. There is no central program deciding what to keep, and no model call is needed to summarize or tag.

## What the model sees each turn

A small conversation block built from records, with no model call: what you are working on, what the chat is about, what was decided, what is still open. On later turns it sees only what changed since your last message.

## The background mind

A thinker digests, a dreamer consolidates at night, and watchers react to files and events. It runs on a cheaper local model by default.

## Checks on every write

Dedup, variety, length and junk guards apply to anything saved. Every write records where it came from.

## Cliffhanger

Commands are written in Cliffhanger, membrane's own small language. Code a model runs becomes a tree of entities in the field. What it will do again, it defines once as a method and then calls. Spec: [chedim/cliffhanger](https://github.com/chedim/cliffhanger).

## Further reading

[Entity field](https://github.com/chedim/babyseat/blob/main/docs/entity-field.md) · [Background mind](https://github.com/chedim/babyseat/blob/main/docs/background-mind.md) · [Math findings](https://github.com/chedim/babyseat/blob/main/docs/math-findings.md) · [Token economics](https://github.com/chedim/babyseat/blob/main/docs/token-economics.md)
