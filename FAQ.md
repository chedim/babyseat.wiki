# FAQ and troubleshooting

**Does it send my data anywhere?** No telemetry and no account. The memory is one SQLite file in the data folder. Your messages go to whichever model you configured.

**Where is my data?** The data folder: `membrane` under `$XDG_DATA_HOME`, else `~/Library/Application Support` (macOS) or `~/.local/share` (`--data-dir` changes it). `seat.sqlite` is the whole memory.

**Does a restart lose memory?** No. Stop with ctrl+c; start again and the chat is as you left it.

**A message does nothing and says to pick a model.** No model is chosen at the start. Pick one in the page (the first-run window, or the *Model* row of Settings). If the dropdown is empty, Ollama is not running or has nothing pulled: `ollama pull <name>`, then *Refresh*.

**Why does it need Ollama if I use a cloud model?** The memory's vectors come from an embedding model (`ollama pull mxbai-embed-large`); the chat can run on any OpenAI-compatible endpoint (see [Models and clients](Models-and-Clients)).

**I get 401.** Every route needs a token. The page gets one from your machine; a tool sends `Authorization: Bearer $(cat <data folder>/admin.token)` (the file is new at every start). Another machine needs `--bind` and a token.

**macOS says the binary cannot be opened.** The macOS binaries are unsigned. `pip` and the installer are not affected; a tarball downloaded in a browser needs right-click Open once, or `xattr -dr com.apple.quarantine <folder>`.

**Is there a Windows build?** No. macOS and Linux (x86_64 and arm64).

**Where is the old Python seat, Blurp, the 3D view, the voice?** Retired in the rebuild; the Python seat is the tag `python-seat-last` and the 0.7.53 package. The 3D view is built and switched off (`membrane/apps/field.c1f`).

**How do I update?** `pip install -U babyseat`, the installer again, `docker pull chedim/babyseat`, or HACS inside Home Assistant.

**Where do I report a bug?** [Issues](https://github.com/chedim/babyseat/issues).
