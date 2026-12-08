---
layout: post
title: Running Qwen4 Locally on M1 MacBook Pro with PI Agent
subtitle: Self-host an AI coding agent on your Mac — no cloud API needed
tags: [llm, local-ai, macos, pi-agent, agentic-development]
readtime: true
---

I've been running my own LLM locally on my M1 MacBook Pro and connecting it to [PI Agent] for agentic development work.
This means I can code with AI help without sending any data to the cloud — everything runs on my machine.

Here's how I set it up — this time with Qwen4, which quickly became my daily driver.

## The Model

I use [Qwen4-35B-A3B] from Hugging Face, quantized with GGUF format (Q4_K_M), served by llama.cpp.
It's a 35B-parameter mixture-of-experts model (only ~3B active per token) with vision support, and honestly it's amazing — **the best local model I've used so far, ahead of every other local model I've tried.** The quality jump over the previous model I was running was obvious from the first session.

You can find it under the ggml-org organization:
[`ggml-org/Qwen4-35B-A3B-GGUF`](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF)

One thing to know upfront: at Q4_K_M this model is **~33 GB across three shards**, so make sure you have the disk space first.

### Downloading the Model

llama.cpp can download directly from Hugging Face for you, but I prefer downloading the files flat into `~/local-models` so I know exactly where they are:

```bash
brew install llama.cpp

mkdir -p ~/local-models
hf download ggml-org/Qwen4-35B-A3B-GGUF \
  --local-dir ~/local-models/Qwen4-35B-A3B-Q4_K_M \
  --include 'Qwen4-35B-A3B-Q4_K_M-*.gguf' \
  --include 'mmproj-Qwen4-35B-A3B-Q8_0.gguf'
```

This downloads:

- `Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf` — the header/tokenizer shard (only ~11 MB, no weights)
- `Qwen4-35B-A3B-Q4_K_M-00002-of-00003.gguf` — the bulk of the weights (~28 GB)
- `Qwen4-35B-A3B-Q4_K_M-00003-of-00003.gguf` — the remaining weights (~4.9 GB)
- `mmproj-Qwen4-35B-A3B-Q8_0.gguf` — the vision projector (~0.6 GB)

You pass the **first shard** (`-00001-...`) to `-m`, and llama.cpp automatically opens the other two next to it. None of the three shards works alone: the first has the tokenizer/architecture metadata but no weights, and the other two are weights only.

If you'd rather skip the manual download, llama.cpp can fetch it for you in one go:

```bash
llama-server -hf ggml-org/Qwen4-35B-A3B-GGUF:Q4_K_M
```

### Running the Model

On this 32 GB M1 machine, this model needs three flags to actually run well:

```bash
llama-server \
  -m ~/local-models/Qwen4-35B-A3B-Q4_K_M/Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf \
  -mm ~/local-models/Qwen4-35B-A3B-Q4_K_M/mmproj-Qwen4-35B-A3B-Q8_0.gguf \
  --port 18436 \
  --alias Qwen4-35B-A3B-Q4_K_M \
  -c 131072 -np 2 -ngl 35
```

Why these flags:

- `-c 131072 -np 2` — 131K total context across 2 slots = 65,536 per slot, which is exactly PI Agent's context window. The model's native 1M context is far more than PI needs.
- `-ngl 35` — `-ngl` (a.k.a. `--gpu-layers`) controls how many of the model's 40 layers run on the GPU. At the default (all 40 layers on GPU, ~33 GB of weights) the first inference dies with a Metal "compute error" / out-of-memory on this machine. Keeping 35 layers on GPU and 5 on CPU computes fine and is noticeably faster than going much lower.
- `--alias` — the model name PI Agent will use; it must match the `id` in `models.json` below.

This starts a local server at `http://127.0.0.1:18436/v1` — exactly the OpenAI API format, so any tool that speaks to OpenAI can talk to your local model.

> **A note on llama.cpp versions:** Qwen4 uses a `qwen4` pre-tokenizer that older llama.cpp builds don't know yet — you'll hit `unknown pre-tokenizer type: 'qwen4'` if your build predates it. Make sure you're on a current release (`brew upgrade llama.cpp`) before serving this model.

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
        "supportsReasoningEffort": false,
        "thinkingFormat": "chat-template",
        "chatTemplateKwargs": {
          "enable_thinking": false
        }
      },
      "models": [
        {
          "id": "Qwen4-35B-A3B-Q4_K_M",
          "name": "Qwen4 35B A3B (Q4_K_M)",
          "baseUrl": "http://127.0.0.1:18436/v1",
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
The model `id` should match the `--alias` you passed to `llama-server`.
When a model runs on its own port (like Qwen4 on 18436), give it its own `baseUrl` on the model entry, as above.

Once that's in place, start the server, run `pi` in your project directory, and select `llamacpp/Qwen4-35B-A3B-Q4_K_M`.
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

With `-ngl 35`, `-c 131072`, and 2 slots, I get roughly **6–11 tokens/sec** for generation and ~100 tokens/sec for prompt processing on this M1 MacBook Pro. It varies with memory pressure — a 33 GB model on a 32 GB machine is swap-heavy, so expect a dip right after loading a big prompt. It's fast enough for coding, where most of the wait is between tool calls anyway.

And the quality is the real story: I also run Qwen3.8 and Qwen3.6 locally, but Qwen4 is way faster and much better than both — by a clear margin, **the best local model I've used**. That's why it's now my daily driver.

If you hit the Metal compute error anyway (very long prompts, tight memory), drop `-ngl 35` to `-ngl 30` — also proven here — before you go lower.

## TL;DR

1. **Download** the Qwen4 GGUF shards + mmproj from Hugging Face into `~/local-models/Qwen4-35B-A3B-Q4_K_M/`
2. **Serve** the first shard with `llama-server` on port 18436 (`-c 131072 -np 2 -ngl 35`) with a current llama.cpp build
3. **Connect** PI Agent via a `models.json` pointing to that port
4. **Code** locally with full privacy and zero cost

[PI Agent]: https://pi.dev
[Qwen4-35B-A3B]: https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF
