# Locale Packs

*Unreleased — on `dev`, will ship in 1.4.0.*

Everything country-specific — names, addresses, identifiers, coverage,
currency, coding conventions, note language — lives in a **locale pack**, so
using the generator outside the United States does not mean forking it.

```bash
synthea --list-locales
synthea -p 100 --locale us
```

```properties
generate.locale = us
```

## What ships today

One pack: **`us`**, the reference locale. It is the one the bundled modules and
reference data were built around, which is a statement about history, not about
who the generator is for.

```
$ synthea --list-locales
1 locale pack(s) installed:

  us       United States  (default)
           country US, language en, currency USD
           profile us-core, identifiers: SS, MR, DL, PPN
```

Spain (`es`) is [#46](https://github.com/TIET-AI/tietai-synthea/issues/46) and
needs the export profile work in
[#47](https://github.com/TIET-AI/tietai-synthea/issues/47) first.

## The two rules

**The engine never branches on a locale code.** There is no `if locale == 'es'`
anywhere, and there must never be. If behaviour differs by country it belongs
in a pack. A branch is a fork that has not admitted it yet.

**A pack needs no engine change to exist.** Packs are discovered through the
`synthea.locales` entry point, so yours can live in its own repository and ship
to PyPI without this project knowing about it:

```toml
[project.entry-points."synthea.locales"]
es = "synthea_locale_es:PACK"
```

## What a pack controls

| | |
|---|---|
| Names | how a name is *structured*, not just which names exist |
| Address | format, postal code, country |
| Contact | telephone and email conventions |
| Identifiers | which exist, their FHIR system, format, age limits, how common |
| Race and ethnicity | the categories recorded — **or none at all** |
| Data files | demographics, geography, providers, payers, costs |
| Coding | SNOMED edition, national classifications, RxNorm vs ATC |
| Conventions | currency, temperature unit, note language |
| Export profile | US Core, IPS, EHDS |

## Two decisions worth understanding

**Names come from a function, not a list.** Name *structure* is not universal:
Spain uses two surnames, Iceland uses patronymics, and some cultures do not
split a name into given and family at all. An interface that only accepted name
lists would have quietly forced every country into the American shape.

**An empty `race_categories` means this locale does not record race**, and the
exporter omits the extension. Most countries do not record it. The alternative
— mapping a population onto the American OMB categories — would be inventing
data that then looks authoritative in an export.

## An unknown locale is an error

```
$ synthea -p 10 --locale atlantis
LookupError: Unknown locale 'atlantis'. Available: us.
```

Not a silent fall back to `us`. Quietly generating American patients for
someone who asked for Spain is the kind of wrong that is only noticed much
later, by which point the data has been used for something.

## Selecting `us` changes nothing

Moving identity behind the locale interface changed which function draws from
the patient's random generator, but not the order of the draws. That is
asserted rather than assumed: a test holds the SHA-256 of every bundle from a
seeded population generated *before* the refactor, and fails if the output
moves by a byte.

That matters because the failure mode is silent. If a draw were reordered, the
output would still look completely fine while every seeded dataset anyone had
generated quietly stopped reproducing.

## Writing one

See [`docs/writing-a-locale-pack.md`](https://github.com/TIET-AI/tietai-synthea/blob/main/docs/writing-a-locale-pack.md)
in the repository. The short version:

```python
from synthea.locale.base import IdentifierScheme, LocalePack

def assign_name(person):
    person.attributes['first_name'] = person.random.choice(GIVEN_NAMES)
    person.attributes['last_name'] = person.random.choice(SURNAMES)

PACK = LocalePack(
    code='xx', name='Examplia', country_code='XX',
    language='xx', currency='EUR',
    assign_name=assign_name,
)
```

Two things to get right:

**Draw from `person.random`, never the `random` module.** A seeded run is a
promise the project makes, and using the global module breaks it silently —
two runs of the same seed produce different people and nothing tells you.

**Identifiers must not be able to collide with real ones.** Generated records
end up in test systems next to real ones. Use a never-issued range, a reserved
prefix, or — cleanest where the identifier has a checksum — a deliberately
invalid check character, so real validation rejects it everywhere.

## See also

- [Configuration](Configuration) — `generate.locale`
- [CLI Reference](CLI-Reference) — `--locale`, `--list-locales`
- [Known Limitations](Known-Limitations) — what is still US-shaped
