<div align="center"><a name="readme-top"></a>

<img src=".github/capa-en.png" alt="KCU IA Local" width="100%">

# KCU IA Local

**AI running at home: transcription, text and image to video, with no cloud.**

**English** · [Português (Portugal)](README.pt-PT.md)

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Ideas](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![Check](https://github.com/KCUuLAB/kcu-ia-local/actions/workflows/verificar.yml/badge.svg)](https://github.com/KCUuLAB/kcu-ia-local/actions/workflows/verificar.yml) [![][licenca]](LICENSE) [![][commit]](https://github.com/KCUuLAB/kcu-ia-local/commits) [![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Contents</kbd></summary>

- [How it fits together](#how-it-fits-together)
- [1. Local transcription](#1-local-transcription)
- [2. Ollama: Qwen in European Portuguese](#2-ollama-qwen-in-european-portuguese)
- [3. ComfyUI pipeline](#3-comfyui-pipeline)
- [💬 Community](#-community)
- [Model licences](#model-licences)
- [Episodes](#episodes)
- [FAQ](#faq)
- [More from KCU Lab](#more-from-kcu-lab)
- [Licence](#licence)

</details>

> **This is an idea, not a product.** It is how we run AI on our own PC, with no cloud and no monthly fees. It is here for free for anyone who wants to take it and adapt it to their own setup. No support and no warranty.

Three pieces of local AI that we built for our home server, now with nothing of ours left inside (we no longer run the transcription: see the note in section 1):

1. **[Transcription](transcricao/)**: a server with the same API as OpenAI that transcribes audio and video with Whisper large-v3-turbo, with per-word timings. Before loading, it frees the graphics card (it asks ComfyUI and Ollama to let go of their models).
2. **[Ollama in pt-PT](ollama/)**: a Modelfile that makes Qwen 3.5 9B always answer in **European Portuguese**.
3. **[ComfyUI pipeline](comfyui-pipeline/)**: image (Z-Image Turbo) → editing with the same character (Qwen-Image-Edit 2511) → video (Wan 2.2), all from the command line.

## How it fits together

```mermaid
flowchart LR
    subgraph clientes["Your programs"]
        n8n["n8n, scripts, apps<br/>(OpenAI clients)"]
        cli["Command line"]
    end

    subgraph pc["PC with an NVIDIA card"]
        stt["Transcription server<br/>Whisper large-v3-turbo<br/>port 8000"]
        comfy["ComfyUI<br/>port 8188"]
        pipe["pipeline.py"]
    end

    subgraph llm["PC or Mac with Ollama"]
        ollama["Ollama<br/>Qwen 3.5 9B in pt-PT<br/>port 11434"]
    end

    n8n -- "audio or video" --> stt
    stt -- "text and per-word timings" --> n8n
    n8n -- "text to summarise, translate, answer" --> ollama
    cli --> pipe
    pipe -- "image, then editing, then video" --> comfy
    stt -. "before loading: /free" .-> comfy
    stt -. "before loading: unload models" .-> ollama
```

The three pieces are independent: you can use just one. When they are on the same machine, the transcription server makes sure they do not fight over the card's memory.

---

## 1. Local transcription

> **Note (2026-12-06):** we took this server off our PC and no longer use it day to day. The code stays here as it was in the first version, for anyone who wants to set it up.

A FastAPI server with [faster-whisper](https://github.com/SYSTRAN/faster-whisper) and the **Whisper large-v3-turbo** model. It speaks the same language as the OpenAI API: any client that accepts another base address works without changes.

**What it does**

- `POST /v1/audio/transcriptions` accepts audio **or video** (anything ffmpeg can read, MP4 included).
- Answers in `json`, `text`, `srt`, `vtt` or `verbose_json`. With `timestamp_granularities[]=word` it returns each word with a start and an end (word-by-word subtitles, automatic cuts).
- It loads the model only on the first request and takes it off the card after 5 minutes idle, so the GPU stays free for games and other work.
- Before loading, if the card is short on memory: it waits for ComfyUI to finish the job in progress (it never interrupts it), unloads the Ollama models and asks ComfyUI to free its memory.
- `GET /v1/gpu` shows the free memory and who is using it; `POST /v1/gpu/libertar` frees everything before a heavy job.
- Optional API key (`Authorization: Bearer ...`).

**Requirements**

- Python 3.10 or newer and [ffmpeg](https://ffmpeg.org) on the PATH.
- NVIDIA card with **about 4 GB of free VRAM** (the turbo model in `float16` uses ~3.5 GB). A 20-minute file transcribes in under half a minute on a recent card.
- Without an NVIDIA card it also runs, on the CPU (`TRANSCRICAO_DISPOSITIVO=cpu`, `TRANSCRICAO_PRECISAO=int8`), but much more slowly.

**Install and run**

```powershell
cd transcricao
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.\iniciar.ps1
```

On Linux/macOS: `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && ./iniciar.sh`.

The model (~1.6 GB) downloads itself from Hugging Face on the first request. To test: `.venv\Scripts\python testar.py gravacao.mp3 --palavras`.

To start with Windows, create a scheduled task "at logon" that runs `powershell -ExecutionPolicy Bypass -File <pasta>\transcricao\iniciar.ps1`.

**Settings that matter**

| Variable | Default | Note |
|---|---|---|
| `TRANSCRICAO_HOST` | `127.0.0.1` | To use it from another device, `0.0.0.0` **with** `TRANSCRICAO_API_KEY`, and only inside a VPN or private network. |
| `TRANSCRICAO_IDIOMA` | *(auto-detect)* | `pt` stops a short audio clip from being detected as Spanish. |
| `TRANSCRICAO_IDLE_SEGUNDOS` | `300` | How long the model stays on the card without use. |
| `TRANSCRICAO_COMFY_URL` / `TRANSCRICAO_OLLAMA_URL` | local | Who to free before loading. If they do not exist, they are ignored. |

The full list is in [transcricao/README.md](transcricao/README.md).

---

## 2. Ollama: Qwen in European Portuguese

Small models tend to slip into Brazilian Portuguese. This [Modelfile](ollama/Modelfile) gives **Qwen 3.5 9B** a system prompt that forces it to answer in pt-PT, with vocabulary from Portugal, and the sampling parameters recommended for the model.

**Requirements**: a recent [Ollama](https://ollama.com); **7–8 GB** of free VRAM (or a Mac with Apple Silicon and 16 GB of memory).

```sh
cd ollama
ollama pull qwen3.5:9b
ollama create kcu -f Modelfile
ollama run kcu "What is a GPU?"
```

To use it from OpenAI clients: address `http://127.0.0.1:11434/v1`, model `kcu`. More in [ollama/README.md](ollama/README.md).

---

## 3. ComfyUI pipeline

A command-line script that sends workflows to your [ComfyUI](https://github.com/comfyanonymous/ComfyUI) through the API and downloads the results:

| Step | Model | Result | Typical time* |
|---|---|---|---|
| `imagem` | Z-Image Turbo, 8 steps | Starting image (character, scene) | ~5 s per image |
| `editar` | Qwen-Image-Edit 2511 + Lightning 4-step LoRA | The same character in a new scene, 720x1280 | ~30 s |
| `video` | Wan 2.2 I2V 14B fp8 (high + low noise) + lightx2v 4-step LoRA | 5 s clip at 16 fps; with `--fim`, first and last image | 2–5 min |
| `ultimo-fotograma` | ffmpeg | PNG of the end of the clip, to chain the next shot | - |
| `suavizar` | ffmpeg (minterpolate) | Clip at 32 fps and 1080x1920 | ~1 min |

\* On a high-end NVIDIA card; it varies a lot with the card and the resolution.

**Requirements**

- A recent ComfyUI (the `TextEncodeQwenImageEditPlus`, `WanFirstLastFrameToVideo`, `CreateVideo` and `SaveVideo` nodes are in the core).
- NVIDIA card: **16 GB of VRAM or more** recommended for Wan 2.2 14B in fp8, and **32–64 GB of RAM** (ComfyUI swaps the high/low noise models between the card and RAM). With 12 GB it works, more slowly. Image and editing fit in 12 GB.
- Python 3.9+ (standard library only) and ffmpeg for `ultimo-fotograma` and `suavizar`.

**Models** (put each file in the folder shown, inside `ComfyUI/models/`)

| File | Folder | Where from |
|---|---|---|
| `z_image_turbo_bf16.safetensors` | `diffusion_models` | [Comfy-Org/z_image_turbo](https://huggingface.co/Comfy-Org/z_image_turbo) |
| `qwen_3_4b.safetensors` | `text_encoders` | [Comfy-Org/z_image_turbo](https://huggingface.co/Comfy-Org/z_image_turbo) |
| `ae.safetensors` | `vae` | [Comfy-Org/z_image_turbo](https://huggingface.co/Comfy-Org/z_image_turbo) |
| `qwen_image_edit_2511_fp8mixed.safetensors` | `diffusion_models` | [Comfy-Org/Qwen-Image-Edit_ComfyUI](https://huggingface.co/Comfy-Org/Qwen-Image-Edit_ComfyUI) |
| `qwen_2.5_vl_7b_fp8_scaled.safetensors` | `text_encoders` | [Comfy-Org/Qwen-Image_ComfyUI](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI) |
| `qwen_image_vae.safetensors` | `vae` | [Comfy-Org/Qwen-Image_ComfyUI](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI) |
| `Qwen-Image-Edit-2511-Lightning-4steps-V1.0-bf16.safetensors` | `loras` | [lightx2v/Qwen-Image-Edit-2511-Lightning](https://huggingface.co/lightx2v/Qwen-Image-Edit-2511-Lightning) |
| `wan2.2_i2v_high_noise_14B_fp8_scaled.safetensors` and `..._low_noise_...` | `diffusion_models` | [Comfy-Org/Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged) |
| `wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors` and `..._low_noise...` | `loras` | [Comfy-Org/Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged) |
| `umt5_xxl_fp8_e4m3fn_scaled.safetensors` | `text_encoders` | [Comfy-Org/Wan_2.1_ComfyUI_repackaged](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged) |
| `wan_2.1_vae.safetensors` | `vae` | [Comfy-Org/Wan_2.2_ComfyUI_Repackaged](https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged) |

If you use other variants (e.g. `z_image_turbo_int8_convrot`, `qwen_3_4b_fp8_mixed` to save VRAM), change the names in `config.json`.

**Run**

```sh
cd comfyui-pipeline
cp config.exemplo.json config.json
python pipeline.py imagem --nome robo --n 4 --texto "A small friendly red robot, full body, plain studio background, 3D render"
python pipeline.py editar --img saida/robo_1.png --nome cena1 --texto "Keep the robot from image 1 exactly the same. It stands in a sunny greenhouse."
python pipeline.py video  --img saida/cena1_1.png --nome cena1 --texto "The robot turns its head and waves. Gentle camera push in."
```

**Settings that matter** (`config.json`)

| Field | Default | Note |
|---|---|---|
| `comfy_url` | `http://127.0.0.1:8188` | Also through `COMFY_URL`. |
| `pasta_saida` | `saida` | Relative to the folder where you run the command. Also through `PIPELINE_SAIDA`. |
| `modelos.*` | names above | Change them here if you have other variants. |
| `tamanhos.video` | `720x1280` | Vertical 9:16. Below 720 wide, a lot of detail is lost; above, the time goes up a lot. |

A full example, with shot chaining, is in [comfyui-pipeline/README.md](comfyui-pipeline/README.md).

---

<div align="right">

[![][voltar]](#readme-top)

</div>

## 💬 Community

| | |
|---|---|
| 💬 **[KCU Estúdio Discord](https://discord.gg/PB48nVT9Ze)** | Chat, ask questions and get private help by ticket. |
| 💡 **[Ideas on GitHub](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)** | Suggest improvements: the good ones go in, with your name. |
| ▶️ **[KCU Lab on YouTube](https://www.youtube.com/@KCUuLab)** | Full videos, from start to finish, with no cuts. |

## Model licences

This repository **does not include model weights**: only links. Each model has its own licence, which you have to respect:

| Model | Licence |
|---|---|
| [Whisper large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo) (OpenAI) and the [faster-whisper conversion](https://huggingface.co/mobiuslabsgmbh/faster-whisper-large-v3-turbo) | MIT |
| [Qwen 3.5 9B](https://huggingface.co/Qwen/Qwen3.5-9B) (Alibaba Qwen) | Apache 2.0 |
| [Z-Image Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) (Tongyi-MAI) | Apache 2.0 |
| [Qwen-Image-Edit 2511](https://huggingface.co/Qwen/Qwen-Image-Edit-2511) (Alibaba Qwen) | Apache 2.0 |
| [Qwen-Image-Edit 2511 Lightning](https://huggingface.co/lightx2v/Qwen-Image-Edit-2511-Lightning) (lightx2v) | Apache 2.0 |
| [Wan 2.2 I2V A14B](https://huggingface.co/Wan-AI/Wan2.2-I2V-A14B) (Wan-AI) | Apache 2.0 |
| [Wan 2.2 Lightning](https://huggingface.co/lightx2v/Wan2.2-Lightning) (lightx2v) | Apache 2.0 |

Licences checked on the model pages on 24 November 2026. Check them yourself before you use them: they can change.

## Episodes

The YouTube series shows these tools being used and improved with no cuts. Each episode has a version of the code (`ep01`, `ep02`…) so you can see exactly what appeared in the video.

| Ep. | Video | Code | What changed |
|---|---|---|---|
| 00 | *coming soon* | [ep00](../../tree/ep00) | First public version |

What changed in each version is in the [CHANGELOG](CHANGELOG.md).

## FAQ

**Do I need an NVIDIA card?**
For ComfyUI, yes (Wan 2.2 without a card is not practical). The transcription runs on the CPU, more slowly. Ollama runs well on a Mac with Apple Silicon.

**Can I have all three pieces on the same PC?**
You can. The transcription frees ComfyUI and Ollama before loading, and leaves the card by itself when it sits idle. Before a heavy video, call `POST /v1/gpu/libertar` to also unload Whisper and Ollama.

**Does the transcription server interrupt ComfyUI?**
No. If ComfyUI is working, it waits for it to finish (up to 30 minutes) before asking it to free memory.

**Can I open the transcription server to the internet?**
You should not. Leave it on `127.0.0.1` or, for other devices, use a private network (VPN) with `TRANSCRICAO_API_KEY` set.

**The model still answers me in Brazilian Portuguese.**
It happens with isolated words. Reinforce the `SYSTEM` line with the terms that show up wrong for you and run `ollama create` again.

**The video comes out jerky.**
Wan 2.2 generates at 16 fps. Use `python pipeline.py suavizar clip.mp4 --fps 32`.

**The character changes from shot to shot.**
Generate each scene with `editar` from the same reference image and only then animate. To continue a shot, use `ultimo-fotograma` instead of generating a new image.

**I have an idea or a question.**
Go to the [Discussions](https://github.com/orgs/KCUuLAB/discussions). Ideas that go in appear in the CHANGELOG with your name.

<div align="right">

[![][voltar]](#readme-top)

</div>

## More from KCU Lab

- [kcu-stack](https://github.com/KCUuLAB/kcu-stack): the rest of our home server.
- Other tools at [github.com/KCUuLAB](https://github.com/KCUuLAB) and the videos on [YouTube](https://www.youtube.com/@KCUuLab).

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE): you can use, study, change and share this **for personal, non-commercial use**. Selling, reselling or using this in a business needs permission: talk to us on Instagram [@kcuu.lab](https://www.instagram.com/kcuu.lab).

The licence covers the code and the documentation in this repository, not the models (see [Model licences](#model-licences)).

**Brand and images:** the KCU name, the logos and the product images belong to KCU Lab, all rights reserved. The licence covers only the code and the documentation. See [MARCA.md](MARCA.md).

<div align="right">

[![][voltar]](#readme-top)

</div>

[voltar]: https://img.shields.io/badge/VOLTAR_AO_TOPO-151515?style=flat-square&labelColor=black
[discord]: https://img.shields.io/badge/Discord-community-5865F2?style=flat-square&labelColor=black&logo=discord&logoColor=white
[discord-link]: https://discord.gg/PB48nVT9Ze
[instagram]: https://img.shields.io/badge/Instagram-kcuu.lab-E4405F?style=flat-square&labelColor=black&logo=instagram&logoColor=white
[instagram-link]: https://www.instagram.com/kcuu.lab/
[youtube]: https://img.shields.io/badge/YouTube-KCU_Lab-FF0000?style=flat-square&labelColor=black&logo=youtube&logoColor=white
[youtube-link]: https://www.youtube.com/@KCUuLab
[loja]: https://img.shields.io/badge/Loja-Whop-FA4616?style=flat-square&labelColor=black
[loja-link]: https://whop.com/kcu-services/
[licenca]: https://img.shields.io/badge/licence-PolyForm_NC_1.0-E2B04A?style=flat-square&labelColor=black
[commit]: https://img.shields.io/github/last-commit/KCUuLAB/kcu-ia-local?style=flat-square&labelColor=black&color=E2B04A&label=updated
