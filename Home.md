# TietAI Synthea — Python Synthetic Patient Generator

**Synthea** is TietAI's Python implementation of Synthea™, a Synthetic Patient Population Simulator that generates realistic (but not real) patient data and associated health records.

> **Current release: [1.1.0](https://github.com/TIET-AI/tietai-synthea/releases/tag/v1.1.0)** — the engine-correctness release. Four defects meant large parts of every bundled module were silently doing nothing. Start with **[Known Limitations](Known-Limitations)** to judge whether the generator fits your use case today, and note that **generated output changes between releases**, so pin an exact version for any dataset you need to regenerate.

## Quick Navigation

| Topic | Description |
|-------|-------------|
| [Getting Started](Getting-Started) | Installation, prerequisites, and your first patients |
| [Configuration](Configuration) | All configuration options and synthea.properties |
| [Command Line Interface](CLI-Reference) | Full CLI reference with examples |
| [Python API](Python-API) | Using Synthea programmatically in your code |
| [Disease Modules](Disease-Modules) | The included modules and how to write custom ones |
| [Module Value Forms](Module-Value-Forms) | Distributions, attribute sources and durations in a module |
| [Reproducibility](Reproducibility) | Seeds, determinism, and parallel generation |
| [Export Formats](Export-Formats) | FHIR R4 and JSON output formats |
| [Performance & Scaling](Performance) | Multi-process generation and benchmarks |
| [Known Limitations](Known-Limitations) | What does not work yet, and where it is tracked |
| [Testing](Testing) | Running tests and writing new ones |
| [Contributing](Contributing) | How to contribute to Synthea |
| [Architecture](Architecture) | Internal design and component overview |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |

## What Is Synthea?

Synthea simulates patient lifecycles, applying disease progression, medications and encounters drawn from clinical pathways expressed as state machines. It is designed for:

- **Healthcare AI development** — train and test ML models without real patient data
- **FHIR integration testing** — exercise pipelines against R4 bundles
- **EHR demo environments** — populate systems with believable records
- **Research and education** — generate population cohorts for analysis

Because the data is generated from models rather than learned from real records, it carries no patient privacy risk by construction.

## Key Features

- **99 top-level disease modules** (256 JSON files including submodules) — diabetes, heart disease, COVID-19, cancer, mental health, and more
- **FHIR R4 output** — transaction or collection bundles
- **Reproducible by seed** — the same seed produces the same population, on one worker or many ([details](Reproducibility))
- **Full Generic Module Framework value support** — distributions, attribute and vital-sign sources, real durations ([details](Module-Value-Forms))
- **Onset separate from diagnosis** — a condition is recorded when it starts and linked to the visit that finds it, so the record carries a true onset date
- **Python API** — integrate generation into your own pipelines

Several features described in the original project are **not yet implemented here** — notably patient identity, vital signs, mortality, provider and insurance modelling, and valid US Core FHIR. See [Known Limitations](Known-Limitations).

## Repository

- **GitHub**: [TIET-AI/tietai-synthea](https://github.com/TIET-AI/tietai-synthea)
- **PyPI**: [`tietai-synthea`](https://pypi.org/project/tietai-synthea/) — `pip install tietai-synthea`
- **Changelog**: [CHANGELOG.md](https://github.com/TIET-AI/tietai-synthea/blob/main/CHANGELOG.md)
- **Issues**: [Report bugs or request features](https://github.com/TIET-AI/tietai-synthea/issues)
- **Discussions**: [Community Q&A and ideas](https://github.com/TIET-AI/tietai-synthea/discussions)

---

*Synthea is a Python port of the original [Synthea](https://github.com/synthetichealth/synthea) project by The MITRE Corporation, extended and maintained by TietAI.*
