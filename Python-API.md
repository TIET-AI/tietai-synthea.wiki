# Python API

Synthea exposes a full Python API for integrating synthetic patient generation into your own pipelines.

## Installation

```bash
pip install tietai-synthea
```

For a source checkout:

```bash
uv pip install -e .   # or: pip install -e .
```

## Core Classes

| Class | Module | Purpose |
|-------|--------|---------|
| `Generator` | `synthea` | Main entry point — orchestrates full population generation |
| `GeneratorOptions` | `synthea` | Configuration object for a generation run |
| `Person` | `synthea.world.person` | Represents a single patient and their health state |
| `Config` | `synthea.helpers.config` | Reads and writes `synthea.properties` values |
| `FHIRExporter` | `synthea.export.fhir` | Serializes a `Person` to a FHIR R4 bundle |
| `HealthRecord` | `synthea.world.health_record` | The patient's clinical event log |
| `value_for`, `duration_for` | `synthea.engine.values` | Resolve a module state's value or duration *(1.1.0)* |
| `derive_seed`, `resolve_seed` | `synthea.helpers.rng` | Deterministic seed derivation *(1.1.0)* |

## Quick Start

```python
from synthea import Generator, GeneratorOptions

options = GeneratorOptions()
options.population_size = 100
options.state = "California"
options.city = "San Francisco"
options.seed = 12345

generator = Generator(options)
generator.run()

print(f"Generated : {generator.stats['total_generated']}")
print(f"Living    : {generator.stats['living']}")
print(f"Dead      : {generator.stats['dead']}")
```

Run with UV:

```bash
uv run python my_script.py
```

## GeneratorOptions

```python
from datetime import datetime
from synthea import GeneratorOptions

opts = GeneratorOptions()

opts.population_size     = 100      # Number of patients
opts.seed                = 42       # Population seed (None = non-reproducible)
opts.clinician_seed      = None     # Separate clinician stream; derived from seed if None
opts.state               = "Texas"  # US state
opts.city                = "Austin" # City within state
opts.gender              = None     # "M", "F", or None (both)
opts.min_age             = 20       # Lower age bound
opts.max_age             = 65       # Upper age bound
opts.threads             = 4        # Worker *processes*
opts.reference_date      = datetime(2020, 1, 1)  # Simulation "today"; defaults to now
opts.end_date            = None     # Stop earlier than reference_date; None = reference_date
opts.only_dead_patients  = False    # Emit only deceased patients
opts.overflow_population = 0
opts.keep_patients_path  = None     # File of patient ids to keep
opts.log_level           = "info"
```

> **Output location is a config setting, not an option.** Use
> `config.set("exporter.baseDirectory", "./output")` and pass the `Config` to the
> `Generator`, or `-o` on the command line.

> **Pin `reference_date` for reproducibility.** It defaults to *now*, so two runs on
> different days simulate to different end dates and produce different patients even
> with the same seed. See [Reproducibility](Reproducibility).

> **Enabling specific modules** is done through config keys, not an options field:
> `config.set(f"generate.{module_name}", False)` for each module you want off.

## Working with Individual Patients

```python
from datetime import datetime
from synthea.world.person import Person
from synthea.engine.generator import Generator, GeneratorOptions
from synthea.export.fhir import FHIRExporter
from pathlib import Path

# Build a specific patient
person = Person(seed=99)
person.attributes.update({
    "gender": "F",
    "birth_date": datetime(1985, 3, 22),
    "first_name": "Maria",
    "last_name": "Santos",
    "race": "hispanic",
    "ethnicity": "hispanic",
})
person.init_health_record()

# Simulate the patient's life
generator = Generator(GeneratorOptions())
generator._simulate_life(person)

# Export to FHIR R4
exporter = FHIRExporter(generator.config, Path("./output"))
output_file = exporter.export(person, 0)   # second argument is the simulation time
print(f"FHIR bundle written to: {output_file}")
```

## Batch Processing

