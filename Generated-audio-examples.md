# Generated audio examples

The machine-listening chapter runs one recording through the whole pipeline: the first 93 s of John Coltrane's "My Favorite Things" (`book/audio/week6_audio_ex_2_coltrane_myfavthings.mp3`, mono, 22.05 kHz). Several of its examples are produced by neural networks that are too large to run inside the notebook build, so they are generated once by the scripts in `tools/`, stored under `book/audio/`, and read by the cells. Each output folder has a `meta.json` with the model, prompt, seed and run time, which the cells print, so that nothing about the runs is typed into the prose.

| Folder | Produced by | Contents |
|---|---|---|
| `book/audio/coltrane_stems/` | `tools/separate_coltrane.sh` | Demucs `htdemucs_6s`: drums, bass, other, vocals, guitar, piano |
| `book/audio/coltrane_roformer/` | `tools/separate_coltrane_roformer.sh` | BS-RoFormer vocals and instrumental stems |
| `book/audio/musicgen/` | `tools/generate_musicgen.sh` | MusicGen small from a text prompt; MusicGen melody conditioned on the first 15 s of the excerpt; the 15 s input; `meta.json` |
| `book/audio/rave/` | `tools/rave_coltrane.sh` | The first 30 s of the excerpt through IRCAM's pretrained RAVE `vintage` and `percussion` models; the 30 s input; `meta.json` |

All clips are mono MP3 at 112 kbps. The scripts skip outputs that already exist, so a rerun only makes what is missing; delete a file to regenerate it.

## Environment

The models need PyTorch with CUDA, which is several gigabytes and does not belong in the book's own environment. The scripts use a separate venv at the repository root, `.venv-demucs/` (ignored by git), and create it on first run:

    python3 -m venv .venv-demucs
    .venv-demucs/bin/pip install torch torchaudio
    .venv-demucs/bin/pip install demucs numpy "audio-separator[gpu]" audioread transformers librosa sentencepiece

Two packages are missing from the upstream dependency lists and must be named: `numpy` (Demucs no longer declares it) and `audioread` (audio-separator imports it). The environment is about 6 GB. Without a GPU the same scripts run on the CPU, minutes rather than seconds.

## The models

- Demucs (`htdemucs_6s`), from the maintained fork at [adefossez/demucs](https://github.com/adefossez/demucs); Meta archived the original repository in January 2025, so link to the fork. The only common model with a piano stem. On this instrumental quartet it put the saxophone in "other" and some bass and piano in "guitar"; the chapter says so.
- BS-RoFormer (`model_bs_roformer_ep_317_sdr_12.9755.ckpt`) through [audio-separator](https://github.com/nomadkaraoke/python-audio-separator). A vocals model; on an instrumental recording the vocals stem is close to empty, which is the point of showing it. The flag for the bitrate is `--output_bitrate`, not `--mp3_bitrate`.
- MusicGen (`facebook/musicgen-small`, about 300 M weights; `facebook/musicgen-melody`, about 1.5 B) through Hugging Face `transformers`. Weights are CC-BY-NC. Fifty tokens per second of audio; output at 32 kHz. The melody model takes `audio=` in the processor and conditions on its chromagram. A fixed `torch.manual_seed` makes the clip reproducible for a given model version. Warnings about pad and bos token ids at load time are harmless.
- RAVE pretrained models from IRCAM, TorchScript files listed at `https://play.forum.ircam.fr/rave-vst-api/get_available_models` and fetched from `.../get_model/<name>`; the download page itself is rendered by JavaScript. `vintage` is 482 MB at 48 kHz with 16 latent dimensions and about 0.6 s of latency; `percussion` is 71 MB at 44.1 kHz with 4 latent dimensions. The script resamples the input to the model's rate, pads to a multiple of 2048 samples and calls `encode` then `decode`. Models are cached in `~/.cache/rave_models/`.

## Running

Install and model downloads together take minutes, so run the scripts in the background with a log rather than in a foreground shell. On a systemd desktop:

    systemd-run --user --unit=musicgen-book -p MemoryHigh=14G -p MemoryMax=18G \
      -p "WorkingDirectory=$PWD" \
      -p "StandardOutput=append:$PWD/logs/musicgen-book.log" \
      -p "StandardError=append:$PWD/logs/musicgen-book.log" \
      "$PWD/tools/generate_musicgen.sh"

`logs/` is ignored by git. Measured on an RTX 3500 Ada (12 GB): Demucs on the 93 s excerpt in seconds, MusicGen small 15 s in about 12 s, MusicGen melody 15 s in about 50 s, RAVE 30 s in under a second each.

## After regenerating

Re-execute the machine-listening notebook so that the players and printed measurements match the files, check the printed lines against the sentences that describe the clips, and commit the clips, `meta.json` and the notebook together. Say what each model was trained on before saying what it produced; the chapter describes the outputs from measurements (pitch classes against the input, tempo estimates, loudness-contour correlation), not from the stem labels.
