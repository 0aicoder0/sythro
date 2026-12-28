<div align="center">

<img src="docs/sythro-app-icon.svg" width="128" height="128" alt="Sythro">

# Sythro

**Hold a key. Speak. It’s typed.**

Talk instead of typing, in any app on your Mac.

[![Website](docs/badge-website.svg)](https://sythro.com)
[![macOS](docs/badge-macos.svg)](#download)
[![Docs](docs/badge-docs.svg)](https://sythro.com/docs)

[Download for Mac](https://github.com/0aicoder0/sythro/releases/latest/download/Sythro.dmg) · [Website](https://sythro.com) · [Release notes](https://sythro.com/release-notes) · [Privacy](https://sythro.com/privacy)

<img src="docs/sythro-modes.png" width="760" alt="Sythro’s Modes page: Voice to Text, Message, Email, Note, Meeting and Super, all running on this Mac">

</div>

---

Sythro is voice-to-text for macOS. Hold `fn`, speak naturally, and let go. Your
words are typed where your cursor is: Messages, Mail, Slack, Notes, your code
editor, your terminal, anywhere.

Everything can run on your Mac, with nothing sent anywhere. If you prefer cloud
models, bring your own API key and your audio goes straight from your Mac to
the provider you chose. There is no account, no subscription and no Sythro
server in between. Every feature is free.

## Download

| | |
| --- | --- |
| **macOS 15 or later** | [Download for Mac](https://github.com/0aicoder0/sythro/releases/latest/download/Sythro.dmg) |
| **Release notes** | [What’s new](https://sythro.com/release-notes) |
| **All versions** | [Releases](https://github.com/0aicoder0/sythro/releases) |

Free, with no account. Notarized by Apple. New versions install themselves when
you quit Sythro.

## How it works

1. **Hold `fn`.** Recording starts from any app. A small pill shows it is listening.
2. **Speak naturally.** Pauses, filler words and self-corrections are fine.
3. **Let go.** Sythro transcribes, cleans up the text for your mode and types it in.

No app switching, no copy and paste.

## Features

### Models on your Mac

These run on your Mac and keep working offline once downloaded. Setup picks one
that fits your Mac and your language.

| Voice model | Languages | Download |
| --- | --- | --- |
| Cohere Transcribe 2 | 14 | 1.7 GB |
| Cohere Transcribe 2 Nano | 14 | 652 MB |
| Parakeet (English) | English | 464 MB |
| Parakeet (Multilingual) | 25 European | 483 MB |
| Qwen3-ASR 1.7B | 30 | 1.6 GB |
| Whisper Large v3 Turbo | 99 | 1.6 GB |

The Filler cleaner and small language models from Mistral, Qwen and Meta tidy up
the text, also on your Mac.

### Cloud models, with your own key

| | Providers |
| --- | --- |
| **Voice** | Deepgram, ElevenLabs, Gemini, Groq, OpenAI, xAI |
| **Processing** | Anthropic, Gemini, OpenAI, xAI |

A voice model turns speech into text. A processing model is optional and cleans
it up. You pay the provider directly, and a mode set to an on-device model never
switches to a cloud provider on its own.

### Super mode

Select some text, hold your key and say what to change, like “make this
shorter”. With nothing selected, Super fits what you say to the app you are in.

### Built-in modes

| Mode | What you get |
| --- | --- |
| **Voice to Text** | What you said, with no style rules |
| **Super** | Edits selected text and adapts to the app |
| **Message** | One short paragraph for chats, no greeting |
| **Email** | Full sentences and paragraphs, with the greeting you spoke |
| **Note** | Bullet points when you list things, short paragraphs when you don’t |
| **Meeting** | Minutes from a recording |
| **Your own** | Write the instructions yourself |

Email, Note and Super write in their style with the processing model you pick
for them, on your Mac or with your own key. Without one they keep your words and
take out the fillers.

A mode can switch on by itself for an app or a website, and each one can have
its own shortcut.

### Undo, original text and redo

Changed your mind? Undo Last Dictation removes what Sythro typed. Paste
Original Text swaps the cleaned-up text for exactly what you said. Redo As
runs the same recording again with another mode or model, without speaking
again.

### Meetings

Record a call or an in-person meeting and get a transcript and a summary, with
speakers told apart if you turn on Identify speakers. Sythro notices calls in
Zoom, Google Meet, Microsoft Teams, Slack, FaceTime, Webex, Discord and
WhatsApp, can show your next calendar meeting in the menu bar, and never joins
as a bot. Meetings can run four hours and follow the same privacy rules as
dictation.

### Vocabulary and snippets

Add names, product terms and abbreviations just once. Most voice and processing
models use them as hints. Replacements fix words Sythro keeps mishearing.
Snippets expand a short phrase into text you use often.

### Languages

Whisper covers 99 languages, and some Whisper models can turn what you say into
English. Leave a mode on Automatic, or set the language you always use.

### Files

Drop an audio or video file up to four hours long into Sythro and get a transcript.

### History

Every dictation is kept on your Mac with its recording, so nothing is lost if
a paste misses. Choose how long audio is kept, keep transcripts only, or keep
no history at all.

### Coming from another app

Import your words and past dictations from Wispr Flow, Aqua Voice, Typeless
and Willow Voice.

### Push to talk or hands-free

Hold your key to talk. To keep talking hands-free, hold it and tap Space, then
tap the key once to stop. Choose a pill, a wider
recording window, or nothing on screen at all.

### For people who code

Dictate prompts, commit messages and bug reports into Cursor, Claude Code, Codex
or any terminal. If you allow it, those agents can also read your meetings,
through a read-only helper on your Mac.

### Private by design

Pick models that run on your Mac and your dictation never leaves it. The app has
no analytics, no telemetry and no automatic crash reporting. You can check this
yourself with any network monitor.

## Documentation

Full docs at [sythro.com/docs](https://sythro.com/docs): setup, modes, models,
meetings and troubleshooting.

## Links

- [Documentation](https://sythro.com/docs)
- [Release notes](https://sythro.com/release-notes)
- [All versions](https://github.com/0aicoder0/sythro/releases)
- [Email](mailto:support@sythro.com)

## Requirements

- macOS 15 or later.
- Apple silicon for on-device models. Intel Macs can use cloud models.
- Microphone and Accessibility permission, which Sythro asks for on first run.

## Support

Email [support@sythro.com](mailto:support@sythro.com), or choose **Help › Report an Issue**
at the top of the screen while Sythro is open.

## Acknowledgments

Sythro is built on OpenAI Whisper (through Argmax WhisperKit), NVIDIA Parakeet
(through FluidAudio), Cohere Transcribe, Qwen3-ASR, Apple MLX, WebRTC audio
processing and Sparkle. On your Mac it cleans up text with models from Mistral,
Qwen and Meta (built with Llama), and it works with cloud models from Anthropic,
Deepgram, ElevenLabs, Google, Groq, OpenAI and xAI. Their notices are included
in the app.

## Legal

[Privacy Policy](https://sythro.com/privacy) · [Terms of Service](https://sythro.com/terms)
