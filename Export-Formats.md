# Export Formats

*Accurate as of 1.4.1.*

Three exporters work: **FHIR R4**, **plain-text notes**, and **raw JSON**. Each is controlled independently in `synthea.properties`.

> **CSV and C-CDA do not exist.** Setting `exporter.csv.export` or `exporter.ccda.export` raises `NotImplementedError` at start-up, naming the issue that tracks it. That is deliberate — it used to fail obscurely or silently, which left you believing you had output you did not have. See [Known Limitations](Known-Limitations).

## FHIR R4 (default)

Enabled by default. Each patient is exported as one Bundle containing their whole record.

```properties
exporter.fhir.export = true
```

### Output structure

```
output/
├── fhir/
│   ├── Ada_Howell_a1b2c3d4.json     # one Bundle per patient
│   └── ...
└── notes/                            # if exporter.text.export = true
    ├── Ada_Howell_a1b2c3d4.txt
    └── ...
```

Filenames use the patient's name unless `exporter.use_uuid_filenames = true`.

### Bundle contents

A 10-patient run over ages 0–90 produces these 23 resource types. Counts are from that run, to give a sense of proportion.

| Resource | Count | What it carries |
|---|---|---|
| `Patient` | 10 | Demographics, address, four typed identifiers |
| `Encounter` | 416 | Every visit, with its facility and clinician |
| `Observation` | 2644 | Labs, vitals, social history |
| `Immunization` | 656 | Vaccination history |
| `Claim` | 416 | One per priced encounter |
| `ExplanationOfBenefit` | 416 | How each claim was split between payer and patient |
| `DocumentReference` | 416 | The clinical note for each encounter |
| `Condition` | 97 | Diagnoses, with true onset dates |
| `Procedure` | 73 | Procedures performed |
| `Organization` | 47 | Facilities and insurers |
| `Practitioner` | 44 | Clinicians |
| `PractitionerRole` | 44 | What each clinician does where |
| `Coverage` | 42 | Insurance periods across a lifetime |
| `DiagnosticReport` | 28 | Panels, referencing their Observations |
| `MedicationRequest` | 28 | Prescriptions with dosage and refills |
| `CarePlan` | 27 | Care plans, with goals and a care team |
| `CareTeam` | 27 | Who is looking after the patient |
| `Location` | 19 | Where a facility physically is |
| `AllergyIntolerance` | 10 | Allergies, with reactions and criticality |
| `Provenance` | 10 | One per patient: this record was generated |
| `Goal` | 4 | Care plan goals |
| `ImagingStudy` | 3 | Radiology studies (metadata; no pixels) |
| `MedicationAdministration` | 1 | Drugs given during a visit, not prescribed |

`Device` and `SupplyDelivery` are also supported. `Device` appears in larger populations; `SupplyDelivery` currently never does — see [Known Limitations](Known-Limitations).

### Reference ranges and interpretation

*Since 1.4.1.*

A lab Observation carries the interval its value should be read against, and a
high/low/normal flag derived from it:

```json
{
  "valueQuantity": {"value": 85.3, "unit": "fL", "code": "fL"},
  "referenceRange": [{"low": {"value": 80.0}, "high": {"value": 100.0}}],
  "interpretation": [{"coding": [{"code": "N", "display": "Normal"}]}]
}
```

Intervals are keyed by LOINC in `reference_ranges.json`, with sex and age
variants where those are clinically standard. **A code with no known interval
carries neither element** — the range is never guessed.

These are conventional adult intervals. Real ranges are established per
laboratory and per method, so nothing here is authoritative for interpreting a
real result — but it does mean the value arrives with the interval it was meant
to be compared against.

The flag is *derived* from the range rather than stored separately, so the two
cannot disagree. Only `H`, `L` and `N`: never `HH`/`LL`, because a critical
threshold is not the top of a reference interval.

### Panel members agree with each other

*Since 1.4.1.*

MCV, MCH and MCHC are definitions, not independent measurements:

```
MCV = HCT x 10 / RBC    MCH = HGB x 10 / RBC    MCHC = HGB x 100 / HCT
```

The modules draw each independently, so before 1.4.1 they contradicted each
other — 6 of 8 red-cell panels had an MCV more than 3 fL from what their own
HCT and RBC implied. They are now derived at the point the panel is recorded:
**HGB, MCV and MCHC are independent; HCT, RBC and MCH follow**. HGB carries the
severity of an anaemia and MCV its classification, so keeping those preserves
what the module meant.

Globulin is total protein minus albumin, and a white-cell differential is
scaled to 100% rather than clamped, so a neutrophilia still reads as one.

### Validity

Bundles are validated against the R4B models from `fhir.resources` in CI. A generated run produces:

