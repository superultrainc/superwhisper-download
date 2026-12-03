<p align="center">
  <img src="https://superwhisper.com/app-icon/256.png" alt="Superwhisper" width="128" height="128">
</p>

<h1 align="center">Superwhisper</h1>

<p align="center">
  <strong>Just speak. Write faster.</strong><br>
  Turn your voice into polished text, anywhere you can type.
</p>

<p align="center">
  <a href="https://superwhisper.com"><img src="https://img.shields.io/badge/website-superwhisper.com-black" alt="Website"></a>
  <a href="#download"><img src="https://img.shields.io/badge/macOS-14.0+-brightgreen" alt="macOS"></a>
  <a href="#download"><img src="https://img.shields.io/badge/Windows-10%2F11-0078D6" alt="Windows"></a>
  <a href="#download"><img src="https://img.shields.io/badge/iOS-17.0+-000000" alt="iOS"></a>
  <a href="https://superwhisper.com/docs"><img src="https://img.shields.io/badge/docs-superwhisper.com%2Fdocs-blue" alt="Docs"></a>
</p>

---

Superwhisper is voice-to-text for macOS, Windows, Linux, iOS, and Android. Speak naturally, and your voice becomes polished text, pasted right where your cursor is. Slack, Gmail, Cursor, Notion, your terminal, anywhere. No copying, no editing pass, no friction.

The free tier runs three on-device Whisper models with no time limit. Pro adds faster local models, cloud transcription, Super Mode with language models from OpenAI, Anthropic, Google, and more, plus meeting recording and file transcription.

