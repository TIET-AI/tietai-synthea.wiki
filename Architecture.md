# Architecture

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
│   │   ├── cdc_growth_charts.json     # bundled, not yet read — see Known Limitations
│   │   ├── immunization_schedule.json # bundled, not yet read
│   │   ├── names.yml                  # bundled, not yet read
│   │   ├── biometrics.yml             # bundled, not yet read
│   │   └── synthea.properties         # Default configuration
│   ├── engine/
│   │   ├── generator.py        # Orchestration: workers, lifecycle
│   │   ├── module.py           # Module loader and runner
│   │   ├── state.py            # All state type implementations
│   │   ├── transition.py       # Transition evaluation
│   │   ├── values.py           # GMF value forms and distributions (1.1.0)
│   │   └── logic.py            # Condition / logic evaluation
│   ├── world/
│   │   ├── person.py           # Patient model (attributes + health record)
│   │   ├── health_record.py    # Clinical event log
│   │   ├── demographics.py     # Geographic + census data loader
│   │   ├── location.py         # State / city / zip resolution
│   │   ├── provider.py         # Provider selection
│   │   └── payer.py            # Insurance assignment
│   ├── export/
│   │   ├── fhir.py             # FHIR R4 serialiser
│   │   └── exporter.py         # Base exporter + dispatch
│   ├── helpers/
│   │   ├── config.py           # synthea.properties reader/writer
│   │   ├── resources.py        # Locates bundled package data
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

> `exporter.csv.export` and `exporter.ccda.export` appear in the configuration but are **not implemented**. Enabling CSV raises an import error. See [Known Limitations](Known-Limitations).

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
