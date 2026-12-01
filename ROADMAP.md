# Roadmap

Ideas for where Polyglass could go, roughly in order of how much they would help. Nothing here is promised
or scheduled. Want to work on something? Open an issue first (or comment on an existing one) so we can agree
on the approach before you write code; [CONTRIBUTING.md](CONTRIBUTING.md) has the rest.

Items marked **good first issue** are small and self-contained.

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

## Translators

- **Offline translation.** A local model (for example Argos Translate, NLLB, or a local LLM through Ollama),
  so nothing leaves the PC at all.
- **More services.** Azure Translator, LibreTranslate (self-hosted).
- **Persistent cache.** Keep translations between sessions, so a game's menus are instant the second time.

## Android

- **Live captions on Android.** Android's built-in Live Caption doesn't support Serbian (and translates
  captions only on Pixel 6+). Plan: a Kotlin app that records what the phone plays (Android 10+), runs
  Whisper on the phone (whisper.cpp) and reuses Polyglass's Python caption pipeline and translators through
  Chaquopy, so both apps share one copy of that logic. Screen translation stays Windows-only; Google Lens
  already covers it on phones.

## Distribution and polish

- **Code signing**, so Windows SmartScreen stops warning on install (for example through SignPath's free
  plan for open-source projects).
- **winget and Scoop packages.** **good first issue** (once releases are signed)
- **Update in place** from the update notice, instead of opening the release page.
- **Translated interface**, starting with Serbian.

## Done

- 0.2.0: live captions (local Whisper, GPU or CPU), README for running from source, shortcut script.
- 0.1.0: screen translation overlay, Claude/DeepL/Google translators, installer and portable zip.
