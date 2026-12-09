# Changelog

Cada versão corresponde a um episódio da série (tag `epNN`).

## Notas: 2026-12-09

- **Transcrição:** deixámos de correr o servidor de transcrição no nosso PC (a 2026-12-06). O código não mudou e continua no repositório; o README diz agora que não é uma peça que usemos no dia a dia.
- **Ollama:** os comandos criam agora o modelo com o nome `kcu`, o mesmo do título e do Modelfile (antes diziam `qwen-pt`).

## Mudança de casa: 2026-12-03

- O repositório passou da KCU Services para o **KCU Lab** ([github.com/KCUuLAB](https://github.com/KCUuLAB)), onde ficam as ferramentas grátis que aparecem nos vídeos. Os links antigos continuam a funcionar. Se já o tinhas clonado: `git remote set-url origin https://github.com/KCUuLAB/kcu-ia-local`.

## [ep00] Primeira versão pública: 2026-11-24

- **Transcrição:** servidor compatível com a API da OpenAI (`/v1/audio/transcriptions`) com faster-whisper e Whisper large-v3-turbo; tempos por palavra; respostas `json`, `text`, `srt`, `vtt` e `verbose_json`; liberta o ComfyUI e o Ollama antes de carregar e sai da placa quando fica parado.
- **Ollama:** Modelfile que põe o Qwen 3.5 9B a responder em português de Portugal (o nosso modelo "kcu").
- **Pipeline ComfyUI:** `pipeline.py` com os passos `imagem` (Z-Image Turbo), `editar` (Qwen-Image-Edit 2511), `video` (Wan 2.2 I2V, com primeira e última imagem opcionais), `ultimo-fotograma` e `suavizar`; quatro fluxos em formato API.
