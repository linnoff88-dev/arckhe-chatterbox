[![arckhe-chatterbox — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-chatterbox/)

![Chatterbox Turbo Image](./Chatterbox-Turbo.jpg)

# Chatterbox TTS

[![Ouvir demos](https://img.shields.io/badge/ouvir-demos_de_áudio-blue)](https://resemble-ai.github.io/chatterbox_turbo_demopage/)
[![HuggingFace Spaces](https://huggingface.co/datasets/huggingface/badges/resolve/main/open-in-hf-spaces-sm.svg)](https://huggingface.co/spaces/ResembleAI/chatterbox-turbo-demo)
[![Avaliação Podonos](https://static-public.podonos.com/badges/insight-on-pdns-sm-dark.svg)](https://podonos.com/resembleai/chatterbox)
[![Discord](https://img.shields.io/discord/1377773249798344776?label=entrar%20no%20discord&logo=discord&style=flat)](https://discord.gg/rJq9cRJBJ6)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)
[![Downloads HF](https://img.shields.io/badge/downloads-1M%2B-orange)](https://huggingface.co/ResembleAI)
[![GitHub Stars](https://img.shields.io/github/stars/resemble-ai/chatterbox?style=flat&label=stars)](https://github.com/resemble-ai/chatterbox)

_Desenvolvido com ♥️ por <a href="https://resemble.ai" target="_blank"><img width="100" alt="resemble-logo" src="https://github.com/user-attachments/assets/35cf756b-3506-4943-9c72-c05ddfa4e525" /></a>_

---

## O que é o Chatterbox?

**Chatterbox** é uma família de três modelos de síntese de voz (TTS) de código aberto, estado da arte, desenvolvidos pela **Resemble AI**. Lançado sob licença **MIT** (uso comercial livre), o Chatterbox ultrapassou **1 milhão de downloads** no HuggingFace e superou soluções comerciais como ElevenLabs em testes cegos — com **63,75% de preferência dos usuários**.

### Histórico de Lançamentos

| Data | Evento |
|------|--------|
| **Maio 2025** | Lançamento do **Chatterbox** original (500M, inglês, MIT) — primeiro TTS open-source com controle de exageração emocional. Atingiu 11.000+ estrelas no GitHub em poucas semanas |
| **Setembro 2025** | Lançamento do **Chatterbox-Multilingual** (500M, 23 idiomas) |
| **Dezembro 2025** | Lançamento do **Chatterbox-Turbo** (350M, inglês) — avaliação Podonos publicada em 12/12/2025. Superou ElevenLabs em 63,75% de preferência |

### Por que escolher o Chatterbox?

| Critério | Chatterbox | ElevenLabs / Cartesia |
|----------|-----------|----------------------|
| Licença | **MIT (gratuito e comercial)** | Proprietário (pago) |
| Voice Clone | **Zero-shot, sem treinamento** | Requer conta paga |
| Qualidade | **Avaliado superior em testes cegos** | Referência de mercado |
| Self-hosted | **Sim, 100% offline** | Não |
| Watermark IA | **Sim (Perth, imperceptível)** | Não |
| Idiomas | **23 idiomas (modelo MTL)** | Varia por plano |

---

## Família de Modelos

<img width="1200" height="600" alt="Podonos Turbo Eval" src="https://storage.googleapis.com/chatterbox-demo-samples/turbo/podonos_turbo.png" />

### ⚡ Comparativo dos Modelos

| Modelo | Parâmetros | Idiomas | Destaques | Melhor Para | Demo | Exemplos |
|:-------|:----------:|:-------:|:----------|:------------|:----:|:--------:|
| **Chatterbox-Turbo** | **350M** | **Inglês** | Tags paralingüísticas, 1-step decoder, menor VRAM | Voice agents em tempo real, produção | [Demo](https://huggingface.co/spaces/ResembleAI/chatterbox-turbo-demo) | [Ouvir](https://resemble-ai.github.io/chatterbox_turbo_demopage/) |
| **Chatterbox-Multilingual** | 500M | **23 idiomas** | Zero-shot cloning cross-language, backbone Llama | Localização, dublagem, aplicações globais | [Demo](https://huggingface.co/spaces/ResembleAI/Chatterbox-Multilingual-TTS) | [Ouvir](https://resemble-ai.github.io/chatterbox_demopage/) |
| **Chatterbox** (English) | 500M | Inglês | Controles CFG e Exaggeration, backbone Llama | TTS criativo, controle expressivo fino | [Demo](https://huggingface.co/spaces/ResembleAI/Chatterbox) | [Ouvir](https://resemble-ai.github.io/chatterbox_demopage/) |

---

## Arquitetura Técnica

O pipeline segue dois estágios principais:

```
Texto + Embedding de Voz (256-dim)
         │
         ▼
┌─────────────────────┐
│   T3 (LLM)          │  GPT2 (Turbo) ou Llama (English/MTL)
│   Texto → Tokens    │  Vocabulário: 704 (EN) / 2454 (MTL)
│   de Fala @ 25 Hz   │
└─────────────────────┘
         │
         ▼
┌─────────────────────┐
│   S3Gen (CFM)        │  Flow Matching (Diffusion)
│   Tokens → Mel       │  1 step (Turbo) ou 10 steps (outros)
│   Spectrograma       │  Entrada: S3_SR = 16.000 Hz
└─────────────────────┘
         │
         ▼
┌─────────────────────┐
│   HiFiGAN Vocoder   │  Mel → Áudio WAV
│   Saída @ 24 kHz    │  S3GEN_SR = 24.000 Hz
└─────────────────────┘
         │
         ▼
┌─────────────────────┐
│   Perth Watermark   │  Marca d'água neural imperceptível
└─────────────────────┘
```

### Detalhes por Componente

**T3 — Text-to-Speech-Token:**
- Backbone: GPT2 (Turbo / 350M) ou Llama (English & MTL / 500M)
- Taxa de saída: 25 Hz de tokens de fala
- Condicionado por: tokens de texto + embedding de locutor (256 dims)
- Treinado em: **500.000 horas de áudio limpo**
- Vocabulário: 704 tokens (inglês) / 2.454 tokens (multilingual)

**S3Gen — Token-to-Audio:**
- Decoder: `CausalMaskedDiffWithXvec` (Flow Matching)
- Turbo: **1 passo** — viabiliza latência ultra-baixa
- English/MTL: 10 passos — maior qualidade/expressividade
- Vocoder final: HiFTGenerator → 24 kHz

**VoiceEncoder:**
- Extrai embeddings de 256 dimensões do áudio de referência
- Condiciona tanto T3 quanto S3Gen
- Referência processada a 16 kHz (S3_SR)

---

## Instalação

### Via pip (recomendado)

```bash
pip install chatterbox-tts
```

### A partir do código-fonte (para desenvolvimento)

```bash
# Criar ambiente isolado (Python 3.11 recomendado)
conda create -yn chatterbox python=3.11
conda activate chatterbox

git clone https://github.com/resemble-ai/chatterbox.git
cd chatterbox
pip install -e .
```

> **Nota:** As dependências estão fixadas no `pyproject.toml` para garantir consistência. Desenvolvido e testado em Python 3.11 no Debian 11.

### Instalação em hardware Blackwell / CUDA 13.0 (GB10, RTX 50xx)

Para GPUs com compute capability ≥ 12.0 (Blackwell) usando CUDA 13.0:

```bash
conda create -yn chatterbox python=3.11
conda activate chatterbox

# torch com suporte CUDA 13.0 para ARM64/x86
pip install torch==2.10.0+cu130 torchaudio==2.10.0+cu130 \
    --index-url https://download.pytorch.org/whl/cu130

# Chatterbox sem sobrescrever torch
pip install -e . --no-deps

# Dependências críticas (versões obrigatórias)
pip install transformers==4.46.3 safetensors==0.5.3 \
    diffusers==0.29.0 "numpy>=1.24.0,<1.26.0" \
    soundfile s3tokenizer resemble-perth
```

> **Aviso esperado:** PyTorch 2.10 reporta `UserWarning` sobre compute capability 12.1 vs máximo suportado 12.0. Apenas informativo — CUDA funciona normalmente.

---

## Uso

### Chatterbox-Turbo (Inglês, Alta Velocidade)

```python
import soundfile as sf
import torch
from chatterbox.tts_turbo import ChatterboxTurboTTS

# Carregar modelo
model = ChatterboxTurboTTS.from_pretrained(device="cuda")

# Geração simples (voz padrão)
text = "Hello! Welcome to Chatterbox TTS, the fastest open-source voice synthesis."
wav = model.generate(text)

# Com tags paralingüísticas
text_expressivo = (
    "Hi there! [chuckle] Great to hear from you. "
    "Let me check that for you [cough] — just one moment!"
)
wav = model.generate(text_expressivo)

# Com clonagem de voz (arquivo de referência ~10s, mono, 24 kHz)
wav = model.generate(text, audio_prompt_path="sua_voz_referencia.wav")

# Salvar áudio
audio_np = wav.squeeze().cpu().numpy()
sf.write("saida.wav", audio_np, model.sr)  # sr = 24000
```

### Chatterbox English (500M, Controle Expressivo)

```python
import soundfile as sf
import torch
from chatterbox.tts import ChatterboxTTS

model = ChatterboxTTS.from_pretrained(device="cuda")

text = "This is a test of the Chatterbox English model with expressive controls."

# Parâmetros de expressividade
# exaggeration: 0.0 (neutro) → 1.0 (muito expressivo), padrão 0.5
# cfg_weight: controla aderência à voz de referência, padrão 0.5
wav = model.generate(text, exaggeration=0.7, cfg_weight=0.3)

# Com voz clonada
wav = model.generate(text, audio_prompt_path="referencia.wav", exaggeration=0.5)

audio_np = wav.squeeze().cpu().numpy()
sf.write("saida_en.wav", audio_np, model.sr)
```

### Chatterbox-Multilingual (23 Idiomas)

```python
import soundfile as sf
import torch
from chatterbox.mtl_tts import ChatterboxMultilingualTTS

model = ChatterboxMultilingualTTS.from_pretrained(device="cuda")

# Português (PT)
texto_pt = "Olá! Este é um teste do modelo Chatterbox Multilingual em português."
wav = model.generate(texto_pt, language_id="pt")

# Francês
texto_fr = "Bonjour! Voici un exemple en français avec le modèle multilingue."
wav_fr = model.generate(texto_fr, language_id="fr")

# Espanhol com clone de voz cross-language
texto_es = "Hola! Este es un ejemplo de clonación de voz entre idiomas."
wav_clone = model.generate(
    texto_es,
    language_id="es",
    audio_prompt_path="referencia_pt.wav"  # voz em PT, fala em ES
)

# Salvar
audio_np = wav.squeeze().cpu().numpy()
sf.write("saida_pt.wav", audio_np, model.sr)
```

---

## Tags Paralingüísticas (Turbo)

O modelo Turbo suporta inserção nativa de eventos de fala naturais diretamente no texto:

| Tag | Efeito |
|-----|--------|
| `[chuckle]` | Riso suave / risada leve |
| `[laugh]` | Gargalhada |
| `[cough]` | Tosse |
| `[sigh]` | Suspiro |
| `[gasp]` | Ofego / surpresa |

**Exemplo:**
```python
text = (
    "Sarah here from support [chuckle], how can I help you today? "
    "[cough] Sorry about that — let me pull up your account."
)
wav = model.generate(text, audio_prompt_path="agente_voz.wav")
```

---

## Idiomas Suportados (Multilingual)

Árabe (ar) • Dinamarquês (da) • Alemão (de) • Grego (el) • **Inglês (en)** • **Espanhol (es)** • Finlandês (fi) • **Francês (fr)** • Hebraico (he) • Hindi (hi) • Italiano (it) • Japonês (ja) • Coreano (ko) • Malaio (ms) • Holandês (nl) • Norueguês (no) • Polonês (pl) • **Português (pt)** • Russo (ru) • Sueco (sv) • Suaíli (sw) • Turco (tr) • Chinês (zh)

> 23 idiomas no total. Clone de voz cross-language suportado: forneça referência em um idioma e gere em outro.

---

## Clonagem de Voz Zero-Shot

### Como funciona

1. Forneça um áudio de referência (mínimo **5 segundos**, ideal **10+ segundos**)
2. O `VoiceEncoder` extrai embedding de 256 dimensões da voz
3. T3 e S3Gen são condicionados pelo embedding — **nenhum treinamento necessário**
4. A voz clonada é gerada em qualquer idioma suportado

### Requisitos do áudio de referência

| Parâmetro | Recomendado |
|-----------|-------------|
| Duração | 10s+ (mínimo 5s para Turbo) |
| Formato | WAV, mono |
| Sample rate | 16–24 kHz |
| Qualidade | Sem ruído de fundo, voz clara |
| Conteúdo | Fala contínua, sem música |

### Extraindo referência de um vídeo

```bash
# Extrair áudio de um MP4 (10 segundos, pular os 2 primeiros)
ffmpeg -i video.mp4 -vn -ac 1 -ar 24000 \
       -ss 2 -t 10 -c:a pcm_s16le referencia.wav
```

---

## Parâmetros de Controle (English / Multilingual)

| Parâmetro | Padrão | Descrição |
|-----------|--------|-----------|
| `exaggeration` | `0.5` | Intensidade expressiva. `0.7+` para fala dramática |
| `cfg_weight` | `0.5` | Aderência à voz de referência. `0.3` melhora ritmo para locutores rápidos |
| `audio_prompt_path` | `None` | Caminho para arquivo WAV de referência de voz |
| `language_id` | —  | Código do idioma (apenas Multilingual) ex: `"pt"`, `"en"`, `"fr"` |

**Dicas:**
- Para fala neutra e consistente: `exaggeration=0.5, cfg_weight=0.5`
- Para fala expressiva/dramática: `exaggeration=0.7, cfg_weight=0.3`
- Se referência tem ritmo rápido: reduza `cfg_weight` para ~0.3

---

## Performance e Requisitos de Hardware

### Real-Time Factor (RTF) — Benchmark Oficial

| Plataforma | RTF | Contexto |
|-----------|:---:|----------|
| RTX 4090 (streaming) | **0,499** | Gera 2× mais rápido que o tempo real |
| Serviço comercial Resemble AI | — | Latência ao primeiro chunk **<200ms** |
| Implementação streaming (open-source) | — | ~472ms ao primeiro chunk |

> RTF < 1.0 = geração em tempo real. RTF 0,499 = produz 2 segundos de áudio para cada 1 segundo de processamento.

### Latência medida (GB10 Blackwell, 128 GB VRAM unificada)

| Modelo | Carregamento | Geração típica | Áudio gerado |
|--------|:------------:|:--------------:|:------------:|
| Turbo | 1.262s (cache) | **~2.7s** | ~7s de fala |
| Turbo (com clone) | — | ~2.9s | ~7s de fala |
| Multilingual | 749.8s (1ª vez) | **~4.4s** (PT) | ~6.7s de fala |
| English (500M) | ~similar MTL | ~3-5s | ~6-8s de fala |

> Primeira execução faz download dos modelos (~21 min para Turbo, ~similar para os 500M). Execuções subsequentes usam cache local.

### Requisitos de VRAM

| Uso | VRAM Mínima | Recomendado |
|-----|:-----------:|:-----------:|
| Turbo (350M) | **4–6 GB** | 8 GB |
| English/MTL (500M) | **8–12 GB** | 16 GB |
| Produção (alta concorrência) | 16–24 GB | 32 GB+ |

### Plataformas suportadas
- **NVIDIA CUDA** (recomendado) — RTX 3060+ / A4000+ / GB10
- **Apple MPS** (M1/M2/M3)
- **CPU** (funcional, mas lento)
- **AMD ROCm** (via builds compatíveis)

---

## Perth Watermarking — IA Responsável

Todo áudio gerado pelo Chatterbox inclui automaticamente a **marca d'água neural Perth** da Resemble AI — imperceptível ao ouvido humano, mas detectável por máquina.

### Características
- Sobrevive a compressão MP3 e edição de áudio, reamostragem, re-encoding, adição de ruído e time-stretching
- Precisão de detecção próxima a 100%
- Dados codificados em regiões inaudíveis do espectro (mascaramento auditivo)
- Atende requisitos de regulação de conteúdo IA
- Disponível como ferramenta independente: [github.com/resemble-ai/perth](https://github.com/resemble-ai/perth)

> O CEO da Resemble AI, Zohaib Ahmed, prestou testemunho ao **Senado dos EUA** sobre a importância de watermarking em áudio sintético gerado por IA.

### Verificar marca d'água

```python
import perth
import librosa

audio, sr = librosa.load("audio_gerado.wav", sr=None)
watermarker = perth.PerthImplicitWatermarker()
watermark = watermarker.get_watermark(audio, sample_rate=sr)
print(f"Marca d'água: {watermark}")  # 0.0 = sem marca, 1.0 = marcado
```

---

## Avaliações de Qualidade

O Chatterbox Turbo foi avaliado via **Podonos** — plataforma de avaliação subjetiva reproduzível de fala — em comparações diretas:

| Comparação | Resultado |
|-----------|-----------|
| Chatterbox Turbo vs **ElevenLabs Turbo v2.5** | [Ver relatório](https://podonos.com/resembleai/chatterbox-turbo-vs-elevenlabs-turbo) |
| Chatterbox Turbo vs **Cartesia Sonic 3** | [Ver relatório](https://podonos.com/resembleai/chatterbox-turbo-vs-cartesia-sonic3) |
| Chatterbox Turbo vs **VibeVoice 7B** | [Ver relatório](https://podonos.com/resembleai/chatterbox-turbo-vs-vibevoice7b) |

> **63,75% dos usuários preferiram Chatterbox** ao ElevenLabs em testes cegos independentes.

---

## Casos de Uso

| Área | Aplicação |
|------|-----------|
| **Voice Agents** | Atendimento ao cliente, assistentes virtuais, IVR |
| **Dublagem** | Localização de conteúdo audiovisual em múltiplos idiomas |
| **Narração** | Audiobooks, podcasts, e-learning |
| **Games & NPCs** | Vozes procedurais com personalidade |
| **Acessibilidade** | Leitores de tela expressivos, TTS para deficientes visuais |
| **Criação de Conteúdo** | Vídeos com narração automática em voz clonada |
| **Agentes de IA** | LLMs com saída de voz em tempo real (sub-150ms) |

---

## Implantação e Integrações

### Plataformas de Hospedagem
- [HuggingFace Spaces](https://huggingface.co/spaces/ResembleAI/chatterbox-turbo-demo)
- [RunPod](https://runpod.io)
- [Modal](https://modal.com)
- [Replicate](https://replicate.com)
- [Fal](https://fal.ai)

### Self-Hosted com API REST
```bash
# Usando devnen/Chatterbox-TTS-Server
# API compatível com OpenAI, Web UI, processamento de audiobooks
git clone https://github.com/devnen/Chatterbox-TTS-Server
```

### VLLM Port (alta throughput)
```bash
# randombk/chatterbox-vllm
git clone https://github.com/randombk/chatterbox-vllm
```

### Versão ONNX (cross-platform, sem PyTorch)

O Turbo possui versão ONNX no HuggingFace, adequada para deployment em hardware sem CUDA:

```bash
# Modelo ONNX: ResembleAI/chatterbox-turbo-ONNX
# Suporta NVIDIA (CUDA), AMD (ROCm) e CPU
```

---

## Estrutura do Repositório

```
chatterbox/
├── src/arckhe-chatterbox/
│   ├── tts.py              # ChatterboxTTS (English 500M)
│   ├── tts_turbo.py        # ChatterboxTurboTTS (350M)
│   ├── mtl_tts.py          # ChatterboxMultilingualTTS (500M)
│   ├── models/
│   │   ├── t3/             # Modelo T3 (LLM: GPT2 / Llama)
│   │   ├── s3gen/          # Decoder CFM + HiFiGAN
│   │   └── voice_encoder/  # VoiceEncoder (embeddings 256-dim)
│   └── data/               # Processamento de áudio e texto
├── example_tts.py          # Exemplos de uso TTS
├── example_vc.py           # Exemplos de voice clone
├── pyproject.toml          # Dependências fixadas
└── README.md               # Este arquivo
```

### Repositórios HuggingFace

| Modelo | Repositório HF |
|--------|---------------|
| Turbo (350M) | `ResembleAI/chatterbox-turbo` |
| English (500M) | `ResembleAI/chatterbox` |
| Multilingual (500M) | `ResembleAI/chatterbox-multilingual` |

---

## Comunidade

- **Discord:** [Entrar no servidor](https://discord.gg/rJq9cRJBJ6)
- **Issues:** [GitHub Issues](https://github.com/resemble-ai/arckhe-chatterbox/issues)
- **Demos ao vivo:** [Turbo](https://resemble-ai.github.io/chatterbox_turbo_demopage/) | [Multilingual](https://resemble-ai.github.io/chatterbox_demopage/)

---

## Agradecimentos

- [Podonos](https://podonos.com) — avaliação subjetiva de fala reproduzível
- [Cosyvoice](https://github.com/FunAudioLLM/CosyVoice)
- [Real-Time-Voice-Cloning](https://github.com/CorentinJ/Real-Time-Voice-Cloning)
- [HiFT-GAN](https://github.com/yl4579/HiFTNet)
- [Llama 3](https://github.com/meta-llama/llama3)
- [S3Tokenizer](https://github.com/xingchensong/S3Tokenizer)

---

## Citação

Se você usar este modelo em pesquisa, por favor cite:

```bibtex
@misc{chatterboxtts2025,
  author       = {{Resemble AI}},
  title        = {{Chatterbox-TTS}},
  year         = {2025},
  howpublished = {\url{https://github.com/resemble-ai/chatterbox}},
  note         = {GitHub repository}
}
```

---

## Licença e Aviso Legal

**Licença MIT** — uso comercial e modificação permitidos. Veja [LICENSE](LICENSE) para detalhes.

> Este modelo não deve ser utilizado para criação de deepfakes, fraudes, personificação não autorizada ou qualquer uso malicioso. Todo áudio gerado contém marca d'água Perth para rastreabilidade. Os desenvolvedores não se responsabilizam por uso indevido.
