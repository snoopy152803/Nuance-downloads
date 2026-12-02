# Nuance — downloads

Releases of **Nuance**, a small assistant that runs on your own computer.
It shows its working, names its sources, and asks before it acts.

**This repository holds downloads only.** There is no source code here.

## Which one

| | Size | |
|---|---|---|
| **Nuance-basic.zip** | ~7 MB | The program. On first run it fetches the model server and models (~11 GB) over the network. **Start here.** |
| **Nuance-full** | ~14 GB | Everything included — no network needed. Split into parts because GitHub caps each file at 2 GB. |

Both are in [Releases](../../releases/latest).

## Putting the full bundle back together

1. Download **every** `Nuance-full.7z.0NN` file into one folder.
2. Open `Nuance-full.7z.001` with [7-Zip](https://www.7-zip.org/) and extract. It reads the other parts by itself.
3. Double-click `START HERE.cmd`.

If that sounds like a lot, use **Nuance-basic.zip** instead — it is the same program and fetches what it needs the first time it runs.

## Try it in a browser first

[nuance-llm.vercel.app](https://nuance-llm.vercel.app) runs the parts that need no model — dates, conversions, arithmetic, looking things up with sources — and can load a small model on your own GPU.

## Licences

The full bundle redistributes third-party software and model weights under their own licences, all included in its `licenses\` folder:

- **Built with Llama** — Llama 3.2 is licensed under the Llama 3.2 Community License, Copyright © Meta Platforms, Inc. All Rights Reserved.
- **Qwen2.5** — Apache License 2.0, Alibaba Cloud.
- **Ollama** — MIT License.
