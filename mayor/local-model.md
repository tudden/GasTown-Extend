# GasTown Agent Configuration

Configure which AI agent runs your polecats and workers. Three options are available: cloud Claude (default), Gemini CLI, and local models via LM Studio.

---

## All Registered Agents

| Agent | Backend | Model |
|-------|---------|-------|
| `claude` | Anthropic (cloud) | Claude (default) |
| `gemini-pro31` | Google (cloud) | Gemini 3.1 Pro ⭐ |
| `gemini-flash30` | Google (cloud) | Gemini 3.0 Flash |
| `gemini-pro` | Google (cloud) | Gemini 2.5 Pro |
| `gemini-flash` | Google (cloud) | Gemini 2.5 Flash |
| `gemma4` | LM Studio (local) | Gemma 4 (auto-matched) |
| `qwen35` | LM Studio (local) | Qwen 3.5 (auto-matched) |

## Quick Usage

```bash
# Sling work to a specific agent
gt sling <bead> <rig> --agent gemini-pro31
gt sling <bead> <rig> --agent gemini-flash30
gt sling <bead> <rig> --agent gemini-pro
gt sling <bead> <rig> --agent gemini-flash
gt sling <bead> <rig> --agent gemma4
gt sling <bead> <rig> --agent qwen35

# Change the default agent
gt config default-agent gemini-pro31
gt config default-agent gemini-pro
gt config default-agent gemma4
gt config default-agent claude      # restore cloud default

# See all available agents
gt config agent list
```

---

## Gemini CLI

Config file: `~/gt/mayor/gemini-model.json`

```json
{
  "default": "pro",
  "models": {
    "pro31":   "gemini-3.1-pro",
    "flash30": "gemini-3-flash",
    "pro":     "gemini-2.5-pro",
    "flash":   "gemini-2.5-flash"
  }
}
```

> Gemini Ultra account required for `gemini-3.1-pro` and `gemini-3-flash`.

To switch the default Gemini model, change `"default"` to `"flash"` (or any key in `models`).

### Adding a New Gemini Model

1. Add an entry to `gemini-model.json`:
   ```json
   "mykey": "gemini-model-id"
   ```
2. Create a shim in `~/gt/mayor/bin/`:
   ```bash
   echo '#!/usr/bin/env bash' > ~/gt/mayor/bin/gt-gemini-mykey
   echo 'GT_GEMINI_MODEL=mykey exec "$(dirname "$(realpath "$0")")/gt-gemini" "$@"' >> ~/gt/mayor/bin/gt-gemini-mykey
   chmod +x ~/gt/mayor/bin/gt-gemini-mykey
   ```
3. Register with GasTown:
   ```bash
   gt config agent set mykey ~/gt/mayor/bin/gt-gemini-mykey --provider gemini
   ```

---

## Local Models (LM Studio)

Config file: `~/gt/mayor/local-model.json`

```json
{
  "provider": "lmstudio",
  "endpoint": "http://127.0.0.1:1234",
  "default": "gemma4",
  "models": {
    "gemma4": "google/gemma-3-27b-it",
    "qwen35": "qwen/qwen3.5-coder-instruct"
  }
}
```

The `models` values are **match hints** — substrings matched case-insensitively against LM Studio's loaded model list. `gemma` or `qwen` is enough if only one model of each type is loaded.

### Check What LM Studio Has Loaded

```bash
~/gt/mayor/bin/gt-local-models
```

Shows available models and which key (`gemma4`, `qwen35`) each resolves to. Run this after loading or switching models in LM Studio.

### How Model Resolution Works

Every time a local agent is spawned, `gt-local` queries `http://127.0.0.1:1234/v1/models` and resolves in order:

1. Exact match on the configured hint
2. Substring match on the hint
3. Substring match on the key name

If LM Studio is not running or no match is found, the agent exits with a clear error listing what is available.

### Adding a New Local Model

1. Load the model in LM Studio
2. Add an entry to `local-model.json`:
   ```json
   "mymodel": "partial-name-of-model"
   ```
3. Create a shim in `~/gt/mayor/bin/`:
   ```bash
   echo '#!/usr/bin/env bash' > ~/gt/mayor/bin/gt-mymodel
   echo 'GT_LOCAL_MODEL=mymodel exec "$(dirname "$(realpath "$0")")/gt-local" "$@"' >> ~/gt/mayor/bin/gt-mymodel
   chmod +x ~/gt/mayor/bin/gt-mymodel
   ```
4. Register with GasTown:
   ```bash
   gt config agent set mymodel ~/gt/mayor/bin/gt-mymodel --provider opencode
   ```
