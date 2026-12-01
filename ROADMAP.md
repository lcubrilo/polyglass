# Roadmap

Ideas for where Polyglass could go, roughly in order of how much they would help. Nothing here is promised
or scheduled. Want to work on something? Open an issue first (or comment on an existing one) so we can agree
on the approach before you write code; [CONTRIBUTING.md](CONTRIBUTING.md) has the rest.

Items marked **good first issue** are small and self-contained.

## Direction

The minimum Polyglass is aiming for:

1. **A desktop app and an Android app**: the Windows app exists today; the Android app is planned below.
2. **Many languages, easy to switch**: pick what to translate from and to in a couple of clicks.
3. **Bring your own keys**: plug in any translation service or AI model you have a key for.
4. **Use what you already pay for**: route translations through an AI tool already signed in on the PC
   (Claude Code, Codex, Gemini CLI), or free models on OpenRouter, instead of a separately billed API.

## Languages

- **Quick language switcher.** Recent and favourite language pairs at the top of the tray menu, and a hotkey
  that swaps source and target. **good first issue**
- **Detect the source language** for screen text too (captions already can), so most users never set it.
- **Guide for missing OCR languages.** When a language isn't installed for Windows OCR, offer to open the
  right Windows Settings page instead of just leaving it out of the list.

## Providers and keys

Today: Claude, DeepL and the unofficial Google endpoint.

- **One provider list.** Settings shows every provider with its key field, a "test" button and which ones
  are used for screen text and for captions; several can be set up and switched from the tray.
- **Translation services**: Google Cloud Translation (official), Azure Translator, LibreTranslate
  (self-hosted or public).
- **AI models**: OpenAI, Gemini, Mistral, and any **OpenAI-compatible endpoint**, which also covers
  OpenRouter, Groq, Ollama and LM Studio with a single implementation.
- **OpenRouter free models.** OpenRouter offers some models for free with rate limits; good as a no-cost
  default once the OpenAI-compatible provider exists.
- **Local AI CLIs as providers.** Use a tool the user already has installed and signed in to, through its
  non-interactive mode: `claude -p` (Claude Code), `codex exec` (Codex CLI), `gemini -p` (Gemini CLI).
  Translations then count against the user's own subscription or free tier instead of a pay-per-use API key.
  Open questions:
  - Starting a CLI per request takes seconds, so translations need batching (a page of text, or several
    captions, in one call) or a long-running session; live captions may still be too latency-sensitive.
  - Each tool's terms decide what its subscription may be used for; Polyglass only calls the user's own
    installed tool on their own PC and must never ask for or store their login.
- **Offline translation.** A local model (Argos Translate, NLLB, or a local LLM through Ollama), so nothing
  leaves the PC at all.
- **Persistent cache.** Keep translations between sessions, so a game's menus are instant the second time.

## Live captions

- **Test with real speech.** So far captions were tested with a synthetic Serbian voice. Recordings of real
  videos (fast speech, music, several speakers) as a benchmark would show where they break.
- **Choose the audio device.** Captions listen to the default speakers; a setting to pick another output
  device (headphones, a virtual cable). **good first issue**
- **Listen to one app only.** Windows 10 2004+ can capture a single process's audio, so a notification
  sound or a second video doesn't end up in the captions.
- **Microphone captions.** Translate a conversation in the room, not only what the PC plays. Off by
  default, with a clear indicator while the microphone is in use.
- **Show the original too.** Optionally keep the transcript under its translation, for language learners.
  **good first issue**
- **Caption position and size.** Move the subtitles (top/bottom, which screen) and change the font size.
  **good first issue**
- **Save a transcript.** Opt-in, to a text file the user chooses; nothing is saved by default.
- **GPU in the installer.** Offer the CUDA libraries (about 1 GB) as an optional download, so installed
  copies can use an NVIDIA GPU without running from source.
- **Glossary for names.** Pass names and terms to Whisper and the translator so they are spelled the same
  way every time.

## Screen translation

- **One-shot translate.** Pick an area, translate it once, no watching. **good first issue**
- **Several areas at once.** For example subtitles and a chat window.
- **Copy the translation.** A hotkey that copies the current translation to the clipboard.
  **good first issue**
- **History.** A small window with the last translations, to read back something that disappeared.
- **More OCR engines.** An optional engine (for example Tesseract or PaddleOCR) for languages Windows OCR
  doesn't cover, or for text it reads badly.

## Android

- **Live captions on Android.** Android's built-in Live Caption doesn't support Serbian (and translates
  captions only on Pixel 6+). Plan: a Kotlin app that records what the phone plays (Android 10+), runs
  Whisper on the phone (whisper.cpp) and reuses Polyglass's Python caption pipeline and translators through
  Chaquopy, so both apps share one copy of that logic and every provider above works on both. The local AI
  CLIs are desktop-only. Screen translation stays Windows-only at first; Google Lens already covers it on
  phones.

## Distribution and polish

- **Code signing**, so Windows SmartScreen stops warning on install (for example through SignPath's free
  plan for open-source projects).
- **winget and Scoop packages.** **good first issue** (once releases are signed)
- **Update in place** from the update notice, instead of opening the release page.
- **Translated interface**, starting with Serbian.

## Done

- 0.2.0: live captions (local Whisper, GPU or CPU), README for running from source, shortcut script.
- 0.1.0: screen translation overlay, Claude/DeepL/Google translators, installer and portable zip.
