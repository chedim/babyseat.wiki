# Getting started

## You need

- An [Ollama](https://ollama.com) server with one chat model and one embedding model:
  ```bash
  ollama pull qwen3:8b
  ollama pull mxbai-embed-large
  ```
  Any cloud model Ollama serves also works for chat. Embeddings always come from Ollama.
- 1 to 3 GB of free RAM for the seat.

## Option 1: standalone (easiest)

```bash
pip install babyseat          # or: uv tool install babyseat
mkdir ~/bob && cd ~/bob
babyseat                      # opens http://localhost:4096/
```

You get the chat, a 3D view of the memory, and voice ("Hey Bob"). A new seat is called Bob until you agree on a name together.

Other devices on your network can open `http://<your machine>:4096/`. They can read freely and are asked once for the seat token before writing. `membrane token seat` prints it.

## Option 2: Docker

```bash
docker run -d --name membrane \
  -p 4096:4096 -p 11500:11500 \
  -v membrane-data:/data \
  -e MEMBRANE_BACKEND=http://host.docker.internal:11434 \
  -e MEMBRANE_EMBED_MODEL=mxbai-embed-large \
  --stop-timeout 60 \
  chedim/babyseat:latest
```

On Linux add `--add-host=host.docker.internal:host-gateway`. Publish the ports only on a network you trust.

## Option 3: Home Assistant

1. HACS, then Custom repositories, add `https://github.com/chedim/membrane` as an *Integration*.
2. Install **Membrane** and restart Home Assistant.
3. Settings, Devices & services, Add integration, **Membrane**, *Inside Home Assistant*.

See [Use cases](Use-Cases#in-the-house) for what it can do there.

## Check that it works

1. Open the web UI and tell it a fact, for example "my project is called Orca".
2. Start a new chat and ask what your project is called.
3. If it answers, the memory is working.

## Use it from your own tools

Point any OpenAI-compatible client at `http://127.0.0.1:11500/v1`. More in [Models and clients](Models-and-Clients).

## Where to go next

- [Use cases](Use-Cases)
- [How it works](How-it-works)
- Full details live in the repo's [docs folder](https://github.com/chedim/babyseat/tree/main/docs).
