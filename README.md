# TensorFold Qwen4-35B-A3B engine for Spark AI Hub

TensorFold's Zig engine (`tensorfold-native`, the `flashnext` family) for **Qwen4-35B-A3B** on the NVIDIA DGX Spark
(aarch64, GB10 sm_121), as a pre-built image for [Spark AI Hub](https://github.com/WaxacaBytes/spark-ai-hub).

It is the engine of [Mia's AI Lab's Qwen4-35B FP8 recipe](https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark)
(recipe v1.1, commit `9d5ad0d`, 2026-12-06), built exactly as their `scripts/rebuild.sh` builds `tensorfold:source`:
`docker build -f TensorFold/Dockerfile.source TensorFold`. `TensorFold/` is their vendored tree at that commit, unchanged
(TensorFold 1.3.8 with Mia's sm_121 kernels, the DFlash2 FlashNext adaptation patches from
[drowzeys](https://github.com/drowzeys/keys-TF-Qwen4-35B-NVFP4-DFlash2-DGX-Spark) and the Looped-Qwen4 bridges), on
`nvidia/cuda:13.0.2-devel-ubuntu24.04` with Zig 0.17.0, libjpeg-turbo 3.1.4.1 and libwebp 1.6.0 (SHA-256 checked).
Since `9d5ad0d` their `Dockerfile.source` also builds `libtfgrammar.so`
([their PR #7](https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark/pull/7), fixing
[issue #6](https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark/issues/6): without it `tool_choice: "required"` and
JSON-schema output return HTTP 400) from xgrammar v0.2.8 (commit `97787376`), so this repo no longer changes anything.

Mia publishes no image; this repo builds it once, in CI on a native arm64 runner, so the Hub's recipes pull it.

| Tag | |
|---|---|
| `v1.1-9d5ad0d` | Mia's recipe at commit `9d5ad0d` (PR #7 merged, SharedKey CUDA graphs for normal streams) |
| `v1.1-7d12c29` | Mia's recipe v1.1 at commit `7d12c29`, plus PR #7's grammar library (older build) |
| `latest` | the newest build from `main` |

**No weights in this image.** The Hub's recipes mount `Qwen/Qwen4-35B-A3B-FP8` (or `Blackfrost-AI/Cyber-Frost-35B-FP8`),
the DFlash2 drafter and, for the looped variants, the `sliderforthewin/Looped-Qwen4-35B-A3B` sidecar from the Hub's
Repos store, read-only.

Serve it the way Mia's `start.sh` does: `tensorfold-native serve <checkpoint dir> --name Qwen4-35B-FP8 --context 524288
--kv-cache fp8 --parallel 16 --prompt-cache-gib 16 --drafter <dflash2 dir> --vision --vision-max-images 50 --thinking …` with the
`TF_FLASHNEXT_*` / `TENSORFOLD_*` settings from their `scripts/config.sh`.

## Licenses

Mia's recipe and TensorFold modifications are Apache-2.0 (`LICENSE`, `NOTICE`); TensorFold is Apache-2.0 (see
`TensorFold/LICENSE`, `TensorFold/NOTICE`, `TensorFold/LICENSES/`). The base image is NVIDIA's CUDA container, under
NVIDIA's license; the image also carries xgrammar (Apache-2.0), libjpeg-turbo and libwebp (BSD-style).
