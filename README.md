# Qwen3.8-27B Uncensored on Kaggle (2x Tesla T4)

Run the **DavidAU Qwen3.8-27B Heretic Uncensored** GGUF model for free on a
Kaggle notebook with two Tesla T4 GPUs, with a minimal in-notebook chat UI.

![Kaggle](https://img.shields.io/badge/Kaggle-GPU%20T4%20x2-20BEFF)
![Ollama](https://img.shields.io/badge/Ollama-GGUF-black)
![Model](https://img.shields.io/badge/Model-Qwen3.8--27B%20Q4__K__M-purple)

## What you get

- Regular (non-MTP) **Q4_K_M** quant, 18 GB, split across both T4s by Ollama
- One-cell chat UI: **Think OFF / Think ON**, show thinking, context,
  max tokens, plus a collapsed Settings panel (system prompt, temperature,
  top-p, top-k, repeat penalty, seed)
- Streaming replies with first-token time and tok/s in the status line
- Send / Stop / Clear chat, history kept inside the UI cell

Measured on Kaggle, Dec 14, 2026: 100% GPU, VRAM 7.2 + 9.2 GiB,
first token under 1s after load, about **13 tok/s**.
First model load takes about **2.5 minutes**. That is normal, not a hang.

## Requirements

- A Kaggle account with a **verified phone number** (needed for GPU + internet)
- Notebook settings: Accelerator = **GPU T4 x2**, Internet = **On**
- Keep the notebook **private**

## How to run

1. Download [`qwen27b-uncensored-kaggle.ipynb`](qwen27b-uncensored-kaggle.ipynb)
2. On Kaggle: **Create > New Notebook**, then import the `.ipynb` file
   (File menu > Import Notebook, or drag the file in)
3. Set Accelerator to **GPU T4 x2** and Internet to **On**
4. Run cells 1 to 6 top to bottom, one by one
   - Cell 2 installs Ollama (installs `zstd` first, Kaggle does not ship it)
   - Cell 4 downloads the 18 GB GGUF and imports it as `qwen-uncensored`
   - Cell 5 loads the model into both GPUs (about 2.5 min first time)
   - Cell 6 opens the chat UI
5. Chat. **Think OFF** is fast and direct, **Think ON** reasons first and is slower.

Kaggle sessions die when idle or after the time limit, and the model is gone
with the session. Next session, run the cells again; it re-downloads.
Weekly GPU quota is about 30 hours.

## Why not `ollama pull hf.co/...`?

The Hugging Face repo name is 85 characters and Ollama caps each model-name
part at 80, so `ollama pull hf.co/...` always fails with
`400 Bad Request: invalid model name`, with any tag.
This notebook downloads the exact GGUF file directly and imports it under the
short name `qwen-uncensored` instead. The repo also contains three different
Q4_K_M files, so the exact filename matters; this notebook uses the regular
non-MTP one.

## Settings guide

| Setting | Default | Notes |
|---|---|---|
| Think | OFF | ON = reasoning first, much slower first answer token |
| Context | 8192 | Changing it reloads the model (~2.5 min). 16384 should fit. |
| Max tokens | 1024 | Raise to 2048+ for long code or stories |
| Temp / Top-p / Top-k | 1.0 / 0.95 / 20 | The model's own sampler defaults |
| Repeat penalty | 1.0 | Raise slightly if it loops |
| Seed | -1 | -1 = random. Fixed seed + same settings = repeatable reply |

## Troubleshooting

- **`invalid model name` on pull** — expected for this repo, see above.
  Use cell 4, do not try `hf.co` pull.
- **Ollama install fails** — missing `zstd`. Cell 2 installs it first.
- **First reply takes minutes** — model load is about 2.5 min, cell 5 does
  it explicitly so chat starts fast. Think ON adds reasoning time on top.
- **Chat text overlaps buttons** — old UI versions set a fixed chat-box
  height, which Kaggle ignores. This version lets the box grow; Clear resets it.
- **CPU instead of GPU in `ollama ps`** — check Accelerator is really
  GPU T4 x2 and cell 1 shows two cards.

## Model credit

Model: [DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF](https://huggingface.co/DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF)
on Hugging Face. All model credit goes to its creator.
"Uncensored" is the creator's label; the model can still refuse, hallucinate,
or write wrong code. Test outputs before trusting them.

## Notes

- The Ollama server binds to `127.0.0.1` only. Do not expose it through a
  public tunnel without a password in front of it.
- Use it responsibly and only on systems and accounts you own or have
  permission to test.
