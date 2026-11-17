# How it works

A short tour. The reference is the repository's [docs folder](https://github.com/chedim/babyseat/tree/main/docs), starting with [cliffvm.md](https://github.com/chedim/babyseat/blob/main/docs/cliffvm.md).

## The field

Memory is a **field of entities**: named things with properties, kept in one SQLite file. The model reads and writes it with four tools, and an entity can carry a **getter** (a computed value that keeps itself up to date) or a **setter** (a write that does something). A turn of the chat is itself entities in the field.

## c1f: the field's own language

The seat's packs, its web page and its door are files in **c1f**, a small language over entities (Cliffhanger syntax). The model can read them, load its own packs, replace its own banner, and replay what happened. Behaviour lives in c1f; Rust is only the host.

## cliffvm: one program

`cliffvm` (Rust) is the whole seat: the VM, the SQLite store, the HTTP door, the drivers for files, commands, HTTP, SQL and Home Assistant. There is no Python and no database server. A browser build of the same VM runs the page's views.

## The banner

The model keeps a **banner** in its own words: what you are working on, what was decided, what is open. It travels from one turn to the next, so the chat keeps its thread without replaying the history.

## Recall

Anything the model needs is found by meaning: entities carry vectors (made with the embedding model), and a query returns the nearest ones. The embedding model is the one you pulled in [Getting started](Getting-Started).

## Seats talk to each other

Seats and programs can share parts of their graphs over **GraphLink**: each node has one owner, others hold demand-driven replicas. See [Connecting seats](Connecting-seats).

## Further reading

[cliffvm reference](https://github.com/chedim/babyseat/blob/main/docs/cliffvm.md) · [c1f standard library](https://github.com/chedim/babyseat/blob/main/docs/c1f-stdlib.md) · [Auth](https://github.com/chedim/babyseat/blob/main/docs/auth.md) · [GraphLink](https://github.com/chedim/babyseat/blob/main/docs/graph-link.md) · [Cliffhanger spec](https://github.com/chedim/cliffhanger)
