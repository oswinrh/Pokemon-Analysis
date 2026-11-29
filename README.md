# Pokémon Demographics

An exploratory data analysis of Pokémon diversity, biological characteristics, physical attributes, and battle statistics across nine generations.

## Project Overview

This project explores the Pokémon universe using publicly available data from PokéAPI, uncovering patterns, distributions, trends, and relationships across Pokémon species.

The project demonstrates an end-to-end data analytics workflow, from data collection and quality assessment to data transformation, exploratory analysis, visualization, and data storytelling.

## Research Objectives

- **Generational and Regional Diversity:** Explore species distribution and growth across generations.
- **Elemental Type Diversity:** Analyze elemental types, combinations, and diversity.
- **Physical Characteristics:** Examine height, weight, and physical distributions.
- **Pokémon Classification:** Compare regular, baby, legendary, and mythical Pokémon.
- **Gender Demographics:** Investigate gender ratios and genderless species.
- **Biological and Ecological Diversity:** Explore colors, body shapes, habitats, and egg groups.
- **Battle Statistics:** Analyze base battle statistics, Base Stat Total (BST), and generational trends.
- **Multivariate Analysis:** Investigate relationships across demographic, physical, and battle characteristics.

## Dataset

The analytical dataset integrates 13 source datasets from [PokéAPI](https://github.com/PokeAPI/pokeapi/tree/master/data/v2/csv).

| Metric | Value |
|---|---:|
| Pokémon species | 1,025 |
| Generations | 9 |
| Regions | 9 |
| Elemental types | 18 |
| Analytical attributes | 33 |
| Source datasets | 13 |

Each record represents a unique Pokémon species, enriched with attributes from its default Pokémon variety.

## Technology Stack

- **Language:** Python 3.12
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn, Plotly
- **Development Environment:** Jupyter Notebook, VS Code
- **Dependency Management:** uv
- **Code Quality:** Ruff
- **Version Control:** Git, GitHub

## Repository Structure

```
Pokemon-Analysis/
├── pokemon_demographics.ipynb
├── README.md
├── pyproject.toml
├── uv.lock
├── .python-version
└── .gitignore
```

## Getting Started

### Prerequisites

- Git
- uv
- VS Code with the Python and Jupyter extensions

### Installation

Clone the repository:

```bash
git clone https://github.com/oswinrh/Pokemon-Analysis.git
cd Pokemon-Analysis
```

Install dependencies:

```bash
uv sync
```

Open the project:

```bash
code .
```

Open `pokemon_demographics.ipynb`, select the Python kernel from `.venv`, and run all cells.

An internet connection is required to retrieve the source datasets.

## Project Roadmap

- [x] Introduction and research objectives
- [x] Environment setup
- [x] Data collection and profiling
- [x] Data quality assessment
- [x] Data transformation and integration
- [x] Feature engineering
- [x] Final dataset validation
- [ ] Exploratory data analysis
  - [x] Generational and regional diversity
  - [ ] Elemental type diversity
  - [ ] Physical characteristics
  - [ ] Pokémon classification
  - [ ] Gender demographics
  - [ ] Biological and ecological diversity
  - [ ] Battle statistics
  - [ ] Multivariate analysis
- [ ] Key findings and insights
- [ ] Conclusion

## Data Source and Acknowledgments

- [PokéAPI](https://pokeapi.co/)
- [PokéAPI GitHub Repository](https://github.com/PokeAPI/pokeapi)

This project is intended for educational and analytical purposes and is not affiliated with The Pokémon Company.

## Project Status

Work in progress — data preparation is complete, and exploratory data analysis is underway.