- **0** validation issues
- **0** JSON nulls (FHIR has no null; an absent value is an absent field)
- **0** dangling `urn:uuid:` references

That last one matters for transaction bundles. Resources are emitted in dependency order — goals and the care team before the CarePlan that references them, reports after their Observations, and the `Provenance` last because it targets everything else — because a transaction bundle is applied in order and a reference to an entry that does not exist yet will not resolve.

### Export profiles

Which implementation guide the bundle is shaped for. *Since 1.4.0.*

```bash
synthea -p 100 --profile ips
```

```properties
exporter.fhir.profile = ips
```

| Profile | Bundle | What you get |
|---|---|---|
| `us-core` | transaction | The default. US Core profiles, race and ethnicity extensions. |
| `ips` | **document** | International Patient Summary: one Composition-led document with ordered sections. |
| `ehds` | **document per category** | EHDS priority categories: patient summary, ePrescription, laboratory result, medical imaging report, discharge report. |
| `none` | transaction | Valid R4 with no profile claims, for a consumer that has its own. |

Selection is by specificity: this setting, else the [locale pack's](Locale-Packs)
default, else US Core. `exporter.fhir.use_us_core_ig = false` still means
`none`, so existing configuration files keep working.

**US-specific extensions never appear in an international profile.** Race and
ethnicity use American OMB categories, and emitting them for a country that
does not record race would be inventing data.

#### What an IPS document looks like

```
first entry: Composition
sections: Problems, Medication Summary, Allergies and Intolerances,
          Immunizations, Results, Procedures, Plan of Care
```

The three required sections — problems, medications, allergies — are emitted
**even when empty**, carrying `nilknown` and "No known allergies":

```json
{
  "title": "Allergies and Intolerances",
  "emptyReason": {"coding": [{"code": "nilknown", "display": "Nil Known"}]},
  "text": {"div": "<div ...>No known allergies and intolerances.</div>"}
}
```

An *absent* allergies section means "we did not look", which is a different and
more dangerous thing to tell a clinician than "none known". Optional sections
are omitted when empty.

#### EHDS

One document per priority category, written into a subdirectory each:

```
output/fhir/
├── patient-summary/
├── eprescription/
├── laboratory-result/
├── medical-imaging/
└── discharge-report/
```

A category with nothing in it produces no document — an empty discharge report
is noise. Each document's references are closed over its own bundle, so it
stands alone for whoever receives it.

### Transaction vs collection

```properties
exporter.fhir.transaction_bundle = true    # POST-able transaction bundle
exporter.fhir.use_us_core = true           # tag resources with US Core profiles
```

### Load a bundle

```python
import base64
import json
from pathlib import Path

bundle = json.loads(Path("output/fhir/Ada_Howell_a1b2c3d4.json").read_text())

for entry in bundle["entry"]:
    resource = entry["resource"]
    if resource["resourceType"] == "DocumentReference":
        note = base64.b64decode(
            resource["content"][0]["attachment"]["data"]
        ).decode("utf-8")
        print(note)
        break
```

---

## Clinical notes

Every finished encounter gets a note: chief complaint, history of present illness, social history, allergies, medications, vitals, and an assessment and plan.

```properties
generate.clinical_notes = true     # default; set false to omit notes entirely
exporter.text.export = true        # also write one .txt per patient
```

Notes always appear in the FHIR bundle as a `DocumentReference` when `generate.clinical_notes` is on:

- base64 `text/plain` in `content.attachment.data`
- category `clinical-note`
- linked to its encounter via `context.encounter`
- authored by the encounter's clinician, with the facility as custodian

With `exporter.text.export`, you additionally get `output/notes/<patient>.txt` holding every note for that patient in order — useful when you want to read a record rather than load it.

### Post-processing hook

If you want notes rewritten in a clinician's voice by a language model, there is a seam for it. Nothing in this package calls out to such a service.

```python
from synthea.world import notes

def polish(text, person, encounter):
    return my_llm.rewrite(text)

notes.set_post_processor(polish)
```

A hook that raises is logged and the rendered note is kept, so a broken integration cannot silently lose your notes.

---

## Raw JSON

Writes the internal Synthea patient object, before FHIR mapping. Useful for debugging modules or building custom exporters.

```properties
exporter.json.export = true
```

Output: `output/json/<patient>.json`

---

## Controlling output

```properties
# Where files are written
exporter.baseDirectory = ./output/

# UUID filenames instead of patient names
exporter.use_uuid_filenames = false
```

To generate deceased patients only, use the CLI flag `--only-dead` rather than
a configuration key.

## See also

- [Configuration](Configuration) — every configuration key
- [Known Limitations](Known-Limitations) — what is not exported, and why
- [Reproducibility](Reproducibility) — the same seed produces the same bundles, byte for byte
