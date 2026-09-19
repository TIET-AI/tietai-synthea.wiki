# Module Value Forms

*Since 1.1.0.*

Several states in a module carry a value: the quantity an `Observation` records, how long a `Delay` waits, how severe a `Symptom` is, what a `SetAttribute` stores. The Generic Module Framework lets you write that value in several ways, and a state uses exactly one of them.

Before 1.1.0 only `exact` and `range` were understood. Everything else was silently dropped, so observations exported with no value and every `Delay` in the bundled modules resolved to zero.

## The forms

### `exact` — a literal

```json
{ "type": "Observation", "exact": { "quantity": 5 }, "unit": "mg/dL" }
```

### `range` — uniform between bounds

```json
{ "type": "Observation", "range": { "low": 250, "high": 500 }, "unit": "10*3/uL" }
```

An optional `decimals` rounds the result.

### `distribution` — a named distribution

```json
{
  "type": "Delay",
  "distribution": { "kind": "GAUSSIAN", "parameters": { "mean": 90, "standardDeviation": 30 } },
  "unit": "days"
}
```

| `kind` | Parameters | Notes |
|---|---|---|
| `EXACT` | `value` | A literal, in distribution form |
| `UNIFORM` | `low`, `high` | |
| `GAUSSIAN` | `mean`, `standardDeviation`, optional `min` / `max` | `min` and `max` clamp the sample |
| `EXPONENTIAL` | `mean` | Non-negative |

A sibling `round` flag rounds the sample to a whole number. It defaults to false.

```json
{ "kind": "EXPONENTIAL", "round": false, "parameters": { "mean": 14 } }
```

An unrecognised `kind` logs a warning **once per process** and falls back to `EXACT`. It no longer fails silently.

### `attribute` and `value_attribute` — read a patient attribute

Which key to use depends on the state, because `attribute` means different things:

| State | Key naming the value source | Why |
|---|---|---|
| `Observation`, `VitalSign`, `Symptom` | `attribute` | The state has no other use for the key |
| `SetAttribute` | `value_attribute` | Here `attribute` names the **target** of the assignment |

```json
{ "type": "SetAttribute", "attribute": "hospice_reason", "value_attribute": "breast_cancer_condition" }
```

```json
{ "type": "Observation", "attribute": "bmi", "unit": "kg/m2", "codes": [ ... ] }
```

Confusing the two would make `SetAttribute` read the attribute it is about to write, so the engine requires each state to declare which key it means.

### `vital_sign` — read a current vital sign

```json
{ "vital_sign": "Glucose", "unit": "mg/dL", "codes": [ { "system": "LOINC", "code": "2339-0", "display": "Glucose" } ] }
```

> **Known limitation.** `VitalSign` states currently set the value on the patient but record no `Observation`, so observations sourced this way still export without a value. Tracked in [#32](https://github.com/TIET-AI/tietai-synthea/issues/32).

### `value_code` and `value` — coded and literal values

```json
{ "type": "Observation", "value_code": { "system": "SNOMED-CT", "code": "260385009", "display": "Negative" } }
```

## Precedence

When more than one form is present the engine takes the first that applies, in this order:

`exact` → `range` → `distribution` → `value_attribute` → the state's declared attribute key → `vital_sign` → `value_code` → `value`

## Durations

`Delay` and any other state expressing a duration resolve the quantity with the rules above, then apply a unit.

**The unit comes from the value block first, then the state.** `exact` and `range` carry their own `unit`; a `distribution` block does not, so the unit sits on the state:

```json
{ "type": "Delay", "exact": { "quantity": 1, "unit": "weeks" } }
{ "type": "Delay", "distribution": { "kind": "GAUSSIAN", "parameters": { "mean": 90, "standardDeviation": 30 } }, "unit": "days" }
```

Units: `seconds`, `minutes`, `hours`, `days`, `weeks`, `months` (30 days), `years` (365 days), singular or plural. An unknown unit logs once and is treated as days.

A zero duration completes immediately rather than consuming a timestep.

> **Write the duration on the state, not under a `delay` key.** The engine used to look for a nested `delay` object. Not one of the 534 `Delay` states in the bundled modules has one, so every delay resolved to zero and disease progression ran at the speed of the simulation clock. Fixed in 1.1.0 ([#27](https://github.com/TIET-AI/tietai-synthea/issues/27)).

## The `Symptom` probability gate

A `Symptom` state may carry a `probability`, meaning only that fraction of patients reaching it express the symptom at all. The rest leave it unchanged.

```json
{ "type": "Symptom", "symptom": "Lump/mass", "probability": 0.83, "range": { "low": 20, "high": 60 } }
```

Absent the key, the state always acts.

## Using the resolver directly

If you are writing a custom state:

```python
from synthea.engine.values import value_for, duration_for, sample_distribution, passes_probability

value_for(definition, person, default=0.0, attribute_key='attribute')
duration_for(definition, person)              # -> datetime.timedelta
sample_distribution(definition['distribution'], person)
passes_probability(definition, person)
```

Every draw goes through `person.random`, so values are reproducible — see [Reproducibility](Reproducibility).

## See also

- [Disease Modules](Disease-Modules) — writing a module
- [Reproducibility](Reproducibility)
- [Known Limitations](Known-Limitations)
