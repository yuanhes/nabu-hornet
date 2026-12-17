# 🐝 NABU Asian Hornet Project

[![CCDS](https://img.shields.io/badge/CCDS-Project%20template-328F97?logo=cookiecutter)](https://cookiecutter-data-science.drivendata.org/)
[![CorrelAid](https://img.shields.io/badge/CorrelAid-Project-662483)](https://correlaid.org/en/)
[![NABU](https://img.shields.io/badge/NABU-Project-005A9C)](https://www.nabu.de/)
[![prek](https://raw.githubusercontent.com/j178/prek/main/docs/assets/badge.svg)](https://github.com/j178/prek)
![Personal Workspace](https://img.shields.io/badge/Personal_Workspace-orange)


A project for analyzing and visualizing the spatial distribution of Asian hornets using citizen science data.

This repository is a personal development workspace alongside the [joint project](https://correlaid.org/veranstaltungen/lc-berlin-nabu-project/) between CorrelAid and NABU, focusing on independent experimentation and prototyping.

Official project repositories:

- [nabu-asian-hornet-project-research](https://github.com/CorrelAid/nabu-asian-hornet-project-research)
- [nabu-asian-hornet-project-dashboard](https://github.com/CorrelAid/nabu-asian-hornet-project-dashboard)

## Getting Started

**Requirements**: [Git](https://git-scm.com/),  [uv](https://docs.astral.sh/uv/)

```bash
git clone https://github.com/yuanhes/nabu-hornet.git
cd nabu-hornet
uv sync
uv run prek install --hook-command "uv run prek"
```

## Resources

- [NABU – Asian Hornet](https://www.nabu.de/natur-und-artenwissen/insekten/insektenportraets/die-asiatische-hornisse-breitet-sich-aus): Species information and spread.
- [NABU|naturgucker – Hornet Monitoring Campaign](https://nabu-naturgucker.de/meldeportal/naturbeobachtungen-melden/hornissen/): Campaign overview.
- [NABU|naturgucker – Documentation](https://nabu-naturgucker.de/hilfe/aktionsseiten/): General documentation for citizen science campaigns.

## Project Organization

```
├── LICENSE            <- Open-source license
├── Makefile           <- Convenience commands for development and data processing.
├── README.md          <- Project overview and development instructions.
├── pyproject.toml     <- Python project metadata, dependencies, and tool configuration.
├── uv.lock            <- Locked dependencies for reproducible Python environments.
├── prek.toml          <- Git hook configuration for automated code quality checks.
├── data
│   ├── external       <- Data from third-party sources.
│   ├── interim        <- Intermediate data that has been transformed.
│   ├── processed      <- The final, cleaned and processed data.
│   └── raw            <- Original, unmodified datasets.
│
├── docs               <- Project documentation and technical specifications.
│
├── notebooks          <- Jupyter notebooks for exploratory data analysis and prototyping.
│
├── references         <- Data dictionaries, manuals, and all other explanatory materials.
│
├── reports            <- Generated analysis as HTML, PDF, LaTeX, etc.
│   └── figures        <- Generated graphics and figures to be used in reporting
│
├── src
│   └── nabu_hornet    <- Source code for use in this project.
│       ├── __init__.py             <- Makes nabu_hornet a Python module
│       └── config.py               <- Store useful variables and configuration
│
├── app                <- Dashboard application.
│
└── tests              <- Automated tests for the project.

```

## License

The source code is licensed under the [MIT License](LICENSE).

Third-party datasets, images, and logos are excluded from this
license and remain subject to their respective terms of use.

--------
