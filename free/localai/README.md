# 4 free ways to run an AI model on your laptop: the full list

From The Deploy Lab reel "4 free ways to run an AI model on your laptop". Free. Licences and features from each project's official page, read 18 Dec 2026. The screens in the reel were examples.

| # | Tool | Licence | What it is | Start here |
|---|---|---|---|---|
| 1 | Ollama | MIT | A command line tool: one command downloads a model and starts a chat in your terminal; also serves a local API | https://github.com/ollama/ollama, then `ollama run gemma4` |
| 2 | llama.cpp | MIT | The engine under many local AI tools; `llama-server` gives your own apps a local, OpenAI-compatible API | https://github.com/ggml-org/llama.cpp |
| 3 | Jan | Apache-2.0 | A desktop chat app that runs 100 percent offline with local models (cloud models are optional) | https://github.com/janhq/jan |
| 4 | GPT4All | MIT | A desktop app, no GPU needed; LocalDocs lets it chat with your own files, privately | https://github.com/nomic-ai/gpt4all |

## Tips

1. Start with a small model, around 7 to 8 billion parameters. Quantized, it runs on most laptops with 16 GB of memory. Bigger models need more memory and a GPU to be fast.
2. A local model keeps your prompts on your machine. Still never paste secrets into any chat.
3. Download models only from the tool's own catalogue or a source you trust.

LM Studio is left out: its terms allow personal and work use but mention paid features, so we could not confirm it is free.

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube for one DevOps idea a day.
