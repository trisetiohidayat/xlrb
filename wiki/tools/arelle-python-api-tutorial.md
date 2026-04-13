---
title: Arelle Python API Tutorial
date: 2026-04-12
tags: [arelle, xbrl, python, api, tutorial, development]
sources: [xbrl-international-web]
links: [[Arelle]], [[XBRL]], [[Formula-Asersi-XBRL]], [[Inline-XBRL]], [[Odoo-XBRL-Integration]]
---

# Arelle Python API Tutorial

**Summary:** Arelle menyediakan Python API yang powerful untukXBRL processing — loading, validating, querying, dan exporting XBRL documents dan taxonomies. API ini adalah fondasi untuk integrasi dengan Odoo ERP dan automation pipeline.

## Overview

Arelle adalah platform XBRL open-source yang bisa digunakan:
- **Command line** — `arelleCmdLine`
- **Python API** — import langsung di script
- **Plugin architecture** — extend dengan custom functionality

```
pip install arelle
```

---

## Basic Usage

### Load XBRL Instance

```python
from arelle import ModelXbrl

# Load instance document
model = ModelXbrl.load("path/to/instance.xml")

# Query facts
for fact in model.facts:
    print(fact.concept.name, fact.value, fact.unit)

model.close()
```

### Load Taxonomy Only

```python
from arelle import ModelXbrl

# Load taxonomy without instance
model = ModelXbrl.load("path/to/taxonomy.zip")

# List all concepts
for concept in model.concepts.values():
    print(concept.name, concept.label())

model.close()
```

---

## Validation

### Basic Validation

```python
from arelle import ModelXbrl, CntlrCmdLine

model = ModelXbrl.load(
    "instance.xml",
    auditModel=True,
    validate=True
)

# Check for errors
for entry in model.errors:
    print(f"Error: {entry}")

model.close()
```

### Formula Validation

```python
# Enable formula assertions
model = ModelXbrl.load(
    "instance.xml",
    validate=True,
    arcroleFilters=["http://www.xbrl.org/2016/assertions-consistency-arcrole"]
)

# Check assertion results
for asr in model.modelAssertions or []:
    print(f"Assertion: {asr.id}, status: {asr.status}")
```

### ESEF Validation Plugin

```python
from arelle import CntlrCmdLine

# Run with ESEF plugin
controller = CntlrCmdLine()
controller.run([
    "--plugin", "ESEF|validate",
    "--file", "instance.xml",
])
```

---

## Querying Facts

### Get Facts by Concept Name

```python
model = ModelXbrl.load("instance.xml")

# Find all facts for a concept
revenue_facts = model.facts.filter(
    conceptName="idx:Revenue"
)

for fact in revenue_facts:
    print(fact.value, fact.context.period, fact.unit)
```

### Get Facts by Context

```python
# Filter by period
instant_contexts = [
    ctx for ctx in model.contexts.values()
    if not ctx.isForever and not ctx.isStartEnd
]

for ctx in instant_contexts:
    print(f"Period: {ctx.period}")
```

### Get Dimensional Facts

```python
# Get dimension values
for fact in model.facts:
    dims = fact.context.segment.dimensionValues if fact.context.segment else {}
    for dim, val in dims.items():
        print(f"Dimension {dim}: {val}")
```

---

## Export

### Export to CSV/JSON

```python
# Export facts as CSV
from arelle import ModelXbrl

model = ModelXbrl.load("instance.xml")
model.saveFactTable("facts.csv")

# Export to JSON (OIM)
model.save("output.oim.json", format="json")
```

### Export to SQLite (OIM)

```python
from arelle import ModelXbrl

model = ModelXbrl.load("instance.xml")
model.save("output.xbrl.sqlite", format="SQL")
```

---

## Integration with Odoo

### Pattern: Load Odoo Data → Generate XBRL

```python
from arelle import ModelXbrl
from arelle.ModelValue import qname

# Map Odoo account → XBRL concept
IDX_CONCEPT_MAP = {
    "1.1.1.01": "idx:CurrentAssets",
    "3.1.1.01": "idx:Equity",
}

def create_instance_from_odoo(odoo_data, taxonomy_path):
    model = ModelXbrl.load(taxonomy_path)

    for odoo_account, balance in odoo_data.items():
        if odoo_account in IDX_CONCEPT_MAP:
            concept = IDX_CONCEPT_MAP[odoo_account]
            # Create fact
            model.appendFact(concept, {
                "value": balance,
                "context": "ctx-current-period",
                "unit": "iso4217:IDR",
            })

    model.save("output/instance.xml")
    return model
```

### Pattern: Pre-validate Before Submission

```python
def validate_for_idx(instance_path, taxonomy_path):
    model = ModelXbrl.load(instance_path)

    # Run IDX formula assertions
    model.validate(dValidators=[
        "http://www.xbrl.org/2008/validation",
    ])

    errors = list(model.errors)
    model.close()

    return {
        "valid": len(errors) == 0,
        "errors": errors
    }
```

---

## Advanced: Custom Plugin Integration

```python
from arelle.plugin.validation import Validation

class IDXValidator(Validation):
    name = "idx-validator"

    def __init__(self, modelXbrl):
        self.modelXbrl = modelXbrl
        self.errors = []

    def run(self):
        # Custom validation logic
        for fact in self.modelXbrl.facts:
            if fact.value < 0:
                self.errors.append(f"Negative value: {fact}")
        return len(self.errors) == 0
```

---

## CLI Equivalent

Every Python API call has a CLI equivalent:

```bash
# Load and validate
arelleCmdLine --file instance.xml --validate

# Export to CSV
arelleCmdLine --file instance.xml --factTable facts.csv

# Run ESEF validation
arelleCmdLine --file instance.xml --plugin ESEF --validate

# Load taxonomy and list concepts
arelleCmdLine --file taxonomy.zip --labels
```

---

## Related

- [[Arelle]] — Entity page
- [[Odoo-XBRL-Integration]] — Integration architecture
- [[Formula-Asersi-XBRL]] — Formula validation
- [[Inline-XBRL]] — iXBRL processing
- [[XBRL-Parsers-Tools]] — Ecosystem overview

## Sources

- [Arelle Python API](https://arelle.readthedocs.io/en/latest/python_api/python_api.html)
- [Arelle GitHub](https://github.com/Arelle/Arelle)