```python
from synthea import Generator, GeneratorOptions
import concurrent.futures

def generate_state(state: str, n: int, seed: int) -> dict:
    opts = GeneratorOptions()
    opts.population_size = n
    opts.state = state
    opts.seed = seed
    g = Generator(opts)
    g.run()
    return {"state": state, **g.stats}

states = ["California", "Texas", "New York", "Florida"]

with concurrent.futures.ThreadPoolExecutor(max_workers=4) as pool:
    futures = [
        pool.submit(generate_state, s, 250, i * 1000)
        for i, s in enumerate(states)
    ]
    for f in concurrent.futures.as_completed(futures):
        r = f.result()
        print(f"{r['state']}: {r['total_generated']} patients")
```

Each `Generator` already parallelises internally via `opts.threads`, which spawns
worker **processes**. Nesting that inside your own pool is usually slower, not
faster — prefer one `Generator` with a higher `threads` value.

```python
```

## Streaming / Generator Pattern

For very large populations, generate patients one at a time to control memory:

```python
from synthea import Generator, GeneratorOptions

opts = GeneratorOptions()
opts.population_size = 1   # Generate one at a time in a loop
opts.seed = 0

generator = Generator(opts)

for i in range(10_000):
    opts.seed = i
    generator.run()
    # Each iteration writes output files incrementally
```

## Accessing the FHIR Bundle in Memory

```python
import json
from pathlib import Path
from synthea import Generator, GeneratorOptions

opts = GeneratorOptions()
opts.population_size = 5
generator = Generator(opts)
generator.run()

# Read all generated FHIR bundles
fhir_dir = Path(opts.output_dir) / "fhir"
for bundle_file in fhir_dir.glob("*.json"):
    if bundle_file.name.startswith(("hospital", "practitioner")):
        continue
    bundle = json.loads(bundle_file.read_text())
    patient = next(
        e["resource"] for e in bundle["entry"]
        if e["resource"]["resourceType"] == "Patient"
    )
    print(f"Patient: {patient.get('id')} — {patient.get('name', [{}])[0].get('family')}")
```

## Custom Configuration via API

```python
from synthea.helpers.config import Config
from synthea import Generator, GeneratorOptions

config = Config()
config.set("exporter.fhir.export", "true")
config.set("exporter.text.export", "true")   # plain-text clinical notes
config.set("generate.thread_pool_size", "8")

opts = GeneratorOptions()
opts.population_size = 500
opts.config_path = None   # Config object passed directly

generator = Generator(opts, config=config)
generator.run()
```

## Stats Object

After `generator.run()`, `generator.stats` contains exactly these four keys:

```python
{
    "total_generated": 100,
    "living": 87,
    "dead": 13,
    "rejected": 0,
}
```

Counts of encounters, medications and elapsed time are **not** in `stats`; earlier
versions of this page listed them in error. Derive clinical counts from the exported
bundles, or from `person.record` when you hold the `Person`.

*Since 1.1.0 these totals are also correct for parallel runs — worker results used to
be discarded, so `--threads N` always reported zero.*


## Reproducible generation *(1.1.0)*

```python
from synthea.helpers.rng import derive_seed

derive_seed(42, 0)          # 17395415385865885532 — stable across runs and machines
```

Every draw during simulation comes from `person.random`, a `random.Random` seeded from
`(population seed, patient index)`. If you write a custom state or exporter, use
`person.random` rather than the global `random` module, or you will break
reproducibility. See [Reproducibility](Reproducibility).

## Reading the health record directly

```python
person.record.conditions        # every Condition, with .time (onset) and .end_time
person.record.medications
person.record.encounters
person.record.observations

# Since 1.1.0: find entries again
person.record.find_by_state("hypertension", "Onset_Hypertension")
person.record.find_by_codes(codes, person.record.conditions)
person.record.new_id()          # reproducible UUID for a record entry
```

A condition's `time` is its **onset**; `condition.encounter` is the visit that
diagnosed it, and may be `None` if no visit has found it yet. See
[Module Value Forms](Module-Value-Forms).

## See also

- [Reproducibility](Reproducibility)
- [Module Value Forms](Module-Value-Forms)
- [Known Limitations](Known-Limitations) — note that generated patients currently have no names or vital signs
