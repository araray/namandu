# namandu

One install for the Namandu libraries and the Wairu command-line agent:

```bash
pip install namandu
```

| You install | You import | What it is |
|---|---|---|
| `namandu-llmcore` | `llmcore` | One async interface to many LLM providers, with sessions, model cards, routing, media, search, RAG and agents |
| `namandu-confy` | `confy` | Configuration: defaults, files, environment variables and overrides behind dot notation |
| `namandu-grimoire` | `grimoire` | The prompt and tool control plane: spells, rituals and runes |
| `wairu` | `wairu` | The command-line agent built on the three libraries; installs the `wairu` command |

This package has no code of its own. It depends on the four packages, so
installing it installs them.

Provider SDKs are extras of `namandu-llmcore`. Install the ones you use:

```bash
pip install "namandu-llmcore[openai,anthropic]"
```

The PyPI projects named `llmcore`, `confy` and `grimoire` are unrelated
packages by other authors.
