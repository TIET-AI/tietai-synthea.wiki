# Known Limitations

*Accurate as of 1.4.1.*

This page exists so you can judge whether the generator is fit for what you need before you build on it. Everything here is tracked, none of it is a regression, and the [CHANGELOG](https://github.com/TIET-AI/tietai-synthea/blob/main/CHANGELOG.md) carries the same list per release.

Work is tracked across three milestones: [M1 engine correctness](https://github.com/TIET-AI/tietai-synthea/milestone/1) (closed), [M2 complete record](https://github.com/TIET-AI/tietai-synthea/milestone/2) (6 of 10 closed), and [M3 locale packs and platform integration](https://github.com/TIET-AI/tietai-synthea/milestone/3) (2 of 8 closed).

## The population is plausible, not calibrated

This is the most important limitation to understand, because the output looks convincing either way.

- **Mortality is a fitted parametric hazard, not a published life table.** It gives life expectancies of 75.3 and 80.5 years and a test asserts that, but survival curves from this generator are plausible rather than authoritative. ([#55](https://github.com/TIET-AI/tietai-synthea/issues/55))
- **Obesity is under-represented**: mean adult BMI 27.2 against a real 29.7, and 17% obese against 42%. ([#55](https://github.com/TIET-AI/tietai-synthea/issues/55), [#56](https://github.com/TIET-AI/tietai-synthea/issues/56))
- **Disease prevalence is whatever the bundled modules produce.** Nothing checks it against published statistics. Automated calibration against population targets is [#56](https://github.com/TIET-AI/tietai-synthea/issues/56).

If you need a population that matches real epidemiology, this is not that yet. If you need records that are structurally realistic and clinically coherent, it is.

## Resources that never appear

- **`SupplyDelivery` is never produced.** No bundled module reaches a `SupplyList` state — this was instrumented across 20 patients and the state was entered zero times. The exporter supports it and is tested directly; there is simply nothing to export. The predecessor states are not reached either, which suggests whole branches of eleven modules never execute. ([#101](https://github.com/TIET-AI/tietai-synthea/issues/101))
- **`Goal` needs a population of roughly 20** before it appears, because few modules attach goals to a care plan.

More generally, there is **no module coverage report**, so there is currently no way to see which states in the bundled modules are actually being reached. That is [#44](https://github.com/TIET-AI/tietai-synthea/issues/44), and [#101](https://github.com/TIET-AI/tietai-synthea/issues/101) is an example of what it would have caught.

## Insurance is simplified

Eligibility is decided by **age and socioeconomic status, not means testing**:

```
65 or over   -> Medicare
low income   -> Medicaid (74% take-up), else the coverage gap
otherwise    -> a private plan available in the patient's state
```

The upstream project drives this from poverty multipliers, spend-down files and qualifying-code lists. The resulting payer mix (private 75% / Medicaid 20% / Medicare 5%) is asserted against bounds by test so it cannot drift unnoticed, but it is a shape, not a model. ([#55](https://github.com/TIET-AI/tietai-synthea/issues/55))

Adjudication takes a copay and then coinsurance. It does **not** run a deductible down over the plan year, and does not stop at an out-of-pocket maximum.

## Exporters that do not exist

- **`exporter.csv.export = true` raises `NotImplementedError` at start-up.** This is deliberate: it used to fail with an obscure `ImportError` from deep inside start-up, which left you believing you had output you did not have. ([#42](https://github.com/TIET-AI/tietai-synthea/issues/42))
- **`exporter.ccda.export` does the same.** ([#36](https://github.com/TIET-AI/tietai-synthea/issues/36))
- **No NDJSON bulk export** and no `ifNoneExist` conditional creates for idempotent re-posting. ([#41](https://github.com/TIET-AI/tietai-synthea/issues/41))
- **No population statistics or module coverage report.** ([#44](https://github.com/TIET-AI/tietai-synthea/issues/44))

Working exporters: FHIR R4 (`exporter.fhir.export`), raw JSON (`exporter.json.export`) and plain-text notes (`exporter.text.export`). See [Export Formats](Export-Formats).

## Localisation

Everything is US-shaped: English names, US census assumptions, ZIP codes, US providers and payers, OMB race categories, USD costs and US Core profiles.

**The locale-pack architecture exists since 1.4.0** ([#45](https://github.com/TIET-AI/tietai-synthea/issues/45)), but the United States is still the only pack. Identity, identifiers and conventions read from the pack; demographics, providers, payers, costs and the export profile are the next migration.

So in practice the output is still US-shaped — but adding a country is now writing a pack rather than forking the generator. See [Locale Packs](Locale-Packs).

Spain is [#46](https://github.com/TIET-AI/tietai-synthea/issues/46). The standing design constraint is that localisation must be a pluggable pack — never country-specific behaviour in the engine — so the generator stays usable worldwide.

**Export profiles shipped in 1.4.0** ([#47](https://github.com/TIET-AI/tietai-synthea/issues/47)): US Core, International Patient Summary, EHDS priority categories, or none. See [Export Formats](Export-Formats).

## Data not bundled

45 MB of upstream census data is fetched on request rather than shipped:

```bash
synthea fetch-data --list
synthea fetch-data demographics
```

Without `demographics`, ages come from a built-in national distribution rather than per-city census data. Loaders read the cache first and fall back to what is bundled, so a run works without the download and improves with it.

**Nothing downloads implicitly.** Generating patients never reaches the network, and a test asserts it by making `urlopen` raise during a run.

## Performance

Roughly **3.7 seconds per patient** across all modules for ages 0–90, including the full export. A 10-patient run takes about 40 seconds.

That is fine for hundreds or low thousands of patients and painful above that. The target of a million patients an hour is [#71](https://github.com/TIET-AI/tietai-synthea/issues/71) and would need a compiled or vectorised state-machine core. See [Performance](Performance) for what has already been done and where the remaining time goes.

## Lab fidelity

- **Protein fractions and the white-cell differential do not fire** in a small generated population. Both are correct and directly tested, but not exercised end to end by a generated run.
- **Reference intervals cover the common codes only.** Of the 174 distinct LOINC observation codes the modules use, the CBC, metabolic, lipid and vital-sign ones have intervals; the rest carry no range and so no flag. That is deliberate — a guessed range is worse than none.
- Intervals are **conventional adult values**, not a specific laboratory's. Real ranges are established per lab, per analyser and per method.
- There is still **no clinical plausibility validator** as a CLI command or CI gate ([#49](https://github.com/TIET-AI/tietai-synthea/issues/49)). Algebraic identities within a panel and flag-versus-range agreement are now asserted by test, but physiological bounds and reference-change-value screening across serial measurements are not. A checker of that shape would have caught [#113](https://github.com/TIET-AI/tietai-synthea/issues/113) before a user had to.

## Companion artefacts

- No ECG waveforms or DICOM images behind an `ImagingStudy` — the study is metadata only. ([#50](https://github.com/TIET-AI/tietai-synthea/issues/50))
- No dirty-data injector for EMPI and data-quality testing. ([#48](https://github.com/TIET-AI/tietai-synthea/issues/48))
- No clinical plausibility validator as a CLI command or CI gate. ([#49](https://github.com/TIET-AI/tietai-synthea/issues/49))
- No cross-validation harness against upstream Java Synthea. ([#51](https://github.com/TIET-AI/tietai-synthea/issues/51))

## What is *not* a limitation any more

Listed because older notes, blog posts and earlier versions of this page still mention them.

**Fixed in 1.4.1:**

- Lab observations carrying no `referenceRange` and no `interpretation` ([#113](https://github.com/TIET-AI/tietai-synthea/issues/113))
- Red-cell indices contradicting each other, because MCV, MCH and MCHC are definitions the modules were drawing independently ([#113](https://github.com/TIET-AI/tietai-synthea/issues/113))
- Globulin not equalling total protein minus albumin, and a differential not summing to 100%
- A patient with no recorded gender silently losing the reference range for haemoglobin, haematocrit, red cell count and creatinine

**Fixed in 1.3.0:**

- Encounters not linked to a provider or clinician; records that could not say where care happened ([#38](https://github.com/TIET-AI/tietai-synthea/issues/38))
- No insurance, cost or claim modelling ([#39](https://github.com/TIET-AI/tietai-synthea/issues/39))
- No clinical notes ([#43](https://github.com/TIET-AI/tietai-synthea/issues/43))
- Allergies, care plans, reports, devices and supplies held in the record but never exported ([#40](https://github.com/TIET-AI/tietai-synthea/issues/40))
- Reference data not bundled, so 69 lookup-table transitions ran on default probabilities ([#37](https://github.com/TIET-AI/tietai-synthea/issues/37))
- `Death` states reading every quantity as years, so "death in 1 day" scheduled death a year out — and killing the patient immediately instead of when the death was due ([#81](https://github.com/TIET-AI/tietai-synthea/issues/81))

**Fixed in 1.2.0:**

- Patients with no identity — no names, addresses or identifiers, with files named `Unknown_Person_*` ([#30](https://github.com/TIET-AI/tietai-synthea/issues/30))
- No vital signs, growth curves or natural mortality ([#30](https://github.com/TIET-AI/tietai-synthea/issues/30), [#32](https://github.com/TIET-AI/tietai-synthea/issues/32))
- No immunization history ([#31](https://github.com/TIET-AI/tietai-synthea/issues/31))
- FHIR output that a strict server would reject: invalid `Encounter.class`, JSON nulls, timezone-less `dateTime`, non-UCUM quantity codes ([#35](https://github.com/TIET-AI/tietai-synthea/issues/35))
- `wellness: true` ignored, so chronic-disease modules opened their diagnosing visit at the start of life ([#29](https://github.com/TIET-AI/tietai-synthea/issues/29))
- `ImagingStudy`, `Vaccine` and `Physiology` states doing nothing ([#33](https://github.com/TIET-AI/tietai-synthea/issues/33), [#31](https://github.com/TIET-AI/tietai-synthea/issues/31))
- The package refusing to install on Python 3.14 ([#85](https://github.com/TIET-AI/tietai-synthea/issues/85))

**Fixed in 1.1.0:**

- Seeds not reproducing patients, and `--threads N` producing a different population each run ([#34](https://github.com/TIET-AI/tietai-synthea/issues/34))
- Every `Delay` resolving to zero ([#27](https://github.com/TIET-AI/tietai-synthea/issues/27))
- Observations exporting with no value ([#27](https://github.com/TIET-AI/tietai-synthea/issues/27))
- Conditions using `target_encounter` never being recorded ([#25](https://github.com/TIET-AI/tietai-synthea/issues/25))
- Conditions, medications, care plans and devices never ending ([#26](https://github.com/TIET-AI/tietai-synthea/issues/26))

## See also

- [Reproducibility](Reproducibility)
- [Export Formats](Export-Formats)
- [Performance](Performance)
- [CHANGELOG](https://github.com/TIET-AI/tietai-synthea/blob/main/CHANGELOG.md)