<!-- TODO: Replace with an actual screenshot or demo GIF -->
<!-- ![superwhisper demo](https://superwhisper.com/images/demo.png) -->

## Download

| Platform | Link |
|---|---|
| **macOS** | [Download for Mac](https://builds.superwhisper.com/latest/superwhisper.dmg) |
| **Windows (Intel)** | [Download for Windows x64](https://fresh.superwhisper.com/download/installer/windows/x64) |
| **Windows (ARM)** | [Download for Windows ARM](https://fresh.superwhisper.com/download/installer/windows/aarch64) |
| **iOS** | [Download on the App Store](https://apps.apple.com/us/app/superwhisper/id6471464415) |
| **Android** | [Get it on Google Play](https://play.google.com/store/apps/details?id=com.superultra.superwhisper) |
| **Linux** | [Download for Linux](https://superwhisper.com/linux) |

One license covers all your devices.

## How It Works

1. **Press your hotkey.** A global shortcut triggers recording from anywhere on your system. Push-to-talk (hold to record) or toggle mode (press once to start, again to stop).
2. **Speak naturally.** Talk the way you normally would. Filler words, self-corrections, half-finished thoughts: it handles all of it.
3. **Text appears.** Superwhisper transcribes, runs it through your chosen mode, and pastes the result.

No app switching, no clipboard dance, no editing pass.

## Features

### On-Device Transcription

Your audio never leaves your machine. Speech recognition runs entirely on your device, with no internet required. The free tier includes three Whisper models (Fast, Nano, Standard) that cover 100+ languages. Pro adds Parakeet V2 and V3 from NVIDIA for near-instant English dictation, plus the larger Whisper Ultra variants.

| Model | Languages | Size | Tier |
|---|---|---|---|
| Fast (Whisper) | 100+ | 75 MB | Free |
| Nano (Whisper) | 100+ | 150 MB | Free |
| Standard (Whisper) | 100+ | 500 MB | Free |
| Parakeet V2 (NVIDIA) | English | 476 MB | Pro |
| Parakeet V3 (NVIDIA) | 24 | 494 MB | Pro |
| Ultra Turbo V3 (Whisper) | 100+ | 1.6 GB | Pro |
| Ultra V3 (Whisper) | 100+ | 3.0 GB | Pro |

### Cloud Transcription

For highest accuracy or fastest turnaround, cloud models run through the Superwhisper proxy. Providers never see your account. Requests are anonymized.

| Model | Provider | Languages | Tier |
|---|---|---|---|
| Ultra | Superwhisper | 100+ | Pro |
| S1-Voice | Superwhisper | 100+ | Pro |
| Scribe V2 | ElevenLabs | 99 | Pro |
| Nova 3 | Deepgram | 36 | Pro |
| Nova Medical | Deepgram | English | Pro |

### Super Mode

Super Mode goes beyond transcription. A language model rewrites your text, fixing grammar, adjusting tone, and formatting for context. An email comes out like an email. A code prompt stays technical. A casual Slack message sounds like you.

Choose from cloud language models (Claude Sonnet, GPT-5, Gemini, Grok, Llama) or on-device models that run offline through llama.cpp:

**Cloud language models:** Claude Sonnet 4.6, GPT-5.4 mini, Gemini 3 Flash, Grok 4.1 Fast, and more.

**On-device language models:** GPT OSS 20B, DeepSeek R1 Distill, Llama 3 8B, Mistral 7B, Phi-2 3B, and more. Runs fully offline.

### Built-In Modes

Each mode shapes your output for a different context:

| Mode | What it does |
|---|---|
| **Voice** | Pure transcription, exactly what you said |
| **Super** | Context-aware rewriting that adapts to your screen |
| **Message** | Casual, conversational tone for chat apps |
| **Email** | Professional formatting with greetings and structure |
| **Note** | Clean, organized notes from stream-of-consciousness speech |
| **Meeting** | Record and transcribe meetings with automatic notes |
| **Custom** | Write your own system prompt: format as JIRA tickets, JSON, legal briefs, whatever you need |

### Context-Aware AI

When enabled, Superwhisper reads your screen and adapts its output to match your context. Dictating into a code editor gives different results than dictating into Gmail. No setup needed.

### Push to Talk

Hold your hotkey, speak, release. Text appears. Configurable per-mode keyboard shortcuts let you jump straight into the right mode.

### Custom Vocabulary

Enter names, abbreviations, and specialized terms once. Superwhisper remembers them and gets your domain-specific language right every time. Medical terminology, codebase names, product acronyms, you name it.

### 100+ Languages and Translation

Dictate in any of 100+ supported languages and dialects. Translate to English on the fly, or keep the original language.

### File Transcription

Drop in audio or video files and get reliable transcripts. Process interviews, lectures, podcasts, or meeting recordings after the fact.

### Works With Agentic Coding Tools

Use Superwhisper with Cursor, Claude Code, OpenCode, Amp, Codex, or any agentic coding app. Speak your prompts, describe bugs, dictate commit messages. Drive your entire workflow without touching the keyboard.

### macOS, Windows, Linux, iOS, and Android

One tool across your devices. Most voice-to-text apps are macOS-only. Superwhisper runs on Mac, Windows (Intel and ARM), Linux, iPhone, and Android, so your workflow doesn't break when you switch platforms.

### Bring Your Own API Keys

Add your own API keys from OpenAI, Anthropic, Google, or any compatible provider. Use the models you already pay for.

### Private and Secure

On-device models mean your audio never leaves your machine. No logging, no data collection, no third-party access. Cloud requests go through the Superwhisper proxy, so providers never see your account, and nothing is retained for training. SOC 2 Type II certified and HIPAA compliant.

## Enterprise

Superwhisper is built for teams that handle sensitive data:

- **SOC 2 Type II certified** and **HIPAA compliant**
- Centralized billing and authentication with SSO
- Model access control: choose which models your team can use
- Self-hosted model support: run against private endpoints or your own VPC
- Volume discounts for teams of any size

[Contact us](mailto:enterprise@superwhisper.com). We respond within 24 hours.

## Pricing

| | Free | Pro |
|---|---|---|
| On-device Whisper models (Fast, Nano, Standard) | Included | Included |
| Parakeet, Ultra, and all cloud transcription | — | Included |
| Super Mode with cloud and local language models | — | Included |
| File transcription | — | Included |
| Meeting recording | — | Included |
| Translation to English | — | Included |
| Custom modes (unlimited) | 3 modes | Included |
| 100+ languages | Included | Included |
| Custom vocabulary | Included | Included |
| Bring your own API keys | — | Included |

New users get 15 minutes of free access to all Pro features. [See full pricing](https://superwhisper.com/#pricing).

## Documentation

Full docs at [superwhisper.com/docs](https://superwhisper.com/docs). Want to contribute? See the [docs repo](https://github.com/superultrainc/superwhisper-docs).

## Community

- [Documentation](https://superwhisper.com/docs)
- [Discord](https://discord.gg/tF98XvJNvB)
- [Twitter / X](https://x.com/superwhisperapp)
- [YouTube](https://www.youtube.com/channel/UCBQpNBU5mrPKge6UETN8i8g)
- [Roadmap and Feature Requests](https://superwhisper.userjot.com/)
- [Changelog](https://superwhisper.com/changelog)

## Requirements

| Platform | Minimum |
|---|---|
| macOS | 14.0 (Sonoma) or later, Apple Silicon recommended for local models |
| Windows | Windows 10/11 (Intel x64 or ARM) |
| iOS | 17.0 or later |

On-device models run best on Apple Silicon. Intel Macs work with cloud models.

## Acknowledgments

Superwhisper is built on [OpenAI Whisper](https://github.com/openai/whisper), [NVIDIA Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2), [llama.cpp](https://github.com/ggerganov/llama.cpp), and models from Anthropic, OpenAI, Google, Meta, Mistral, and others.

---

<p align="center">
  Made with care by the <a href="https://superwhisper.com">Superwhisper</a> team.
</p>
