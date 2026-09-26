# TietAI Synthea — Python Synthetic Patient Generator

**Synthea** is TietAI's Python implementation of Synthea™, a Synthetic Patient Population Simulator that generates realistic (but not real) patient data and associated health records.

> **Current release: [1.4.1](https://github.com/TIET-AI/tietai-synthea/releases/tag/v1.4.1)** — the generator stops being American by construction: pluggable [locale packs](Locale-Packs), selectable export profiles, and a configuration file that does what it says. A 1.3.0 seed reproduces the same population, which is the first time output has been stable across a release. Start with **[Known Limitations](Known-Limitations)** to judge whether the generator fits your use case today, and note that **generated output changes between releases**, so pin an exact version for any dataset you need to regenerate.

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
| [Export Formats](Export-Formats) | What ends up in a bundle, and in what shape |
| [Performance & Scaling](Performance) | Measured cost per patient and how to run large populations |
| [Locale Packs](Locale-Packs) | Generating for somewhere other than the United States |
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

## What a generated patient looks like

A 10-patient run, ages 0–90, produces **23 FHIR resource types**:

```
AllergyIntolerance  CarePlan     CareTeam       Claim          Condition
Coverage            Device       DiagnosticReport              DocumentReference
Encounter           ExplanationOfBenefit        Goal           ImagingStudy
Immunization        Location     MedicationAdministration
MedicationRequest   Observation  Organization   Patient
Practitioner        PractitionerRole            Procedure      Provenance
```

Every encounter carries a clinical note. Here is one, verbatim from a generated record:

```
2000-02-05

# Chief Complaint
- medication review due (situation)

# History of Present Illness
Laila is a newborn non hispanic white female.

# Social History
Patient comes from a high socioeconomic background.
Patient currently has Aetna.

# Allergies
aspirin

# Vital Signs
- Body Height: 53.4 cm
- Body Weight: 4.3 kg
- Body mass index (BMI) [Ratio]: 15.1 kg/m2
```

## Key Features

- **99 top-level disease modules** (256 JSON files including submodules) — diabetes, heart disease, COVID-19, cancer, mental health, and more
- **Identity and a body** — names, addresses, identifiers, and height, weight and BMI tracked through the CDC growth charts, so a child's measurements are correlated across their whole childhood
- **Real facilities and clinicians** — 50,000 bundled facilities, with a patient keeping one primary care practice and largely one clinician
- **Insurance, costs and claims** — coverage across a lifetime, care priced from the bundled cost tables, and the cost split between payer and patient at the time of care
- **Clinical notes** — free text per encounter, exported as `DocumentReference` and as plain text
- **Valid FHIR R4** — bundles are validated against the R4B models in CI; a generated run produces zero validation issues, zero JSON nulls and zero dangling references
- **Reproducible by seed** — the same seed produces the same population, on one worker or many ([details](Reproducibility))
- **Full Generic Module Framework value support** — distributions, attribute and vital-sign sources, real durations ([details](Module-Value-Forms))
- **Python API** — integrate generation into your own pipelines

Some things described in the original project are **still not implemented here** — notably NDJSON bulk export, a CSV exporter, and calibration against published population statistics. The [locale pack](Locale-Packs) architecture exists, but the United States is still the only pack. See [Known Limitations](Known-Limitations).

## Repository

- **GitHub**: [TIET-AI/tietai-synthea](https://github.com/TIET-AI/tietai-synthea)
- **PyPI**: [`tietai-synthea`](https://pypi.org/project/tietai-synthea/) — `pip install tietai-synthea`
- **Changelog**: [CHANGELOG.md](https://github.com/TIET-AI/tietai-synthea/blob/main/CHANGELOG.md)
- **Issues**: [Report bugs or request features](https://github.com/TIET-AI/tietai-synthea/issues)
- **Discussions**: [Community Q&A and ideas](https://github.com/TIET-AI/tietai-synthea/discussions)

---

*Synthea is a Python port of the original [Synthea](https://github.com/synthetichealth/synthea) project by The MITRE Corporation, extended and maintained by TietAI.*
