---
title: XBRL Quick Reference — Command Cheat Sheet & Common Tasks
date: 2026-04-12
tags: [xbrl, quick-reference, cheat-sheet, arelle, cli, development, command]
sources: [xbrl-international-web]
links: [[Arelle]], [[Arelle-CLI-Workflows]], [[XBRL-Pipeline-End-to-End]], [[Formula-Asersi-XBRL], [Inline-XBRL]]
---

# XBRL Quick Reference — Command Cheat Sheet & Common Tasks

**Summary:** Kumpulan command dan code snippets untuk common XBRL tasks — validasi, export, conversion, dan debugging. Ini adalah desk reference untuk developer yang sudah familiar dengan XBRL basics. Semua command tested dengan Arelle CLI dan Python API.

---

## Arelle CLI Quick Reference

### Installation

```bash
# Via pip
pip install arelle

# Via conda
conda install -c conda-forge arelle

# Development version
pip install git+https://github.com/Arelle/Arelle.git

# Docker (headless)
docker pull arelle/arelle
docker run --rm arelle/arelle --version
```

### Basic Validation

```bash
# Validate XBRL instance against taxonomy
arelleCmdLine --file instance.xml --taxonomy taxonomy.zip --validate

# Validate with formula assertions
arelleCmdLine --file instance.xml --taxonomy taxonomy.zip --validate --formula

# Validate and show all assertion results
arelleCmdLine --file instance.xml --taxonomy taxonomy.zip --validate --formula --formulaAsserTable

# Validate with dimensions support
arelleCmdLine --file instance.xml --taxonomy taxonomy.zip --validate --Dimensions

# Verbose output with error details
arelleCmdLine --file instance.xml --taxonomy taxonomy.zip --validate --verbose --logFile output.log
```

### Taxonomy Inspection

```bash
# List all concepts in taxonomy
arelleCmdLine --taxonomy taxonomy.zip --showConcepts

# List all linkbases
arelleCmdLine --taxonomy taxonomy.zip --showLinkbases

# Show calculation relationships
arelleCmdLine --taxonomy taxonomy.zip --calcRelationshipSet

# Show label for a concept
arelleCmdLine --taxonomy taxonomy.zip --conceptLabel "idx:Assets"

# List entry point schemas
arelleCmdLine --taxonomy taxonomy.zip --entrypoint --show
```

### Instance Document Operations

```bash
# Parse instance without validation
arelleCmdLine --file instance.xml --noValidate

# Extract facts to JSON
arelleCmdLine --file instance.xml --factsJSON --output facts.json

# Extract facts to CSV
arelleCmdLine --file instance.xml --factsCSV --output facts.csv

# Extract dimensions
arelleCmdLine --file instance.xml --Dimensions --output dims.json

# Show entity and periods
arelleCmdLine --file instance.xml --info --showEntityInfo
```

### Conformance Suite Testing

```bash
# Run full conformance suite
arelleCmdLine --testsuite conformance-suite.zip --testcasePatterns "*" --validate

# Run specific test cases
arelleCmdLine --testsuite conformance-suite.zip --testcasePatterns "xbrl21-conf-*"

# Run formula conformance suite
arelleCmdLine --testsuite formula-conformance.zip --formula --validate

# Generate conformance report
arelleCmdLine --testsuite conformance-suite.zip --validate --output conformance-report.xml
```

### Export Formats

```bash
# Export to CSV
arelleCmdLine --file instance.xml --taxonomy taxonomy.zip --exportCsv output.csv

# Export to JSON (OIM)
arelleCmdLine --file instance.xml --exportJson output.json

# Export to SQLite
arelleCmdLine --file instance.xml --exportSqlite output.db

# Export facts as JSON for AI/ML
arelleCmdLine --file instance.xml --OIMjson --output facts.json

# Export to RDF
arelleCmdLine --file instance.xml --exportRdf output.rdf
```

### Inline XBRL (iXBRL)

```bash
# Validate iXBRL document
arelleCmdLine --file ixbrl-instance.htm --ixbrl --validate

# Extract iXBRL facts
arelleCmdLine --file ixbrl-instance.htm --ixbrl --extract --output facts.json

# Convert iXBRL to plain XBRL
arelleCmdLine --file ixbrl-instance.htm --ixbrl --convert --output plain-instance.xml
```

### Batch Processing

```bash
# Process all files in directory
for f in instances/*.xml; do
    echo "Processing: $f"
    arelleCmdLine --file "$f" --taxonomy taxonomy.zip --validate --logFile "logs/$(basename $f .xml).log"
done

# Parallel processing with GNU parallel
parallel arelleCmdLine --file {} --taxonomy taxonomy.zip --validate ::: instances/*.xml

# Process with timeout (5 min per file)
find instances -name "*.xml" -exec timeout 300 arelleCmdLine --file {} --taxonomy taxonomy.zip --validate \;
```

---

## Arelle Python API Quick Reference

### Load and Validate

