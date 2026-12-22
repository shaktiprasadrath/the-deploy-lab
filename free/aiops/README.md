# 6 levels of AI in DevOps: the full list

From The Deploy Lab reel "6 levels of AI in DevOps: from chat to self-healing". Free. The screens in the reel were examples, not a specific product.

| Level | Where the AI works | What it does | What to try |
|---|---|---|---|
| 1 | Chat | You paste an error, it explains | Paste the full error plus versions. Never paste secrets, keys or customer data |
| 2 | Your editor | Sees your files, suggests the next lines | Your editor's built-in assistant, or an open-source one like Continue |
| 3 | Your terminal | An agent runs commands, reads the output, tries again | Aider (Apache-2.0) or Claude Code, on a branch you can throw away |
| 4 | Your pipeline | An AI review on every pull request before a human | Add an AI review step to CI, and keep a required human review in branch protection |
| 5 | Your incidents | Reads logs and metrics when an alert fires, suggests a root cause | k8sgpt (Apache-2.0) or HolmesGPT (CNCF Sandbox, Apache-2.0) |
| 6 | Self-healing | Writes the fix, a human approves before it ships | Let the agent open a pull request or propose a rollback; never give it direct write access to production |

## The rule at every level

The AI suggests, a human decides. Give it read access first, write access only to a branch, and keep production changes behind a human approval.

## Learn more (official sources only)

- k8sgpt: https://github.com/k8sgpt-ai/k8sgpt
- HolmesGPT: https://github.com/robusta-dev/holmesgpt
- Aider: https://github.com/Aider-AI/aider

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube for one DevOps idea a day.
