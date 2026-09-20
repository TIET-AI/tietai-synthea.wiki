# Testing

*Accurate as of 1.3.0.*

## Running the Test Suite

```bash
# Run all tests
uv run pytest

# Verbose output
uv run pytest -v

# Run a specific file
uv run pytest tests/test_person.py

# Run a specific test
uv run pytest tests/test_state.py::test_condition_onset

# Stop on first failure
uv run pytest -x
```

## Coverage

```bash
# Terminal coverage report
uv run pytest --cov=synthea --cov-report=term-missing

# HTML report (open htmlcov/index.html)
uv run pytest --cov=synthea --cov-report=html

# Fail if coverage drops below 80%
uv run pytest --cov=synthea --cov-fail-under=80
```

## Parallel Test Execution

```bash
# Auto-detect CPU count
uv run pytest -n auto

# Fixed number of workers
uv run pytest -n 4
```

## Test Structure

```
tests/
├── test_person.py                 # Person attributes and health record
├── test_state.py                  # State machine basics
├── test_state_implementations.py  # Every state type
├── test_generator.py              # Generator orchestration and stats
├── test_integration.py            # End-to-end generation
├── test_values.py                 # GMF value forms and distributions
├── test_determinism.py            # Seed reproducibility, serial and parallel
├── test_diagnosis_timing.py       # Onset separate from diagnosis
├── test_end_states.py             # Ending conditions, medications, care plans
├── test_lifecycle.py              # Birth, growth, ageing, mortality
├── test_lookup_tables.py          # Lookup table matching, vs a reference impl
├── test_providers.py              # Facility and clinician assignment
├── test_insurance.py              # Eligibility, cost splitting, claims
├── test_notes.py                  # Clinical note generation and export
├── test_export_coverage.py        # Every exported resource type
├── test_fhir_validity.py          # R4B validation gate
├── test_packaged_resources.py     # Bundled data ships and is readable
└── test_output_and_module_count.py
```

The suite is **391 tests**. Several generate small populations, so a full run
takes around 20 minutes; the export and lifecycle tests are the slow ones.

## Writing Tests

```python
# tests/test_my_module.py
import pytest
from synthea import Generator, GeneratorOptions


@pytest.fixture
def generator():
    opts = GeneratorOptions()
    opts.population_size = 1
    opts.seed = 42
    opts.threads = 1
    return Generator(opts)


def test_generates_one_patient(generator):
    generator.run()
    assert generator.stats["total_generated"] == 1


def test_fhir_output_exists(generator, tmp_path):
    from pathlib import Path
    generator.options.output_dir = str(tmp_path)
    generator.run()

    fhir_files = list((tmp_path / "fhir").glob("*.json"))
    # One bundle per patient; facilities and clinicians go inside it
    assert len(fhir_files) == 1


def test_patient_has_conditions(generator):
    from synthea.world.person import Person
    person = Person(seed=42)
    person.init_health_record()
    generator._simulate_life(person)

    # At minimum a person should have recorded encounters
    assert len(person.health_record.encounters) > 0
```

## Validate a Custom Module

```bash
# Check JSON syntax and required fields
uv run python -m synthea.validate_module resources/modules/my_module.json
```

## Continuous Testing

```bash
# Watch for file changes and re-run (requires pytest-watch)
uv run ptw

# Use testmon to only rerun affected tests
uv run pytest --testmon
```

## CI Configuration (GitHub Actions)

```yaml
name: Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v3
        with:
          python-version: "3.11"
      - run: uv pip install -e ".[dev]"
      - run: uv run pytest --cov=synthea --cov-fail-under=80
```