```python
from arelle import ModelXbrl

# Basic load
model = ModelXbrl.load("instance.xml", taxonomy="taxonomy.zip")

# Load with validation
model = ModelXbrl.load("instance.xml", taxonomy="taxonomy.zip", validate=True)

# Load with formula
model = ModelXbrl.load("instance.xml", taxonomy="taxonomy.zip", validate=True, formula=True)

# Load specific linkbase types
model = ModelXbrl.load(
    "instance.xml",
    taxonomy="taxonomy.zip",
    arcroleFilters=[
        "http://www.xbrl.org/2003/arcrole/concept-calculation",
        "http://www.xbrl.org/2003/arcrole/concept-label",
    ]
)

# Get errors
errors = list(model.errors)
model.close()
```

### Query Facts

```python
from arelle import ModelXbrl

model = ModelXbrl.load("instance.xml", taxonomy="taxonomy.zip")

# All facts
all_facts = list(model.facts)

# Facts by concept name
revenue_facts = list(model.factsByQname.get("idx:Revenue", []))

# Facts with specific context
instant_ctx = model.contexts.get("ctx_instant_2024")
instant_facts = [f for f in model.facts if f.context == instant_ctx]

# Facts with unit
currency_facts = [f for f in model.facts if f.unit and "IDR" in str(f.unit)]

# Non-zero facts only
non_zero = [f for f in model.facts if f.value and float(f.value) != 0]

model.close()
```

### Extract Entity Info

```python
from arelle import ModelXbrl

def get_entity_info(model: ModelXbrl) -> dict:
    """Extract entity information from DEI facts."""
    dei_map = {
        'EntityCentralIndexKey': 'cik',
        'EntityRegistrantName': 'name',
        'AccountingPeriodEndDate': 'period_end',
        'DocumentType': 'form',
        'AmendmentFlag': 'amendment',
    }

    info = {}
    for fact in model.facts:
        if not fact.concept:
            continue
        name = fact.concept.name
        for dei_key, info_key in dei_map.items():
            if dei_key in name:
                info[info_key] = fact.value

    return info

model = ModelXbrl.load("instance.xml")
entity = get_entity_info(model)
print(entity)
model.close()
```

### Create XBRL Instance

```python
from arelle import ModelXbrl
from arelle.ModelInstanceObject import ModelUnit
from arelle.ModelContextObject import ModelContext
from datetime import date

model = ModelXbrl.new()

# Create context (instant)
ctx = model.createContext(
    entityId="BB-CA",
    scheme="https://idx.co.id",
    periodType="instant",
    instant=date(2024, 12, 31),
)

# Create context (duration)
ctx_duration = model.createContext(
    entityId="BB-CA",
    scheme="https://idx.co.id",
    periodType="duration",
    startDate=date(2024, 1, 1),
    endDate=date(2024, 12, 31),
)

# Create unit (currency)
unit = model.createUnit(measure="iso4217:IDR")

# Create unit (divide - scaled)
unit_scaled = model.createUnit(
    measure="iso4217:IDR",
    divide="iso4217:XXX"  # IDR in millions
)

# Create fact
fact = model.createFact(
    "idx:Revenue",
    contextID=ctx_duration.id,
    unitRef=unit_scaled.id,
    value=12500000000,
    decimals=-3,
)

# Save
model.save("output.xml")
model.close()
```

### Export to OIM JSON

```python
from arelle import ModelXbrl

model = ModelXbrl.load("instance.xml", taxonomy="taxonomy.zip")

# Export to xBRL-JSON (OIM)
model.exportOIM(outputfile="output.json", outputType="JSON")

# Export to CSV
model.exportOIM(outputfile="output.csv", outputType="CSV")

# Export to SQLite
model.exportOIM(outputfile="output.db", outputType="SMDL")

model.close()
```

### Formula Validation

```python
from arelle import ModelXbrl

model = ModelXbrl.load(
    "instance.xml",
    taxonomy="taxonomy.zip",
    validate=True,
    formula=True,
    arcroleFilters=[
        "http://www.xbrl.org/2003/arcrole/formula",
        "http://www.xbrl.org/2004/formula一致性asr",
        "http://www.xbrl.org/2004/formula存在性asr",
        "http://www.xbrl.org/2004/formula値asr",
    ]
)

# Parse assertion results
assertions = []
for assertion in getattr(model, 'modelAssertions', []) or []:
    assertions.append({
        'id': assertion.id,
        'label': getattr(assertion, 'label', str(assertion.id)),
        'status': getattr(assertion, 'status', 'UNKNOWN'),
        'severity': getattr(assertion, 'severity', 'error'),
    })

# Separate passed/failed
passed = [a for a in assertions if a['status'] == 'PASS']
failed = [a for a in assertions if a['status'] == 'FAIL']

print(f"Passed: {len(passed)}, Failed: {len(failed)}")
for f in failed:
    print(f"  FAILED: {f['label']}")

model.close()
```

---

## Common IDX Tasks

### IDX Taxonomy Loading

```python
# Load IDX Taxonomy 2020
from arelle import ModelXbrl

taxonomy_url = "https://www.idx.co.id/media/0/0/0/4/6/5/7/idx-taxonomy-2020.zip"
# or local path if downloaded

model = ModelXbrl.load("idx-taxonomy-2020.zip")

# List entry points
for concept_name, concept in list(model.concepts.items())[:10]:
    print(f"  {concept_name}: {concept.type}")

model.close()
```

