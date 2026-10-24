<div align="center">

<img src="docs/sythro-app-icon.svg" width="128" height="128" alt="Sythro">

# Sythro

**Hold a key. Speak. It’s typed.**

Turn your voice into clean text, anywhere you can type on your Mac.

[![macOS 15+](https://img.shields.io/badge/macOS-15%2B-black?logo=apple&logoColor=white)](#requirements) [![Apple silicon](https://img.shields.io/badge/Apple%20silicon-on--device%20models-black)](#requirements) [![Release](https://img.shields.io/badge/release-1.6.0-black)](https://github.com/0aicoder0/sythro/releases/latest)

</div>

---

Sythro is voice-to-text for macOS. Hold `fn`, speak naturally, and let go. Your
words are typed where your cursor is: Messages, Mail, Slack, Notes, your code
editor, your terminal, anywhere.

Run everything on your Mac with Whisper, Parakeet and Cohere, or bring your own
keys for Gemini, Deepgram, ElevenLabs, OpenAI, Anthropic, Groq, and xAI. No
account, no subscription, no Sythro servers in between.

## Download

| Platform | Link |
| --- | --- |
| **macOS (Apple silicon)** | [Download for Mac](https://github.com/0aicoder0/sythro/releases/latest/download/Sythro.dmg) |
| **macOS (Intel)** | [Download for Mac](https://github.com/0aicoder0/sythro/releases/latest/download/Sythro.dmg), cloud models only |
| **Release notes** | [What’s new](https://github.com/0aicoder0/sythro/releases/latest) |
| **All versions** | [Releases](https://github.com/0aicoder0/sythro/releases) |

One download, no account. Signed and notarized for macOS 15 or later. Sythro
checks for updates and installs them when you say so.

## How it works

1. **Hold `fn`.** Recording starts from any app. A small pill shows you it’s listening.
2. **Speak naturally.** Pauses, filler words, and self-corrections are fine.
3. **Let go.** Sythro transcribes, cleans up the text for your mode, and types it in.

No app switching, no copy and paste.

## Features

### On-device transcription

Download a Voice model once and dictate offline. Audio never leaves your Mac.

| Model | Languages | Size | Best for |
| --- | --- | --- | --- |
| Parakeet (English) | English | 464 MB | Fastest English dictation |
| Parakeet (Multilingual) | 25 European | 483 MB | Fastest in European languages |
| Parakeet (Japanese) | Japanese | 619 MB | Japanese, original wording kept |
| Parakeet Ultra | 25 European | 632 MB | Experimental, newest Parakeet |
| Cohere Transcribe | 14 | 1.6 GB | Fast and accurate in major languages |
| Whisper Large v3 Turbo | 99 | 1.6 GB | Best balance of speed and accuracy |
| Whisper Large v3 | 99 | 3.1 GB | Most accurate |
| Whisper Large v2 | 99 | 3.1 GB | The previous large model |
| Whisper Large v3 Turbo (Chinese) | Chinese | 1.6 GB | Chinese, fine-tuned by BELLE |
| Whisper Tiny, Base, Small, Medium | 99 or English | 77 MB – 1.5 GB | Lighter Macs and quick notes |

### Cloud transcription

Use your own API key. Audio goes straight from your Mac to the provider.

| Provider | Models |
| --- | --- |
| Google | Gemini Transcribe |
| Deepgram | Nova-3, Nova-2, Nova-3 Medical, Nova-3 Pharma |
| ElevenLabs | Scribe v2, Scribe v2 Medical |
| OpenAI | GPT Transcribe |
| Groq | Whisper Large v3 Turbo |
| xAI | Grok Voice Transcribe |

### Smart cleanup

After transcription, a language model can fix punctuation, drop filler words,
and format the text for where it’s going. An email reads like an email; a
message stays short and casual.

| | On your Mac | Cloud, with your key |
| --- | --- | --- |
| **Processing** | Filler cleaner, Ministral 3 8B, Llama 3.2 3B, Qwen 3.5 2B | Gemini, OpenAI, Anthropic, xAI, or your own OpenAI-compatible server |

The filler cleaner needs no model. Ministral 3 8B needs 16 GB of memory and a
5.6 GB download; Qwen 3.5 2B is a 1.7 GB download for lighter Macs.

### Modes

Each mode keeps its own Voice model, Processing model, and vocabulary settings.

| Mode | What it does |
| --- | --- |
| **Voice to Text** | What you said, cleaned up |
| **Message** | Short and casual, one paragraph, no greeting |
| **Email** | Full sentences and paragraphs, keeps your greeting and sign-off |
| **Note** | Bullet points for lists, short paragraphs otherwise |
| **Custom** | Your own instructions: tickets, prompts, meeting notes, anything |

### Automatic activation

Assign a mode to an app or a website. Put Email on Mail and Message on Slack,
and Sythro switches for you.

### Push to talk or hands-free

| Action | Shortcut |
| --- | --- |
| Dictate | Hold `fn`, release to finish |
| Hands-free | Hold `fn`, tap `Space`, release; tap `fn` to finish |
| Cancel | `Esc` |

Change the shortcut in **Settings → General**.

### Custom vocabulary

Add names, jargon, and product terms once. Replace phrases automatically, and
expand spoken triggers into saved snippets.

### History

Every dictation is saved with its audio, so you can copy it again or retry a
recording that went wrong. You choose how long recordings are kept.

### Private by design

No analytics, no telemetry, no Sythro backend. API keys live in the macOS
Keychain. With local models selected, nothing leaves your Mac, and Sythro never
switches to the cloud on its own. 

## Requirements

| | Minimum |
| --- | --- |
| **macOS** | 15 or later |
| **On-device models** | Apple silicon |
| **Cloud models** | Any Mac, plus an API key and an internet connection |

## Support

Questions, problems, or ideas: [hi@sythro.com](mailto:hi@sythro.com).

## Acknowledgments

Sythro is built on [OpenAI Whisper](https://github.com/openai/whisper),
[NVIDIA Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2),
[MLX](https://github.com/ml-explore/mlx-swift), and models from Google,
Deepgram, ElevenLabs, OpenAI, Anthropic, Groq, xAI, Mistral, Cohere, Alibaba, and
others. Full credits ship inside the app.
