# Variant Effect Explorer

Upload a small VCF file and explore what its genetic variants might do.

**Status:** in progress · Level 3 · Real data and public APIs · Project 9 of my [bioinformatics portfolio](https://github.com/ElpidioG?tab=repositories)

**Live demo:** coming soon

## Features

- [ ] Parse VCF files into a filterable table (chromosome, position, ref/alt, quality)
- [ ] Predicted effects from the Ensembl REST API (VEP endpoint)
- [ ] Filter by gene, consequence type or quality
- [ ] Chart of variants per chromosome
- [ ] Sample public VCF to try it

## Tech stack

- Python 3
- Streamlit
- requests
- pandas
- Plotly
- pytest

**Concepts:** Genomic file formats, API integration, data filtering

## Run locally

```bash
git clone https://github.com/ElpidioG/variant-effect-explorer.git
cd variant-effect-explorer
pip install -r requirements.txt
streamlit run app.py
```

Run the tests with `pytest`.

## Project structure

```
variant-effect-explorer/
├── app.py              # Streamlit app
├── data/               # sample input files
├── tests/              # pytest tests
├── requirements.txt
└── README.md
```

## What I learned

_To be written when the project is finished._

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