### IDX Instance Validation

```bash
# Full IDX validation with formula asersi
arelleCmdLine \
  --file BBCA-2024-annual-report.xml \
  --taxonomy idx-taxonomy-2020.zip \
  --validate \
  --formula \
  --formulaAsserTable \
  --output validation-report.xml

# IDX pre-flight check (before submission)
arelleCmdLine \
  --file submission-ready.xml \
  --taxonomy idx-taxonomy-2020.zip \
  --validate \
  --formula \
  --logFile preflight.log

# Check for missing context/unit
arelleCmdLine \
  --file instance.xml \
  --validate \
  --logFile errors.log
```

### Extract IDX DEI Facts

```python
def extract_idx_dei(model: ModelXbrl) -> dict:
    """Extract DEI (Document and Entity Information) from IDX instance."""
    dei_concepts = [
        'idx:EntityCentralIndexKey',
        'idx:EntityRegistrantName',
        'idx:AccountingPeriodEndDate',
        'idx:DocumentType',
        'idx:AmendmentFlag',
        'idx:SubmissionType',
        'idx:RegionalExchangeCode',
    ]

    dei = {}
    for qname in dei_concepts:
        facts = list(model.factsByQname.get(qname, []))
        if facts:
            dei[qname.replace('idx:', '')] = facts[0].value

    return dei

model = ModelXbrl.load("idx-instance.xml")
dei = extract_idx_dei(model)
for key, value in dei.items():
    print(f"{key}: {value}")
model.close()
```

### Balance Sheet Cross-Check

```python
from arelle import ModelXbrl

def check_balance_sheet(model: ModelXbrl) -> dict:
    """Check balance sheet equation: Assets = Liabilities + Equity."""
    facts = {}
    for qname in ['idx:Assets', 'idx:Liabilities', 'idx:Equity']:
        flist = list(model.factsByQname.get(qname, []))
        if flist:
            facts[qname.replace('idx:', '')] = float(flist[0].value)

    if len(facts) == 3:
        assets = facts['Assets']
        liabilities = facts['Liabilities']
        equity = facts['Equity']
        balance = abs(assets - (liabilities + equity))
        balanced = balance < 1  # Allow for rounding
        return {
            'balanced': balanced,
            'assets': assets,
            'liabilities': liabilities,
            'equity': equity,
            'difference': balance,
        }
    return {'balanced': None, 'error': 'Missing facts'}

model = ModelXbrl.load("balance-sheet-instance.xml")
result = check_balance_sheet(model)
print(f"Balance Sheet Check: {'PASS' if result['balanced'] else 'FAIL'}")
print(f"  Assets: {result['assets']:,.0f}")
print(f"  Liabilities: {result['liabilities']:,.0f}")
print(f"  Equity: {result['equity']:,.0f}")
model.close()
```

---

## Debugging Commands

```bash
# Debug memory usage
arelleCmdLine --memoryUsage --file instance.xml

# Debug XPath expressions
arelleCmdLine --file instance.xml --taxonomy taxonomy.zip --formula --formulaParam:debug=true

# Trace missing concepts
arelleCmdLine --file instance.xml --validate 2>&1 | grep "not defined"

# Check taxonomy references
arelleCmdLine --file instance.xml --showTaxonomyRefs

# Debug context resolution
arelleCmdLine --file instance.xml --showContexts

# Debug unit resolution
arelleCmdLine --file instance.xml --showUnits

# Verbose plugin loading
arelleCmdLine --file instance.xml --verbose --logPluginLoad
```

---

## File Formats Reference

| Extension | Format | Content | Tool |
|-----------|--------|---------|------|
| `.xsd` | XML Schema | Taxonomy concept definitions | Taxonomy editor |
| `.xml` | XBRL Instance | Facts, contexts, units | Arelle |
| `.htm/.html` | iXBRL | Inline XBRL (HTML with ix: elements) | Browser |
| `.json` | xBRL-JSON | OIM JSON representation | Any JSON tool |
| `.csv` | xBRL-CSV | Tabular fact export | pandas |
| `.rdf` | RDF | Linked data export | RDF tools |
| `.db/.sqlite` | SQLite | Database export | SQL tools |
| `.zip` | Taxonomy Package | Complete taxonomy (entry point + modules) | IDX website |

---

## Related

- [[Arelle-CLI-Workflows]] — Detailed CLI automation workflows
- [[Arelle-Python-API-Tutorial]] — Full API reference
- [[Formula-Asersi-XBRL]] — IDX formula assertions
- [[XBRL-Pipeline-End-to-End]] — Complete pipeline
- [[XBRL-Conformance-Testing]] — Conformance testing
- [[Inline-XBRL]] — iXBRL validation

## Sources

- [Arelle Command Line](https://arelle.readthedocs.io/en/latest/)
- [Arelle Python API](https://arelle.readthedocs.io/en/latest/)
- [XBRL International](https://www.xbrl.org/)
