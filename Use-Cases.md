# Use cases

## A chat that keeps its thread

You talk to one chat; the model keeps what matters in its banner and in the field. Pick it up after a break, or from another session, without pasting history back. The model can look up what it stored by meaning.

## A model that works on your files and machine

Files, commands, HTTP, SQL are entities the model writes to; the answer comes back as a receipt it reads. Everything it ran is shown folded under its answer, so you see what it did. Start with read-only tasks and add actions as you gain trust: it acts through a model, and models make mistakes.

## In the house

With the Home Assistant integration the seat is an Assist conversation agent. It runs every call as a hidden Home Assistant user, *Membrane*, so Home Assistant's own permissions decide what the model may touch. Details: [docs/home-assistant.md](https://github.com/chedim/babyseat/blob/main/docs/home-assistant.md).

## Seats that share parts of their graphs

From 0.7.63 a seat can read another seat's nodes (and a remote may write its own, where a rule allows it), over shared memory on one machine or a bridge over TCP with tokens and TLS: one chat reaching every machine that runs a bare `cliffvm`. See [Connecting seats](Connecting-seats).

## Not a fit

- Filtering or blocking web traffic.
- Anything that must work with no embedding model.
- Windows (there is no build).
