# Data Directory

Raw dataset dari Kaggle. Tidak di-track oleh git.

## Download

```bash
curl -L --fail --retry 3 \
  -o data/raw/dataset.zip \
  'https://www.kaggle.com/api/v1/datasets/download/dikisahkan/transjakarta-transportation-transaction'
unzip data/raw/dataset.zip -d data/raw
```

## Source

- **Dataset:** [Transjakarta Transportation Transaction](https://www.kaggle.com/datasets/dikisahkan/transjakarta-transportation-transaction)
- **Period:** April 2023
- **Grain:** per-transaction (tap-in/tap-out)
