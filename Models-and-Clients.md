# Models and clients

## Models babyseat can run on

| Model source | How |
|---|---|
| **Ollama** (local or cloud models) | Default. Embeddings always come from Ollama. |
| **OpenAI-compatible cloud APIs** | `membrane auth <provider>` stores a key. Providers: anthropic, openrouter, gemini, groq, github, mistral, zen. |
| **Claude via the Claude Code engine** | `membrane auth claude-agent` adds `claude-agent:sonnet`, `:opus`, `:haiku`. Uses your Anthropic API key. |

## Clients that can talk to it

| Client | Address / command |
|---|---|
| OpenAI-compatible apps | `http://127.0.0.1:11500/v1` |
| Ollama clients (Open WebUI, ollama-python) | `http://127.0.0.1:11500` |
| MCP clients, Claude Code included | `claude mcp add membrane -- python -m membrane.mcp_server --port 11500` |
| opencode | `membrane opencode` |

With Claude Code over MCP, Claude keeps its own model and membrane becomes its memory.

## Tools the model gets

Recall and read: `query`, `state`. Write: `learn`, `forget`, and the entity tools. Run: `code_run` and the method tools. Every write is guarded and audited.
