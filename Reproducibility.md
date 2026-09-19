# Reproducibility

*Since 1.1.0.*

A population seed fully determines the population. The same seed produces the same patients, in the same order, on one worker or many, on any machine running the same version.

Before 1.1.0 none of that was true: states and transitions drew from Python's global `random` module, record identifiers came from system entropy, and `--threads 4` produced a different population on every run.

## The guarantee

Given the same **version**, the same **seed** and the same **module set**:

| | Guaranteed |
|---|---|
| Patient *N* is identical regardless of how many patients ran before it | yes |
| Two runs export byte-identical files | yes |
| `--threads 8` produces the same population as `--threads 1` | yes |
| Seeding Python's global `random` elsewhere in your process changes nothing | yes |
| The same seed reproduces a population from a **different version** | **no** — see below |

That last row matters. Fixing an engine defect changes what the modules produce, so patients are not comparable across releases. Pin an exact version for any dataset you need to regenerate.

## How a patient's seed is derived

Each patient's seed is a pure function of the population seed and the patient's index:

```python
from synthea.helpers.rng import derive_seed

derive_seed(42, 0)            # 17395415385865885532
derive_seed(42, 0)            # same, always
derive_seed(42, 0, "person")  # the default stream
```

`derive_seed` hashes `(stream, seed, index)` with SHA-256 and takes 64 bits. Two properties follow:

- **Order independence.** Patient 7 is the same whether you generate 8 patients or 8,000, and whichever worker happens to pick it up.
- **Stream separation.** Clinician generation and record identifiers draw from their own streams, so adding a clinician or an extra resource does not shift the patients.

Python's built-in `hash()` is deliberately not used: it is salted per process, so it would differ between runs and between workers.

```python
from synthea.helpers.rng import derive_seed, resolve_seed, random_seed

derive_seed(seed, index, stream="person")   # deterministic child seed
resolve_seed(None, index)                   # random when no population seed is set
random_seed()                               # fresh seed from system entropy
```

## Writing reproducible code

Everything that happens during simulation must draw from the patient's own generator, `person.random`, which is a `random.Random` seeded as above.

```python
# Correct — reproducible
value = person.random.uniform(low, high)
choice = person.random.choice(options)

# Wrong — breaks reproducibility
import random
value = random.uniform(low, high)
```

If you write a custom state, transition or exporter, use `person.random`. The engine no longer calls `random.seed()` anywhere, precisely so that results cannot depend on how many draws unrelated code happened to make.

## Record identifiers

Resource identifiers are drawn from a per-patient stream seeded from the patient's seed, not from `uuid.uuid4()`. `uuid.uuid4()` reads system entropy, so it would make two runs differ even when every clinical decision matched.

```python
person.record.new_id()          # reproducible UUID for a record entry
person.record.adopt(entry)      # give an externally created entry a reproducible id
```

## Parallel generation

`--threads N` uses a process pool. Each worker builds one `Generator` when it starts, rather than having one pickled for every patient, and returns the statistics it produced so the parent's totals are correct. Before 1.1.0 worker results were discarded, so a parallel run always reported zero patients generated.

Because a patient's seed depends only on `(population seed, index)`, workers need no coordination and the result does not depend on how work was distributed.

```bash
synthea -p 1000 -s 42 --threads 1   # same 1000 patients
synthea -p 1000 -s 42 --threads 8   # as these
```

## Pinning the simulation clock

One thing a seed does **not** pin is the reference date, which defaults to today. Two runs on different days simulate to different end dates and produce different patients even with the same seed. Set it explicitly when you need stability:

```bash
synthea -p 100 -s 42 -r 20200101
```

```python
from datetime import datetime

options.reference_date = datetime(2020, 1, 1)
```

`GeneratorOptions.end_date` defaults to `None` and resolves to `reference_date`. Set it only when the simulation should stop earlier than the reference date.

## Verifying it yourself

```bash
synthea -p 20 -s 42 -r 20200101 -o run-a
synthea -p 20 -s 42 -r 20200101 -o run-b
diff -r run-a/fhir run-b/fhir && echo "identical"
```

The test suite checks this on every change: see `tests/test_determinism.py`, which compares exported bytes rather than summary statistics, and asserts that a two-worker run matches a sequential one.

## See also

- [Module Value Forms](Module-Value-Forms) — where the random draws in a module come from
- [Python API](Python-API)
- [Known Limitations](Known-Limitations)
