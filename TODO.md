# TODO

- [ ] **Install the translation model on the server.** `ggml-large-v3-q5_0.bin` is
  missing from `/opt/helios-ats/models` on hef-docker (checked 2026-12-03). Until
  it is there, audio that is not Spanish or English fails with
  `model_unavailable`. `scripts/fetch-models.sh large-v3-q5_0` downloads it into
  `./models`; then copy it to that folder.
- [ ] **Re-check the whisper.cpp patch on every version update.** When
  `WHISPER_CPP_VERSION` changes in `deploy/Dockerfile`, check whether
  `deploy/patches/whispercpp-vulkan-cached-readback.patch` is still needed. The
  build stops if it no longer applies. Drop it only if a benchmark on the server
  without it is just as fast (180 s clip: 127 s without, 34 s with, on v1.9.4).
