# Transjakarta Transportation Analysis 🚌

Analisis data transaksi Transjakarta (BRT Jakarta) April 2023. Exploratory Data Analysis untuk mengungkap pola perjalanan penumpang, koridor tersibuk, jam puncak, dan demografi pengguna.

## Dataset

**Source:** [Kaggle - Transjakarta Transportation Transaction](https://www.kaggle.com/datasets/dikisahkan/transjakarta-transportation-transaction)

Data tap-in/tap-out transaksi Transjakarta meliputi:
- Koridor dan halte (origin & destination)
- Timestamp perjalanan
- Demografi penumpang (gender, usia)
- Metode pembayaran

## Analisis

| Notebook | Deskripsi |
|----------|-----------|
| `01_data_audit.ipynb` | Inspeksi data, schema, missing values, data quality |
| `02_eda.ipynb` | Exploratory analysis: distribusi, tren, pola |

### Key Questions
1. Koridor mana yang paling padat dan kapan jam puncaknya?
2. Bagaimana distribusi demografi penumpang Transjakarta?
3. Halte mana yang jadi hub utama (transit terbanyak)?
4. Apakah ada perbedaan pola weekday vs weekend?
5. Rute mana yang paling populer (origin-destination pair)?

## Tech Stack

- Python 3.11
- pandas, matplotlib, seaborn
- Jupyter Notebook

## Setup

```bash
uv sync
jupyter lab notebooks/
```

## Project Structure

```
transjakarta-analysis/
├── data/
│   ├── raw/           # Dataset asli dari Kaggle
│   └── processed/     # Data yang sudah di-clean
├── notebooks/
│   ├── 01_data_audit.ipynb
│   └── 02_eda.ipynb
├── src/               # Reusable functions
├── assets/            # Charts, exports
├── README.md
└── pyproject.toml
```

## Author

**Anggara** — [github.com/4RGY](https://github.com/4RGY)
