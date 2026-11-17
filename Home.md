# babyseat

**Talk to it. It remembers.**

babyseat is an AI seat whose memory is a graph the model itself programs. You talk to one chat; everything the model knows about you, your files and your work lives as **entities in a field** that it reads and writes with four tools. A banner the model keeps in its own words carries what matters from one turn to the next, so the chat keeps its thread without replaying the history.

The seat is one small native program, `cliffvm` (Rust, one SQLite file, no Python, no database server). It runs on your machine, and its packs and its web page are files written in **c1f**, the field's own language, so the model can read, change and replay all of it.

## Start here

| I want to... | Read |
|---|---|
| Know what this is, in two minutes | [What is babyseat](What-is-babyseat) |
| Get it running | [Getting started](Getting-Started) |
| See what people use it for | [Use cases](Use-Cases) |
| Pick a model, or reach the seat from a tool | [Models and clients](Models-and-Clients) |
| Understand the memory | [How it works](How-it-works) |
| Connect seats and programs to each other | [Connecting seats (GraphLink)](Connecting-seats) |
| Fix a problem or find a word | [FAQ and troubleshooting](FAQ) |

## Names, once

- **babyseat** is the project: the seat, its web page, the Home Assistant integration, the Docker image (PyPI `babyseat`, Docker `chedim/babyseat`).
- **membrane** is its memory layer. The `membrane` command alias, the `membrane/` source folder, the `.membrane` folders and the Home Assistant domain keep that name.
- **cliffvm** is the program. **cliffhanger** is the reactive graph language it runs ([chedim/cliffhanger](https://github.com/chedim/cliffhanger)).

## Status

A working lab, used daily to build itself. Current release 0.7.63 (the seat's local peers and the bridge to other machines: see [Connecting seats](Connecting-seats)); MIT licensed; interfaces may still change. The 0.7 Python seat is retired: this wiki describes the Rust seat. Bugs and ideas: [issues](https://github.com/chedim/babyseat/issues). The repository's [README](https://github.com/chedim/babyseat#readme) and [docs folder](https://github.com/chedim/babyseat/tree/main/docs) are the reference.
