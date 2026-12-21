# BandFlex Testset

Test sets and model outputs for **BandFlex: A Lightweight Unified Causal Model for Robust Speech Bandwidth Extension**, built from VCTK and Expresso.

## 🎧 Interactive Demo

**👉 [BandFlex Demo on Hugging Face Spaces](https://umasubhashiniravuri1-bandflex-demo-expresso.static.hf.space/)**

Listen to and compare results directly in your browser, no download needed:

1. Choose an **input category** (e.g., resampling only, or all distortions).
2. Select an **audio file**.
3. Listen to the **degraded input**, the **BandFlex output**, the **outputs of all baseline models**, and the **ground-truth target**.
4. Compare their **spectrograms** side by side.

## 📦 Where the Data Is

> ⚠️ **This GitHub repo contains only the VCTK test set.**
> Because of GitHub's storage limits, the **Expresso test set** and the **outputs of BandFlex and all baseline models** are hosted on Hugging Face.
> **For the full benchmark, please use the Hugging Face dataset linked below.**

| Content | Size | Location |
|---|---|---|
| VCTK test set (inputs + targets) | ~2.4 GB | This GitHub repo (`VCTK_Testset/`) |
| Expresso test set (inputs + targets) | — | [Hugging Face dataset](https://huggingface.co/datasets/UmaSubhashiniRavuri1/BandFlex_Testset) |
| Outputs of BandFlex and all baselines | — | [Hugging Face dataset](https://huggingface.co/datasets/UmaSubhashiniRavuri1/BandFlex_Testset) |
| **Full benchmark (all of the above)** | **~22 GB** | **[Hugging Face dataset](https://huggingface.co/datasets/UmaSubhashiniRavuri1/BandFlex_Testset)** |

### Download the full benchmark

```bash
pip install -U huggingface_hub
hf download UmaSubhashiniRavuri1/BandFlex_Testset --repo-type=dataset --local-dir BandFlex_Testset
```

## 📁 Structure

```
VCTK_Testset/                 Expresso_Testset/
  All_distortions_inputs/       All_distortions_inputs/
  Resampling_inputs/            Resampling_inputs/
  Targets/                      Targets/
```

- `Resampling_inputs/`: band-limited inputs (bandwidth limitation only)
- `All_distortions_inputs/`: band-limited inputs with additional real-world degradations
- `Targets/`: full-band (48 kHz) reference audio

The model outputs on Hugging Face follow the same input categories and file names, so each output can be matched to its input and target.

## 📜 License & Credits

- **VCTK:** CC BY 4.0 — Yamagishi et al., CSTR VCTK Corpus
- **Expresso:** CC BY-NC 4.0 (non-commercial use only) — Nguyen et al., Meta AI
