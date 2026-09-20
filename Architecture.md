# Architecture

*Accurate as of 1.4.0.*

This page explains Synthea's internal design — how the simulation engine, world model, module system, and exporters fit together.

## High-Level Overview

```
CLI / Python API
      │
      ▼
 Generator
  ├── reads GeneratorOptions + Config
  ├── loads Demographics data
  ├── spins up N worker processes (one Generator each)
  │
  └── per worker:
        Person (seed)
          │
          ▼
       Lifecycle Simulation
        ├── Birth → initialise attributes
        ├── for each time step (default: 1 week):
        │     ├── run all Module state machines
        │     └── check for death condition
        └── Export (FHIR / CSV / JSON)
```

## Project Structure

```
tietai-synthea/
├── pyproject.toml              # UV project config + dependencies
├── src/synthea/
│   ├── resources/              # Bundled data, shipped inside the package
│   │   ├── modules/            # 99 top-level modules, 256 JSON files with submodules
│   │   │   ├── allergies/
│   │   │   ├── breast_cancer/
│   │   │   ├── covid19/
│   │   │   └── *.json
│   │   ├── lookup_tables/      # 70 tables for lookup_table_transition
│   │   ├── providers/          # 50,000 facilities (8.5 MB)
│   │   ├── payers/             # Insurers and their plans
│   │   ├── costs/              # Encounter, procedure, medication, device prices
│   │   ├── geography/          # ZIP codes, SDOH, timezones
│   │   ├── templates/notes/    # Jinja2 clinical note template (1.3.0)
│   │   ├── cdc_growth_charts.json
│   │   ├── immunization_schedule.json
│   │   ├── names.yml
│   │   ├── biometrics.yml
│   │   ├── PROVENANCE.json     # Content hash per bundled file
│   │   └── synthea.properties  # Default configuration
│   ├── engine/
│   │   ├── generator.py        # Orchestration: workers, lifecycle
│   │   ├── module.py           # Module loader and runner
│   │   ├── state.py            # All state type implementations
│   │   ├── transition.py       # Transition evaluation; lookup tables compiled once (1.3.0)
│   │   ├── values.py           # GMF value forms and distributions (1.1.0)
│   │   └── logic.py            # Condition / logic evaluation
│   ├── modules/core/           # Core lifecycle modules (1.2.0)
│   │   ├── lifecycle.py        # Birth, growth, ageing, mortality
│   │   ├── encounter.py        # Wellness visits
│   │   ├── immunizations.py    # Schedule-driven vaccination
│   │   ├── health_insurance.py # Coverage over a lifetime (1.3.0)
│   │   └── quality_of_life.py
│   ├── world/
│   │   ├── person.py           # Patient model (attributes + health record)
│   │   ├── health_record.py    # Clinical event log, code-indexed, priced on write
│   │   ├── identity.py         # Names, addresses, identifiers (1.2.0)
│   │   ├── growth.py           # CDC growth charts, LMS percentiles (1.2.0)
│   │   ├── vitals.py           # Vital signs and reference ranges (1.2.0)
│   │   ├── mortality.py        # Gompertz–Makeham hazard (1.2.0)
│   │   ├── notes.py            # Clinical note generation (1.3.0)
│   │   ├── costs.py            # Cost tables and triangular sampling (1.3.0)
│   │   ├── demographics.py     # Geographic + census data loader
│   │   ├── location.py         # State / city / zip resolution
│   │   ├── provider.py         # Facility and clinician assignment (1.3.0)
│   │   └── payer.py            # Eligibility, plans, cost splitting (1.3.0)
│   ├── locale/                 # Locale packs (1.4.0)
│   │   ├── base.py             # LocalePack, IdentifierScheme, CodingPreferences
│   │   ├── __init__.py         # Registry and entry-point discovery
│   │   └── us.py               # The United States reference pack
│   ├── export/
│   │   ├── profiles.py         # US Core / IPS / EHDS export profiles (1.4.0)
│   │   ├── fhir.py             # FHIR R4 serialiser, 26 resource types
│   │   ├── exporter.py         # Base exporter + dispatch + TextExporter (1.3.0)
│   │   ├── terminology.py      # Code system URIs and UCUM (1.2.0)
│   │   └── validation.py       # R4B model validation, used as a CI gate (1.2.0)
│   ├── helpers/
│   │   ├── config.py           # synthea.properties reader/writer
│   │   ├── resources.py        # Locates bundled package data
│   │   ├── optional_data.py    # On-demand dataset fetch and cache (1.3.0)
│   │   └── rng.py              # Deterministic seed derivation (1.1.0)
│   └── cli.py                  # Click CLI entry point
├── tests/
│   ├── test_person.py
│   ├── test_state.py
│   ├── test_generator.py
│   ├── test_integration.py
│   ├── test_values.py            # GMF value forms (1.1.0)
│   ├── test_determinism.py       # Seed reproducibility (1.1.0)
│   ├── test_diagnosis_timing.py  # Onset vs diagnosis (1.1.0)
│   └── test_end_states.py        # Ending conditions/medications (1.1.0)
└── examples/
    ├── basic_generation.py
    ├── custom_module.py
    └── batch_export.py
```

