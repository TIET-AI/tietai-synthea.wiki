# Performance & Scaling

*Accurate as of 1.3.0.*

## What a patient costs

**Roughly 3.7 seconds per patient** across all 104 modules for ages 0–90, including the full FHIR export with notes and claims. A 10-patient run takes about 40 seconds.

Cost scales with how much life you simulate. A population of 20–40 year olds is far cheaper than one spanning 0–90, because most of the cost is timesteps: every module is asked to run on every timestep of every patient's life.

| Population | Ages | Approx. wall clock |
|---|---|---|
| 3 | 0–90 | ~11 s |
| 10 | 0–90 | ~40 s |
| 100 | 0–90 | ~6 min |
| 1 000 | 0–90 | ~1 h |

These are measured on a Windows laptop with the full module set. Restricting `--module` or narrowing the age range changes them substantially.

> **This is the main practical limitation of the generator today.** It is comfortable for hundreds of patients and painful above a few thousand. See [#71](https://github.com/TIET-AI/tietai-synthea/issues/71).

## What has already been fixed

Two order-of-magnitude problems were removed in 1.3.0. Both are worth knowing about if you are profiling your own modules, because both were invisible in the output.

**Lookup tables were re-parsed on every lookup.** `LookupTableTransition` read every cell of every candidate row each time it was consulted — stripping the string, splitting on `-`, calling `float` — across a few hundred rows, once per module per timestep. Profiling a 3-patient run put 195 of 221 seconds inside the matcher: **88% of the cost of generating a patient was re-parsing CSV text that never changes.** Tables are now compiled once.

```
3-patient profiled run:  221s -> 29.8s   (7.4x)
full test suite:         305s -> 200s
```

**Record lookups were quadratic.** `has_active_condition`, `has_active_medication`, `has_active_careplan` and `get_latest_observation` each scanned the whole record, and the logic engine calls them every timestep for every module — so cost grew with the square of the record size, which got much worse when 1.2.0 made records larger. Entries are now indexed by code as they start and removed as they end.

```
6 patients aged 40-85:   24.10 -> 14.76 s/patient   (39%)
```

## Where the time goes now

After those fixes, the profile is flat: no single hot spot dominates. The remaining cost is the state machine itself — 104 modules × every timestep × every patient — which is why [#71](https://github.com/TIET-AI/tietai-synthea/issues/71) calls for a compiled or vectorised core rather than another targeted fix.

To profile your own run:

```bash
python -m cProfile -o profile.stats -m synthea -p 3
python -m pstats profile.stats
# sort tottime
# stats 20
```

Sort by `tottime`, not `cumulative` — cumulative time will point at the simulation loop, which tells you nothing you did not already know.

## Parallel generation

```bash
synthea -p 1000 --threads 8
```

Patient N depends only on `(population seed, N)`, so **the population is identical however many workers you use** and whatever order they finish in. This is asserted by test. See [Reproducibility](Reproducibility).

## Large populations

Because a patient's output depends only on its seed, you can split a run across processes or machines with non-overlapping seed ranges and merge the results safely:

```bash
synthea -p 5000 -s 0    --threads 8 -o ./out-a &
synthea -p 5000 -s 5000 --threads 8 -o ./out-b &
wait
```

To bound memory, generate in batches — each `Person` holds its full clinical history in memory until export:

```python
from synthea.engine.generator import Generator, GeneratorOptions

options = GeneratorOptions()
options.population_size = 100

for seed in range(0, 10_000, 100):
    options.seed = seed
    Generator(options).run()   # each batch writes and frees
```

## Reducing cost

- **Narrow the age range.** `-a 30-50` simulates a fraction of the timesteps of `-a 0-90`.
- **Run fewer modules.** `-m diabetes -m hypertension` instead of all 104.
- **Turn off exporters you do not use.** `generate.clinical_notes = false` and `exporter.json.export = false`.
- **Use `exporter.use_uuid_filenames = true`** for very large runs, to avoid long filenames.

## See also

- [Reproducibility](Reproducibility) — why parallel runs stay identical
- [Known Limitations](Known-Limitations) — where performance sits among the other gaps
- [Configuration](Configuration)
