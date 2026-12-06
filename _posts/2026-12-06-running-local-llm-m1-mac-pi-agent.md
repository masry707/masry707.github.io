---
layout: post
title: Running a Local LLM on M1 MacBook Pro with PI Agent
subtitle: Self-host an AI coding agent on your Mac — no cloud API needed
tags: [llm, local-ai, macos, pi-agent, agentic-development]
readtime: true
---

I've been running my own LLM locally on my M1 MacBook Pro and connecting it to [PI Agent] for agentic development work.
This means I can code with AI help without sending any data to the cloud — everything runs on my machine.

Here's how I set it up.

## The Model

I use [Qwen3.8-27B] from Hugging Face, quantized with GGUF format (Q4_K_M).
It's a 27B parameter model that runs surprisingly well on an M1 Mac.

You can find it under the ggml-org organization:
[`ggml-org/Qwen3.8-27B-GGUF`](https://huggingface.co/ggml-org/Qwen3.8-27B-GGUF)

### Downloading and Serving the Model

llama.cpp can download directly from Hugging Face for you:

```bash
brew install llama.cpp

llama-server \
  --hf ggml-org/Qwen3.8-27B-GGUF:Q4_K_M \
  --host 127.0.0.1 \
  --port 18434 \
  --ctx-size 65536
```

This downloads the Q4_K_M quantization (about **18 GB**) to your Hugging Face cache and starts serving it immediately. If you've already downloaded it, just use the file path instead of the `--hf` flag:

```bash
llama-server \
  --model ~/local-models/Qwen3.8-27B-Q4_K_M.gguf \
  --host 127.0.0.1 \
  --port 18434 \
  --ctx-size 65536
```

This starts a local server at `http://127.0.0.1:18434/v1` — exactly the OpenAI API format, so any tool that speaks to OpenAI can talk to your local model.

## Connecting PI Agent

PI Agent uses a simple JSON config to find local models.
I keep it at `~/.pi/agent/models.json`:

```json
{
  "providers": {
    "llamacpp": {
      "name": "llama.cpp (local)",
      "baseUrl": "http://127.0.0.1:18434/v1",
      "api": "openai-completions",
      "apiKey": "X",
      "compat": {
        "maxTokensField": "max_tokens",
        "supportsReasoningEffort": false
      },
      "models": [
        {
          "id": "Qwen3.8-27B-Q4_K_M",
          "name": "Qwen3.8 27B",
          "reasoning": true,
          "input": ["text", "image"],
          "contextWindow": 65536,
          "maxTokens": 8192
        }
      ]
    }
  }
}
```

The `apiKey` value doesn't matter for local servers — it just needs to be present.
The model `id` should match the file name you passed to `llama-server`.

Once that's in place, just run `pi` in your project directory.
PI Agent will automatically connect to your local model.

## Why Do This?

**Privacy.** No code, no context, no data ever leaves your machine.
Everything stays local — your API keys, your code, your conversations.

**Speed.** No network latency. No rate limits. No waiting for cloud inference.

**Cost.** Zero per-token cost. You already paid for the Mac and the model.

**PI Agent's agentic workflow.** Unlike simple chat interfaces, PI Agent actually *does* work:
- Reads, writes, and edits files in your project
- Runs terminal commands and tests
- Delegates subtasks to specialized sub-agents (reviewer, worker, researcher)
- Coordinates multi-agent teams to tackle complex tasks
- Persists context across turns so it doesn't forget what it was doing

## Performance on M1

The Q4_K_M quantization strikes a good balance.
I get about **6–7 tokens/sec** for generation, with prompt processing around **30–35 ms/token**.
Not instant, but fast enough for coding where most of the wait is between tool calls anyway.

If you need faster responses, try the Q3 quantization (smaller, slightly less capable).
If you have more RAM and want better quality, Q8_K is available but needs significantly more memory.

## TL;DR

1. **Download** a GGUF model from Hugging Face
2. **Serve** it with `llama-server` on a local port
3. **Connect** PI Agent via a `models.json` pointing to that port
4. **Code** locally with full privacy and zero cost

[PI Agent]: https://pi.dev
[Qwen3.8-27B]: https://huggingface.co/ggml-org/Qwen3.8-27B-GGUF
