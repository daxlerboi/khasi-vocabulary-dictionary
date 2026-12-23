# Upload this repository to Hugging Face

This repository is prepared as a Hugging Face **dataset repository**. The root `README.md` contains dataset-card metadata and configures the Dataset Viewer to read `data/khasi_vocabulary.jsonl` as the `train` split.

## One-time setup in Termux

Install Git and Git LFS if needed:

```bash
pkg update
pkg install git git-lfs
git lfs install
```

For this dataset, the JSONL and CSV files are small enough for ordinary Git; Git LFS is not required.

## Push the GitHub repository to your Hugging Face dataset repo

First create the dataset repository on Hugging Face with this exact repository ID:

`daxlerboi/khasi-vocabulary-dictionary`

Then run:

```bash
git clone https://github.com/daxlerboi/khasi-vocabulary-dictionary.git
cd khasi-vocabulary-dictionary

# Sign in to Hugging Face if you have not already:
# install the Hugging Face CLI, then run: hf auth login

git remote add huggingface https://huggingface.co/datasets/daxlerboi/khasi-vocabulary-dictionary
git push huggingface main
```

When prompted, authenticate with a Hugging Face access token that has write permission. Do not paste your token into chat or commit it to this repository.

If the Hugging Face dataset repository already contains files or commits, inspect and reconcile them before pushing; do not force-push over existing work.

## Verify after upload

Open:

https://huggingface.co/datasets/daxlerboi/khasi-vocabulary-dictionary

Check that:
- the dataset card renders;
- the Dataset Viewer detects the `train` split;
- the viewer shows 3,218 records;
- fields such as `khasi_word`, `english_meaning`, and `verification_status` appear correctly.

The Hugging Face upload is not performed by this repository-preparation commit. You still need to create or check the HF dataset repository and push the files.
