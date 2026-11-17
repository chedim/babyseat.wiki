# Connecting seats (GraphLink)

**GraphLink** is how programs share a graph: two seats, a seat and a device, a seat and a program of your own. The protocol and its crates live in [chedim/graphlink](https://github.com/chedim/graphlink) (on crates.io: `graphlink-core`, `-auth`, `-net`, `-shm`, `-bridge`, `-cli`). This page is about using it from a seat. **Everything below is in 0.7.63 and later**; the design is in [docs/graph-link.md](https://github.com/chedim/babyseat/blob/main/docs/graph-link.md), section 18.

## The idea

- **Every node has one owner**, named by its namespace: an id is `<namespace>::<Class>:<id>`. A seat's own nodes are the bare ids (`Lamp:desk`).
- **Others hold replicas, and only of what they read.** A rule that reads a node another program owns makes the seat ask for exactly that node (and the props the rule uses); changes arrive as they happen.
- **A write is a request to the owner.** A remote asks the seat to write one of its nodes; the seat refuses unless a rule allows it. The default is no.

## Local programs (shared memory)

Declare them in the fact `peers`; for each, the seat makes the control rings and a cell table in named shared memory and shows the program as `Vm:<its namespace>` (`link` `up` or `gone`). Every number (ring and table sizes, spin and depth limits) is yours: there are no defaults, and a bad declaration stops the start and names the fact.

```
--fact 'peers=[{"name":"kitchen","ns":"kitchen","ring_bytes":65536,"slots":64,"key_cap":128,"val_cap":1024,"spins":1000000,"depth":32}]'
```

- **Writes:** the fact `peer_writes`, a list of `{peer, prefix}` rules: the peer whose namespace is `peer` may write the nodes whose id starts with `prefix`. No rule, no write.
- **Tokens:** with a door secret the seat writes `<data folder>/peers/<name>.token` for each declared peer (`ns` is then required) and refuses a hello that carries no valid token for that namespace.
- **Supervision:** a peer declared with `run` (`argv`, `restart_wait_s`, `max_restarts`, `reset_after_s`, all yours) has its process started by the seat, started again after the wait, and given up on after the allowed restarts.

## Other machines (the bridge)

`graphlink-bridge` ships beside `cliffvm`. It is a local peer for the seat and a TCP peer for the remote, so the seat itself needs no socket:

```
graphlink-bridge listen  127.0.0.1:4700 --peer <name> ... --tls-dir <dir> --secret-file <door.secret>
graphlink-bridge connect <addr>:4700    --peer <name> ... --tls-cert <dir>/cert.pem --remote-token-file <file>
```

- **Tokens** (HS256, the door's own) say which namespace a remote may own; **TLS** uses one self-signed certificate that the listener makes and the client trusts by file. Beyond loopback a bridge must check tokens (`--allow-remote` needs `--secret-file`).
- **Two seats** are both `membrane` inside, so each bridge says what its seat is called across the link (`--seat-name`): a node of the other seat is `rosie::Thing:1` here and bare there.
- A seat can **read** another seat's nodes; a seat writing another seat's node is not built yet.

## Not built yet

A seat writing a node of another seat, per-property write rules, the upgrade of a link from TCP to shared memory, a heartbeat for a program that hangs without ending, a backend for named regions on Windows.
