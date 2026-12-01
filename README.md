# Ukrainian ASR Rescoring with KenLM

This project compares 1-, 2-, and 3-gram KenLM models on 500 Ukrainian ASR records from the course. It also tests three training sizes and compares the full-corpus trigram with three neural language models.

- [Notebook](asr_rescoring.ipynb) contains the implementation and saved results.
- [Report](report.pdf) describes the experiments and explains the results.

## Run the notebook

Open `asr_rescoring.ipynb` with the repository root as the working directory. Use a Python 3.12 Jupyter kernel and make `curl` available on `PATH`. The notebook downloads the first 100,000 lines from [UberText News](https://www.lang.org.ua/en/produkty/korpusi/ubertext-corpus/) on its first run and trains the models locally.

On 64-bit Windows, install the Python module into the project folder:

```powershell
python -m pip install --only-binary=:all: --target .kenlm kenlm-ex==0.2.1
```

Download the [KenLM Windows x64 tools](https://github.com/ljh-sh/kenlm/releases/download/v0.1.0/kenlm-x86_64-windows.zip) and place `lmplz.exe` in `.kenlm/bin/`. On Linux or macOS, use the [KenLM Python bindings and build instructions](https://github.com/kpu/kenlm) and put `lmplz` on `PATH`.

The core experiments run through Section 6. To rerun the bonus in Section 7, install PyTorch for your device and run:

```text
python -m pip install transformers==4.48.3 psutil
```

The bonus downloads the pinned model checkpoints from Hugging Face. The reported timings use CPU for KenLM and an RTX 4070 for the neural models. The notebook also supports running them on CPU.
