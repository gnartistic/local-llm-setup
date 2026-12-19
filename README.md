# Run an AI Model Locally (Offline, Free)

A quick guide to downloading an open-source LLM from Hugging Face and running it on your own computer: no internet, no subscription, and nothing you type leaves your machine.

---

## 1. Check what your computer can handle

How big a model you can run depends mostly on your **RAM** (on Apple Silicon Macs, "unified memory").

| Your RAM | Model size to use | Example models | Download size |
|---|---|---|---|
| 8 GB | 1–4B | `qwen3:4b`, `gemma3:4b` | ~3 GB |
| 16 GB | 7–9B | `qwen3:8b`, `llama3.1:8b` | ~5 GB |
| 32 GB | 12–14B (sweet spot) | `qwen3:14b`, `gemma3:12b` | ~8–9 GB |
| 64 GB+ | 30B+ | `qwen3:30b-a3b`, `gemma3:27b` | ~17–20 GB |

**How to check:**
- **Mac:**  → About This Mac → Memory
- **Windows:** Settings → System → About → Installed RAM
- **Linux:** `free -h`

Also make sure you have enough free disk space for the model, plus some extra.

> Apple Silicon Macs (M1/M2/M3/M4) are great at this. On Windows/Linux, a recent NVIDIA GPU makes it much faster, but CPU-only still works for smaller models.

---

## 2. Pick a tool

| Tool | Best for | Interface |
|---|---|---|
| **[LM Studio](https://lmstudio.ai)** | Just chatting, no terminal | Desktop app |
| **[Ollama](https://ollama.com)** | Chat + using it in scripts/apps | Terminal + local API |
| **[llama.cpp](https://github.com/ggml-org/llama.cpp)** | Tinkerers who want full control | Terminal |

If you're unsure, start with **LM Studio** if you hate the terminal, or **Ollama** if you want to automate things.

---

## Option A: LM Studio (no terminal)

1. Download and install from **https://lmstudio.ai**
2. Open it and click the **search (🔍) tab**
3. Search for a model from the table above (e.g. `Qwen3 14B`)
4. Choose a **GGUF** file with **Q4_K_M** in the name (see [quantization](#what-do-gguf-and-q4_k_m-mean)) and click Download
5. Go to the **Chat** tab, load the model at the top, and start typing

You're done. Turn off Wi-Fi and it still works.

---

## Option B: Ollama (terminal + automation)

### Install

**Mac**
```bash
brew install ollama
# or download the app from https://ollama.com/download
```

**Windows:** download the installer from https://ollama.com/download

**Linux**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Start it and download a model

```bash
ollama serve              # starts the background server (the Mac/Windows app does this for you)
ollama pull qwen3:14b     # one-time download (needs internet)
ollama run qwen3:14b      # chat with it (works offline)
```

Type `/bye` to exit the chat.

### Use any model straight from Hugging Face

Ollama can pull GGUF models directly from Hugging Face:

```bash
ollama run hf.co/unsloth/Qwen3-14B-GGUF:Q4_K_M
```

The format is `hf.co/<user>/<repo>:<quantization>`. Browse GGUF models at https://huggingface.co/models?library=gguf

### Handy commands

```bash
ollama list               # models you've downloaded
ollama rm qwen3:14b       # delete a model to free up disk
ollama ps                 # what's currently loaded in memory
```

### Use it from scripts (the fun part)

Ollama runs a local API at `http://localhost:11434`. Anything that can make an HTTP request can use it.

**One-off from the terminal**
```bash
ollama run qwen3:14b "Summarize this in 3 bullets: $(cat notes.txt)"
```

**curl**
```bash
curl http://localhost:11434/api/generate -d '{
  "model": "qwen3:14b",
  "prompt": "Write a friendly reminder text about Friday dinner.",
  "stream": false
}'
```

**Python** (`pip install ollama`)
```python
import ollama

reply = ollama.chat(
    model="qwen3:14b",
    messages=[{"role": "user", "content": "Give me 5 names for a fantasy football team."}],
)
print(reply["message"]["content"])
```

It also speaks the OpenAI API format at `http://localhost:11434/v1`, so many existing apps and libraries work by just changing the base URL.

---

## Option C: llama.cpp (bare-bones)

```bash
# Mac
brew install llama.cpp

# Download from Hugging Face and chat in one step
llama-cli -hf unsloth/Qwen3-14B-GGUF:Q4_K_M

# Or run it as a local server with a web UI at http://localhost:8080
llama-server -hf unsloth/Qwen3-14B-GGUF:Q4_K_M
```

Windows/Linux builds are on the [releases page](https://github.com/ggml-org/llama.cpp/releases).

---

## What do "GGUF" and "Q4_K_M" mean?

- **GGUF** is the file format local tools use. On Hugging Face, look for repos ending in `-GGUF`.
- **Q4_K_M** is the compression level ("quantization"). Lower numbers mean a smaller file and less memory, at a slight cost in quality.
  - `Q4_K_M`: best default balance
  - `Q5_K_M` / `Q6_K`: a bit better, a bit bigger
  - `Q8_0`: near-original quality, about twice the size of Q4
  - `Q2` / `Q3`: only if you're really tight on memory

---

## What it's good (and not good) at

**Good at:**
- Summarizing and rewriting text
- Drafting emails, messages and captions
- Pulling info out of messy text (names, dates, lists)
- Brainstorming and simple Q&A
- Basic coding help
- Anything private you don't want to send to a cloud service

**Not great at:**
- Current events (no internet, and its knowledge stops at its training date)
- Facts that have to be correct, since it can confidently make things up
- Long, complex reasoning or very long documents (big cloud models are still much stronger here)

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Very slow / computer freezes | Model is too big for your RAM. Drop a size tier |
| `could not connect to ollama` | Run `ollama serve` or open the Ollama app |
| Model rambles or shows `<think>` text | Qwen3 "thinks out loud" by default. Add `/no_think` to your message |
| Running out of disk | `ollama list` then `ollama rm <model>` |

---

## Is it really offline?

Yes. The internet is only needed to **download** the tool and the model. After that, turn off Wi-Fi and everything still works. Nothing you type is sent anywhere.
