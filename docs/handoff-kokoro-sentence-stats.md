# Handoff: Kokoro NPU per-sentence AdaIN statistics (af_heart)

Branch `kokoro-sentence-stats` (from `s23-benchmark` at `3a1ec15`). Status: **done, built, installed on the
owner's Galaxy S23 and heard to work.** What is left for you is the CI build/release, plus optional follow-ups.

## The problem

With the Kokoro-82M NPU engine, some sentences came out noticeably quieter than CPU Kokoro, especially near
their start and end (reported with af_heart, rate 1.0, on `"I'm right here! Come and get me, damned
bastards! Curse you all!"`; the settings preview's default sentence was fine).

## Root cause

The NPU vocoder graphs (`vocoder_b32`, `vocoder_b128`) stream a sentence in windows, so they cannot measure
the 88 AdaIN statistics (44 layers × mean/variance) over the whole sentence the way the original model does.
They take them as inputs, and the engine fed one fixed set per voice (`stats/af_heart.bin`, averaged over 30
calm sentences). For short or shouted sentences the real statistics are far from that average.

Measured against the full fp32 model (host replica of the app's exact windowing, then the S23 NPU):

| | within 1.5 dB everywhere (44 held-out sentences) | worst |
|---|---|---|
| held per-voice statistics (before) | 8 / 44 | −62 dB (sentence end), "Charge!" −77 dB at its start on the NPU |
| predicted per sentence (now) | 38 / 44 | −1.3 / +3.6 dB (1–2 word lines end slightly louder) |
| the sentence's exact statistics | 44 / 44 | 0.0 dB, so windowing itself is exact |

The reported sentences on the S23 NPU went from −4…−17 dB to within +1.7 dB. Quote marks were not a factor.

## The fix

A ridge regression predicts the 88 statistics per sentence from a summary of the front end's outputs, which
the engine already has before the first vocoder window: log length, voiced fraction and log-F0 mean/std,
per-channel mean/std of the 512 decoder features, and the 128-d style. 1156 inputs → 32 PCs → ridge → 16
target PCs → 16,896 values (variances in log space). Cost is negligible next to the vocoder.

Delivery is the cheapest one: **APK only, no new model bundle, no re-download.** Other voices are unchanged.

| file | change |
|---|---|
| `android/tts-engine/libs/kokoro-npu-release.aar` | new `libkokoro_npu.so` (only file changed in the AAR); sha256 in `libs/README.md` |
| `android/tts-engine/src/main/assets/kokoro/af_heart.pred` | the predictor, 1,460,340 bytes, format `KSP1` |
| `.../kokoro/KokoroTTS.kt` | `installPredictors`: copies `assets/kokoro/*.pred` into the bundle's `stats/` before `nativeLoad` (skips when identical) |
| `.../tts/PhononService.kt` | Kokoro gets Android's speech rate as its native `speed` (duration predictor) instead of Sonic time-stretching afterwards; other engines unchanged |

The native side reads `stats/VOICE.pred` in `nativeSetVoice`; a missing or mismatched file logs and falls
back to the held set. Logcat (`KokoroNpu`) shows which one is active:
`Voice af_heart: AdaIN statistics predicted per sentence`.

Source of the native library and the fitting: local repo `~/github-stuff/kokoro-npu` (no remote), commits
`2f6a20d` (JNI source as previously shipped; byte-identical once stripped) and `00a39b3` (this change):
`runner/stats_pred.hpp` (prediction, shared by JNI and phone runner), `scripts/stats_predict.py`
(`collect` / `eval` / `export`), `scripts/stats_corpus.py` (168 sentences, every 4th held out).

## Verification done

- C++ prediction equals the Python model (max rel. error 4e-6, `runner/stats_pred_check.cpp`).
- S23 NPU via the command-line runner, held vs predicted, 9 hard held-out sentences: numbers above.
- App unit tests: `./gradlew testDebugUnitTest` all pass.
- APK built locally (JDK 21; JDK 26's jlink breaks AGP's JDK image transform), signed with the S23 key,
  `adb install -r` over the existing app as versionCode 1011 / `1.1.0-s23.10-adain`, data kept. Speaking the
  reported sentence through Settings → Speak preview logged the predictor as active, stayed on the NPU
  (no CPU fallback), and the owner confirmed it sounds right.
- Not checked: speech rates other than 100% with Kokoro's native speed (code path is the engine's own
  `speed` input, clamped 0.5–2.0 natively, same range as before).

## What is left for you

1. Run `.github/workflows/build-s23.yml` on this branch. Run 11 produces versionCode 1011, the same as the
   locally installed build, so it installs over it; a later run number is fine too.
2. Release/merge as the project does it. Note for local builds: `android/build.sh` needs NDK 27.2; the
   local build reused `libptts_ffi.so` from CI run 10 because the Rust code is unchanged.

## Optional follow-ups (not done)

- **Generate ahead in `SentenceSpeech`** (biggest power win for both NPU engines): today the native `speak`
  call is blocked by Android's audio buffer, so both NPU engines hold HTP burst mode (max voltage, sleep
  off) for the whole playback while computing only a few % of it. Synthesizing the next sentence into a
  bounded buffer on a worker thread lets burst end after ~1/18 of each sentence.
- Kokoro JNI: burst only around `qnn.execute`; overlap iSTFT (CPU) of window i with the vocoder (NPU) of
  window i+1; register rpcmem buffers instead of raw client buffers (91 inputs copied per window).
- Phonon NPU (`xn-ptts` `qnn/runner`): per-op profiling first, then a non-burst power mode (README measured
  5.7× real time without burst).
- More Kokoro voices: `scripts/stats_predict.py collect/eval/export --voice X` (~2 min CPU each), then add
  `X.pred` to the assets. The `kokoro-npu` front-end-on-NPU plan mainly cuts first-sentence latency; reassess
  after generate-ahead.
