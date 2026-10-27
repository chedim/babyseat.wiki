# What is babyseat

Most AI chats forget. Each new session starts empty, or you paste the history back and pay for the tokens. babyseat sits between you and your model and fixes that.

## The idea in one picture

```
you / your app  -->  babyseat  -->  your model (Ollama, a cloud API, Claude)
                      |
                   the field (memory on your disk)
```

Each message is read as it passes. The people, files, words and commands in it become **entities**. Things said together drift together. On the next turn the model gets a small block of what is relevant, not the whole transcript.

## What you get

- **Continuity.** The model recalls past decisions, files and facts without you repeating them.
- **Fewer tokens.** Recall is injected instead of replaying history. On the maintainer's own traffic the recall block is about 700 tokens at the median.
- **Local first.** No account, no telemetry. The memory is a folder on your disk.
- **A seat, not a plugin.** It has its own web UI, chat, voice and API. While you are away a background mind digests and consolidates.
- **Checked writes.** Anything the model saves to memory goes through the same guards as a chat turn, and every write is audited.

## What it is not

- Not a web proxy. It does not filter browsing, block ads or sanitize pages. It sits in front of **AI model traffic**.
- Not an autonomous agent out of the box. It acts when asked, through tools you can see.
- Not a hosted service. You run it.

## Next

[Getting started](Getting-Started) takes about five minutes if Ollama is already installed.
