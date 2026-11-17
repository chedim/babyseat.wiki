# Models and clients

## Which model answers

| Model source | How |
|---|---|
| **Ollama** (default) | `seat_backend` is `http://127.0.0.1:11434`. No model is chosen at the start: pick one in the page (the first-run window, then the *Model* row of Settings). |
| **Any OpenAI-compatible endpoint** | the boot fact `cloud_models`, for example `--fact 'cloud_models=[{"name":"<model>","backend":"openai","base_url":"<root URL>","api_key_env":"OPENAI_API_KEY"}]'`; the key is read from the seat's environment and never stored |
| **Anthropic's API** | the same way through its OpenAI-compatible endpoint (`"backend":"anthropic"`, `"api_key_env":"ANTHROPIC_API_KEY"`) |
| **The `claude` CLI** (developer mode) | `--fact seat_default=claude`; it answers with the API key in the seat's environment, or `--fact chat_auth=login` for the CLI's own login |

## Reaching the seat

The door listens on `127.0.0.1` only. Every route needs a signed token: the page gets one from your machine; a local tool sends the admin token:

```bash
curl -H "Authorization: Bearer $(cat <data folder>/admin.token)" http://127.0.0.1:4096/global/health
```

`cliffvm token mint --sub <id> --ttl <30d|12h|...> --secret-file <data>/door.secret` makes another token (the life is required). `--bind 0.0.0.0` opens the door to the network (every route still needs a token); `--fact host_names=<name>` lets the page hand out its cookie for a name you reach it by. How tokens work: [docs/auth.md](https://github.com/chedim/babyseat/blob/main/docs/auth.md).

## Tools

The model reaches the field through `POST /mcp` (MCP over plain HTTP, JSON-RPC) with four tools: `entity_query`, `entity_read`, `entity_write` and `run_cliff`. Other programs can use the same door with a token. The seat can also share its graph with other seats and programs: [Connecting seats](Connecting-seats).
