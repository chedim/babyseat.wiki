# Getting started

## You need

A model for the chat: a local [Ollama](https://ollama.com) with a chat model pulled, or any OpenAI-compatible endpoint (see [Models and clients](Models-and-Clients)). The memory's vectors come from an embedding model:

```bash
ollama pull <a chat model>
ollama pull mxbai-embed-large
```

macOS or Linux, x86_64 or arm64.

## Install

| How | Command |
|---|---|
| pip | `pip install babyseat`, then `babyseat` (`--port N`, `--data-dir <dir>`) |
| installer | `curl -fsSL https://raw.githubusercontent.com/chedim/membrane/main/install.sh \| sh` (installs under `~/.local/share/membrane-app/<version>` and a `~/.local/bin/babyseat` link) |
| Docker | `docker run -p 127.0.0.1:4096:4096 -v babyseat-data:/data chedim/babyseat --fact seat_backend=http://host.docker.internal:11434` (Ollama runs on the host; the admin token: `docker exec <container> cat /data/admin.token`) |
| binary | the GitHub release's `babyseat-<version>-<target>.tar.gz` and its `.sha256`: check it, unpack, run `bin/cliffvm serve` |
| Home Assistant | HACS, custom repository `https://github.com/chedim/membrane`, category *Integration*, install **babyseat (membrane)** |
| from source | `git clone https://github.com/chedim/membrane`, then `scripts/dist/build.sh --out ./dist/<version>` and `./dist/<version>/bin/cliffvm serve` |

`babyseat` and `membrane` are one command; it starts `cliffvm serve`. The macOS binaries are unsigned: `pip` and the installer are not affected by Gatekeeper; a tarball downloaded in a browser needs right-click Open once, or `xattr -dr com.apple.quarantine <folder>`.

## First run

`cliffvm serve` prints the address (`http://127.0.0.1:4096/` by default; `--port <n>` changes it) and where it keeps its data. Open the address: the page loads and you are in the chat. **You pick the model in the page:** until a model and a name are chosen, a window shows a dropdown of the chat models Ollama lists. A message sent before that starts nothing and says so.

The data folder (`--data-dir <dir>` changes it) is `membrane` under `$XDG_DATA_HOME`, else `~/Library/Application Support` (macOS) or `~/.local/share`. It holds `seat.sqlite` (the whole memory), `door.secret` (made at the first start) and `admin.token` (new at every start, mode 600). Stop the seat with ctrl+c; start it again and the chat is as you left it.

## Check that it works

1. Tell it a fact, for example "my project is called Orca".
2. Start a new chat and ask what your project is called.
3. If it answers, the memory is working.

## Home Assistant

*Settings, Devices & services, Add integration, babyseat (membrane)*, then either **Run a seat inside Home Assistant** (the default) or **Connect to a seat I run** (its address and the token in `<data>/admin.token`). Then *Settings, Voice assistants*: pick the **Membrane seat** conversation agent. Details: [docs/home-assistant.md](https://github.com/chedim/babyseat/blob/main/docs/home-assistant.md).

## Coming from the Python seat

Start the new seat once: it finds the old store (`field.sqlite3`) and imports the chat history in the background, newest first, read-only. Nothing else is converted. To stay on the Python line: `pip install babyseat==0.7.53`.

## Where to go next

[Models and clients](Models-and-Clients) · [How it works](How-it-works) · the [README](https://github.com/chedim/babyseat#readme).
