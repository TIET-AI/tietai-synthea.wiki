# Troubleshooting

## UV not found

```
command not found: uv
```

**Fix:**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
# Then add to PATH
export PATH="$HOME/.cargo/bin:$PATH"
# Or add to your shell profile:
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
```

---

## Module not found

```
ModuleNotFoundError: No module named 'synthea'
```

**Fix:** Install the package in editable mode:

```bash
uv pip install -e .
```

---

## Slow generation

**Cause:** Default single-threaded mode.

**Fix:**

```bash
uv run synthea -p 1000 --threads 8
```

Or add to config:

```properties
generate.thread_pool_size = 8
```

---

## Out of memory for large populations

**Fix:** Generate in batches:

```bash
# 10 000 patients in batches of 1 000
for seed in $(seq 0 1000 9000); do
  uv run synthea -p 1000 -s $seed --threads 4 -o ./output
done
```

Each batch writes its files and frees the memory it used, so peak usage stays bounded by the batch size rather than the total population.

---

## No patients generated / stats show 0

**Cause:** Demographic filter too narrow — age range or gender filter has no matching patients in the selected location.

**Fix:**

1. Widen the age range: `-a 0-99`
2. Remove the gender filter
3. Try a different state / city

---

## FHIR validation errors when posting to a server

**Symptom:** Server rejects bundles with `422 Unprocessable Entity`.

**Common causes and fixes:**

| Error | Fix |
|-------|-----|
| `Missing required field: status` on Condition | Upgrade to latest Synthea; default `status` was added |
| `Unknown resource type` | Ensure server supports FHIR R4 (not DSTU2 / STU3) |
| `Narrative required` | Set `exporter.fhir.transaction_bundle = false` and use `collection` type |
| Duplicate patient IDs | Run with `exporter.use_uuid_filenames = true` |

---

## Reproducibility — same seed gives different output

**Cause:** Using more than 1 thread. Thread scheduling is non-deterministic.

**Fix:**

```bash
uv run synthea -p 100 -s 12345 --threads 1
```

---

## Module validation fails

```
KeyError: 'states'
```

**Fix:** Every module JSON must have a top-level `states` object and exactly one `"type": "Initial"` state and at least one `"type": "Terminal"` state.

Run the validator:

```bash
uv run python -m synthea.validate_module resources/modules/my_module.json
```

---

## Enabling CSV or C-CDA raises NotImplementedError

**Cause:** Neither exporter exists. The configuration keys are recognised so
that a config file written for upstream Synthea does not fail with an unknown
key, but setting them to `true` refuses at start-up rather than silently
producing nothing.

**Fix:** Use the exporters that work — FHIR R4, raw JSON, and plain-text
clinical notes:

```properties
exporter.fhir.export = true
exporter.json.export = true
exporter.text.export = true
```

A CSV exporter matching the upstream layout is tracked in
[#42](https://github.com/TIET-AI/tietai-synthea/issues/42).

---

## Getting more help

- [GitHub Issues](https://github.com/TIET-AI/tietai-synthea/issues) — bug reports and feature requests
- [GitHub Discussions](https://github.com/TIET-AI/tietai-synthea/discussions) — questions and community help
- Run with `--log-level debug` for verbose output that usually pinpoints the problem
