# Configuration

*Accurate as of 1.3.0.*

Synthea is configured via a `synthea.properties` file. The built-in defaults live at `resources/synthea.properties`; pass a custom file with `-c path/to/file.properties`.

## Using a Configuration File

```bash
uv run synthea -c my-config.properties -p 100
```

Settings in your file override the built-in defaults. You only need to include the keys you want to change.

## Full Reference

### Exporter settings

```properties
# FHIR R4 output (default: true)
exporter.fhir.export = true

# Raw JSON output (default: false)
exporter.json.export = false

# Plain-text clinical notes, one file per patient (default: false)
exporter.text.export = false

# CSV and C-CDA are NOT implemented. Setting either to true raises
# NotImplementedError at start-up rather than failing obscurely later.
exporter.csv.export = false
exporter.ccda.export = false

# Output root directory
exporter.baseDirectory = ./output/

# Use UUID filenames instead of patient names
exporter.use_uuid_filenames = false

# FHIR bundle type: transaction or collection
exporter.fhir.transaction_bundle = true

# Tag resources with US Core profiles
exporter.fhir.use_us_core = true
```

```properties
# Drop deceased patients at export. They are still generated, and still
# counted in the run statistics.
exporter.only_living = false

# POST each patient's bundle to a FHIR server, as well as writing files.
# A server that fails is logged and does not stop the run.
exporter.fhir.server_url =
exporter.fhir.server_timeout = 30
```

> **One key is still inert**: `exporter.append_mode`. It only means something
> with a CSV exporter, which does not exist yet
> ([#42](https://github.com/TIET-AI/tietai-synthea/issues/42)).
>
> Everything else documented on this page is read and acted on. If you set
> something here and it appears to do nothing, that is a bug worth reporting.

### Location, module selection and reference year

```properties
# A state, and optionally a city, to draw patients from.
# The CLI's --state and --city win over these. A city without a state is
# ignored with a warning, because city names are not unique across states.
generate.geography.state =
generate.geography.city =

# Use census-derived age, sex and race distributions for that place.
# Off falls back to built-in national defaults.
generate.geography.use_demographics = true

# Restrict which disease modules run. Comma or space separated names, as
# printed by --list-modules. Core lifecycle modules always run, or patients
# would lose their identity, growth and vital signs. 'disabled' wins over
# 'enabled', and a filter matching nothing warns rather than silently
# generating patients with no disease at all.
generate.modules.enabled =
generate.modules.disabled =

# The year to treat as "now" when no explicit reference date is given.
# The CLI's -r / --reference-date wins over this.
generate.reference_year =

# The locale pack to generate for. See --list-locales.
generate.locale = us
```

### Generator settings

```properties
# Default population size when -p is not specified
generate.default_population = 10

# Thread pool size (use 1 for reproducibility with a seed)
generate.thread_pool_size = 4

# Generate only deceased patients
generate.only_dead_patients = false

# Max attempts to produce a patient that matches demographic criteria
generate.max_attempts_to_keep_patient = 1000

# Time step for simulation in milliseconds (default: 1 week)
generate.timestep = 604800000

# Reference year for age calculations (default: current year)
generate.reference_year = 2026
```

### Clinical notes

```properties
# Write a clinical note for every finished encounter (default: true).
# Notes are exported as a FHIR DocumentReference, and additionally as text
# files when exporter.text.export is on.
generate.clinical_notes = true
```

Set this to `false` if you do not want `DocumentReference` resources in your
bundles. See [Export Formats](Export-Formats) for the note format and the
post-processing hook.

### Cost settings

```properties
# Default costs when no payer-specific cost data is found
generate.costs.default_procedure_cost = 500.0
generate.costs.default_medication_cost = 255.0
generate.costs.default_encounter_cost = 125.0
generate.costs.default_immunization_cost = 136.0
```

### Geographic settings

```properties
# Default state when none is specified
generate.geography.state = Massachusetts

# Restrict city selection within the chosen state
generate.geography.city =

# Use real demographic distributions from census data
generate.geography.use_demographics = true
```

### Module settings

```properties
# Comma-separated list of modules to enable (empty = all)
generate.modules.enabled =

# Comma-separated list of modules to disable
generate.modules.disabled =
```

### Insurance / payer settings

Coverage is **not** configured through properties. Eligibility is decided in
code from the patient's age and socioeconomic status, and plans are read from
the bundled payer tables:

```
65 or over   -> Medicare
low income   -> Medicaid (74% take-up), else the coverage gap
otherwise    -> a private plan available in the patient's state
```

The constants live in `synthea/world/payer.py` (`MEDICARE_AGE`,
`MEDICAID_TAKEUP`, `EMPLOYER_SHARE`) and the annual switch chance in
`synthea/modules/core/health_insurance.py`. See
[Known Limitations](Known-Limitations) for what this model does and does not
claim to reproduce.

## Example: FHIR-only, transaction bundles

```properties
exporter.fhir.export = true
exporter.json.export = false
exporter.fhir.transaction_bundle = true
generate.thread_pool_size = 8
generate.default_population = 500
```

The bundles are written to disk as transaction bundles, ready to POST. This
implementation does not post them for you.

## Example: Large population benchmark

```properties
generate.thread_pool_size = 16
generate.default_population = 10000
exporter.use_uuid_filenames = true
exporter.baseDirectory = /data/synthea-output/
exporter.fhir.export = true
generate.clinical_notes = false
```

Turning notes off is worth it for a large benchmark run: it removes a
`DocumentReference` per encounter, which is the largest single contributor to
bundle size.

## Programmatic Configuration Override

You can override any property at runtime via the Python API:

```python
from synthea.helpers.config import Config

config = Config("resources/synthea.properties")
config.set("exporter.fhir.export", "true")
config.set("generate.thread_pool_size", "8")
```
