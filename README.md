# Agent Train

Build an agent's behavioural memory from successful client conversations. The script compares generated replies with real replies, asks a judge model for feedback, and rewrites a plain-text memory. Model weights stay unchanged.

## Run

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export ANTHROPIC_API_KEY=your_key
cp config.example.yaml config.yaml
python train.py --config config.yaml
```

Put conversation JSON files in `data/threads/`, using the [included synthetic examples](data/threads/thread_01.json). Each adjacent `client` / `agent` pair becomes a training example. Set `eval_holdout` in the config to reserve the last N threads for evaluation.

Training writes `memory.md` plus scores, a summary and a plot in `results/`. Apply the memory to an existing prompt:

```sh
python apply_memory.py --memory memory.md --target /path/to/prompts/system.md
```

This replaces the block between `agent-train` markers, or appends one if absent. See [code-agent usage](docs/CODE_AGENT_USAGE.md) for the full workflow.

The judge can be inconsistent and memory can overfit. Review the results on held-out conversations before using them. Keep private conversations and generated run data out of Git. Calls use your Anthropic API account.

MIT licensed; see [LICENSE](LICENSE).
