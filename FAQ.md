# FAQ and troubleshooting

**Does it send my data anywhere?** No telemetry and no account. The field lives on your disk. Your messages go to whichever model you configured.

**Can I make it forget something?** Yes. Use the `forget` tool, or write `membrane: forget #N` where N is the event number.

**Is it a web proxy?** No. It sits in front of AI model traffic only.

**Why does it need Ollama if I use a cloud model?** Embeddings always come from Ollama. Chat can run on a cloud API or Claude.

**Others on my network can't write.** They must enter the seat token once. Run `membrane token seat`.

**The microphone doesn't work.** Voice needs `localhost`, a secure origin. The first use downloads about 65 MB of speech models.

**It feels slow.** See the slow-seat diagnosis in [docs/standalone.md](https://github.com/chedim/babyseat/blob/main/docs/standalone.md).

**Does a restart lose memory?** No. The field reloads from its storage.

**Where do I report a bug?** [Issues](https://github.com/chedim/babyseat/issues). The seat can draft the issue for you.

**How do I update?** `pip install -U babyseat`, Docker `pull`, or HACS inside Home Assistant.
