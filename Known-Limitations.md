# Known Limitations

*Accurate as of 1.1.0.*

This page exists so you can judge whether the generator is fit for what you need before you build on it. Everything here is tracked, none of it is a regression, and the [CHANGELOG](https://github.com/TIET-AI/tietai-synthea/blob/main/CHANGELOG.md) carries the same list per release.

The engine-correctness work is tracked in the [M1 milestone](https://github.com/TIET-AI/tietai-synthea/milestone/1). Release 1.1.0 closed 4 of its 13 tickets.

## Patients have no identity

There is no core lifecycle module. In practice:

- No names, addresses, telephone numbers or identifiers. Exported files are literally named `Unknown_Person_*`.
- Ages are drawn uniformly between the requested bounds rather than from census data, so a population is not demographically realistic.
- No height, weight, BMI or growth curves, and no blood pressure, heart rate or temperature unless a disease module happens to set one.
- No natural mortality. Patients die only if a module's `Death` state fires.
- No immunization history.

The CDC growth charts, name lists, birth weights and immunization schedule ship with the package and are not yet read. Tracked in [#30](https://github.com/TIET-AI/tietai-synthea/issues/30) and [#31](https://github.com/TIET-AI/tietai-synthea/issues/31).

## FHIR output is not yet valid R4 or US Core

Do not expect a strict FHIR server to accept the bundles unchanged:

- `Encounter.class` uses the internal enum name rather than an ActCode value such as `AMB` or `IMP`.
- Open periods serialise as JSON `null`.
- `dateTime` values carry no timezone.
- Vital signs are categorised as `laboratory`.
- Quantity codes are the raw unit string, not necessarily UCUM.
- Only six resource types are emitted: Patient, Encounter, Condition, MedicationRequest, Procedure, Observation.

Missing entirely: AllergyIntolerance, Immunization, CarePlan, DiagnosticReport, ImagingStudy, Device, Organization, Practitioner, Location, Coverage, Claim, ExplanationOfBenefit, DocumentReference. Tracked in [#35](https://github.com/TIET-AI/tietai-synthea/issues/35) and [#40](https://github.com/TIET-AI/tietai-synthea/issues/40).

## Engine gaps that make modules under-produce

| Gap | Effect | Issue |
|---|---|---|
| `wellness: true` on an Encounter is ignored | Chronic-disease modules open their diagnosing visit at the start of life instead of at a check-up | [#29](https://github.com/TIET-AI/tietai-synthea/issues/29) |
| `VitalSign` states record no Observation | Vitals set by modules never reach the export | [#32](https://github.com/TIET-AI/tietai-synthea/issues/32) |
| Medication `prescription`, `administration`, `chronic` ignored | MedicationRequests have no dosage, refills or reason reference; administrations export as prescriptions | [#28](https://github.com/TIET-AI/tietai-synthea/issues/28) |
| `ImagingStudy`, `Vaccine`, `Physiology` states are no-ops | 45 states across the bundled modules do nothing | [#33](https://github.com/TIET-AI/tietai-synthea/issues/33), [#31](https://github.com/TIET-AI/tietai-synthea/issues/31) |
| `Death` states ignore the time unit | Every quantity is read as years, so "death in 1 day" schedules death in a year | [#81](https://github.com/TIET-AI/tietai-synthea/issues/81) |

## Reference data and exporters

- The provider, payer, cost, lookup-table and geography files described in `RESOURCES.md` are **not all bundled**. Providers fall back to a handful of hard-coded facilities, and 69 lookup-table transitions run on their default probabilities. ([#37](https://github.com/TIET-AI/tietai-synthea/issues/37))
- Encounters are not linked to a provider or clinician. ([#38](https://github.com/TIET-AI/tietai-synthea/issues/38))
- There is no insurance, cost or claim modelling. ([#39](https://github.com/TIET-AI/tietai-synthea/issues/39))
- **Enabling the CSV exporter raises an import error** — `exporter.csv.export = true` refers to a module that does not exist. ([#36](https://github.com/TIET-AI/tietai-synthea/issues/36), [#42](https://github.com/TIET-AI/tietai-synthea/issues/42))
- `exporter.ccda.export` is accepted and does nothing. ([#36](https://github.com/TIET-AI/tietai-synthea/issues/36))
- There are no clinical notes. ([#43](https://github.com/TIET-AI/tietai-synthea/issues/43))

## Performance

Roughly **3.6 seconds per patient** across all modules, since 1.1.0 made delays real and patients now stay in their modules for the modelled duration instead of racing to the end in the first few timesteps.

The record lookup helpers (`has_active_condition`, `has_active_medication`, `get_latest_observation`) scan the whole record on every call, and the logic engine calls them every timestep for every module. That is quadratic in record size. Tracked in [#71](https://github.com/TIET-AI/tietai-synthea/issues/71).

## Packaging

**The package will not install on Python 3.14**, although the full test suite passes there. `requires-python` carries an exclusive ceiling below 3.14 and CI stops at 3.13, so the exclusion is an untested assumption rather than a known incompatibility. Tracked in [#85](https://github.com/TIET-AI/tietai-synthea/issues/85).

Workaround until it is fixed:

```bash
pip install --ignore-requires-python tietai-synthea
```

## Localisation

Everything is US-shaped: English names, US census assumptions, ZIP codes, US providers and payers, OMB race categories, USD costs and US Core profiles. A pluggable locale-pack architecture is designed but not built ([#45](https://github.com/TIET-AI/tietai-synthea/issues/45)), with Spain as the first additional pack ([#46](https://github.com/TIET-AI/tietai-synthea/issues/46)).

## What is *not* a limitation any more

Fixed in 1.1.0, listed here because older notes and blog posts may still mention them:

- Seeds not reproducing patients, and `--threads N` producing a different population each run, while reporting zero patients generated ([#34](https://github.com/TIET-AI/tietai-synthea/issues/34))
- Every `Delay` resolving to zero ([#27](https://github.com/TIET-AI/tietai-synthea/issues/27))
- Observations exporting with no value ([#27](https://github.com/TIET-AI/tietai-synthea/issues/27))
- Conditions using `target_encounter` never being recorded ([#25](https://github.com/TIET-AI/tietai-synthea/issues/25))
- Conditions, medications, care plans and devices never ending ([#26](https://github.com/TIET-AI/tietai-synthea/issues/26))

## See also

- [Reproducibility](Reproducibility)
- [Module Value Forms](Module-Value-Forms)
- [CHANGELOG](https://github.com/TIET-AI/tietai-synthea/blob/main/CHANGELOG.md)
