# bot-audio-test

Test storage for voice bot audio files.

- WAV, mono, 16-bit PCM.
- A file is never replaced under the same name: the platform caches audio by URL.
  A re-recorded replica gets a new suffix (`_v2`, `_v3`).
