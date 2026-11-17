# What is babyseat

Most AI chats forget: each session starts empty, or you paste the history back and pay for the tokens. babyseat keeps the thread another way: the memory is a **graph the model programs itself**.

## The idea in one picture

```
you  -->  the page (chat)  -->  cliffvm  -->  your model (Ollama, any OpenAI-compatible API)
                                  |
                          the field: entities in one SQLite file
```

What the model knows about you, your files and your work is **entities** in a field. It reads and writes them with four tools (`entity_query`, `entity_read`, `entity_write`, `run_cliff`, a small block of c1f run in one call). Files, commands, HTTP, SQL and Home Assistant are entities the model writes to; the answer is a receipt it reads. A **banner** in the model's own words carries what matters from one turn to the next.

## What you get

- **One chat in your browser**, with markdown answers, a Stop button, and the tools the model ran folded under each answer. The page is a set of c1f view packs.
- **A memory the model can read and change**, including its own packs and its own banner.
- **Local and strict.** The door listens on `127.0.0.1`; every route needs a signed token, and the page gets one only from your machine. No account, no telemetry.
- **Your history comes along.** A seat started over an old 0.7 install imports the old chats by itself.
- **Home Assistant.** A HACS integration runs the seat inside Home Assistant and makes it an Assist conversation agent.

## What it is not

- Not a proxy for other tools' model traffic. The old 0.7 proxy and its port are gone.
- Not an autonomous agent out of the box: it acts when asked, through tools you can see.
- Not a hosted service. You run it. There is no Windows build; macOS and Linux (x86_64 and arm64) only.

## Next

[Getting started](Getting-Started).