## Core Components

### Generator (`engine/generator.py`)

The central orchestrator. Responsibilities:

- Parse `GeneratorOptions` and load `Config`
- Load demographic distributions from `resources/geography/`
- Assign each patient a birth date, location, gender, race/ethnicity, and socioeconomic status
- Run the lifecycle simulation (in-process, or across worker processes via `ProcessPoolExecutor`)
- Dispatch each completed `Person` to the configured exporters

### Module System (`engine/module.py`, `engine/state.py`, `engine/transition.py`)

Each disease module is a finite state machine loaded from JSON:

1. `module.py` reads the JSON file and instantiates `State` objects
2. On each time step, the module's current state is evaluated
3. `transition.py` picks the next state (direct, probabilistic, conditional)
4. `logic.py` evaluates boolean conditions against the `Person`'s current attributes

Modules are **composable**: any state can call a submodule via `CallSubmodule`, enabling reuse across conditions (e.g., an encounter template shared by many modules).

### Person and Health Record (`world/person.py`, `world/health_record.py`)

`Person` holds:
- **Attributes** — a dict of arbitrary key/value pairs set by modules (`age`, `gender`, `diabetes`, custom flags, etc.)
- **Health record** — an append-only log of clinical events (conditions, medications, encounters, observations, procedures, immunizations)
- **Vital signs** — current height, weight, BMI, blood pressure

`HealthRecord` maps directly onto FHIR resources at export time.

### Exporters (`export/`)

`exporter.py` reads the config and dispatches completed `Person` objects to:
- `FHIRExporter` — serialises the health record to a FHIR R4 Bundle
- `JSONExporter` — dumps the raw Python object as JSON
- `TextExporter` — writes each patient's clinical notes as a plain text file

Every FHIR resource is built through a single `_entry()` helper, which assigns
the US Core profile and prunes JSON nulls. That is deliberate: a new resource
type cannot forget either, because there is only one way to produce an entry.

`validation.py` checks a bundle against the R4B models from `fhir.resources`
and is run as a CI gate. It looks each model up by `resourceType` rather than
carrying a list, so a newly exported resource type is covered the moment it
appears without anyone remembering to extend it.

**Resource ordering is part of the contract.** A transaction bundle is applied
in order, so goals and the care team are emitted before the CarePlan that
references them, reports after their Observations, and the run-level
`Provenance` last, because it targets every other entry.

> `exporter.csv.export` and `exporter.ccda.export` appear in the configuration but are **not implemented**. Enabling either raises `NotImplementedError` at start-up, naming the issue that tracks it. See [Known Limitations](Known-Limitations).

Exporters are stateless and each worker process writes its own files.

## Threading Model

```
Parent process
  └─ ProcessPoolExecutor (N workers, one Generator built per worker)
        ├─ Worker 1: patient indices assigned by the pool
        ├─ Worker 2: ...
        └─ Worker N: ...
              each returns its statistics delta, merged by the parent
```

Each worker operates on independent `Person` objects with no shared mutable state, and builds its `Generator` once when it starts rather than having one pickled per patient.

Every patient's seed is derived from `(population seed, patient index)` with SHA-256, so **a run is fully reproducible regardless of worker count**: `--threads 8` produces the same population as `--threads 1`, byte for byte. No draw during simulation touches Python's global `random` module. See [Reproducibility](Reproducibility).

*Before 1.1.0 the seed was `seed + patient_index`, draws came from the global `random` module, and worker results were discarded so a parallel run reported zero patients generated.*

## Data Flow

```
synthea.properties
      │
      ▼
   Config
      │
      ├── Generator
      │     ├── Demographics → Person attributes
      │     ├── Modules → HealthRecord events
      │     └── Provider / Payer assignment
      │
      └── Exporters
            ├── FHIRExporter → output/fhir/*.json
            └── JSONExporter → output/json/*.json
```


## Threading model note (1.1.0)

The `Threading Model` heading above is historical; generation uses **processes**, not threads. `--threads N` sets the worker-process count.

## See also

- [Reproducibility](Reproducibility) — the seed model in detail
- [Module Value Forms](Module-Value-Forms) — how a state resolves its value
- [Known Limitations](Known-Limitations)
