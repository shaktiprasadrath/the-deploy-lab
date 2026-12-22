# 4 free, open-source AI tools for DevOps

From The Deploy Lab reel. Each from its official GitHub README, read 5 Dec 2026.

| # | Tool | What it does | Licence | Try it |
|---|---|---|---|---|
| 1 | [k8sgpt](https://github.com/k8sgpt-ai/k8sgpt) | Scans your Kubernetes clusters, diagnoses and triages issues in simple English | Apache-2.0 | `brew install k8sgpt` then `k8sgpt analyze --explain` |
| 2 | [HolmesGPT](https://github.com/HolmesGPT/holmesgpt) | Open-source AI agent for investigating production incidents and finding root causes (CNCF Sandbox) | Apache-2.0 | Install guide: https://holmesgpt.dev/installation/cli-installation/ |
| 3 | [Ollama](https://github.com/ollama/ollama) | Runs open models locally | MIT | `ollama run gemma4` |
| 4 | [Aider](https://github.com/Aider-AI/aider) | Pair program with LLMs on a new or existing codebase, in your terminal | Apache-2.0 | `python -m pip install aider-install` then `aider-install` |

## Make them cost $0

- The tools are free; the model is what can cost money.
- k8sgpt and Aider can use local models, for example through Ollama. Then nothing is billed and no code leaves your machine.
- HolmesGPT needs an LLM provider: see its LLM providers docs.
- Cloud models (OpenAI, Anthropic, Google) need an API key and are billed by that provider.

Why not Gemini CLI? Its own README (5 Dec 2026) says free individual access moved to another product, so it is not on this list.

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube for one DevOps idea a day.
