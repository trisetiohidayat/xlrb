---
title: Arelle CLI Quick Reference — XBRL Validation and Conversion
date: 2026-04-13
tags: [arelle, CLI, command-line, reference, xbrl, validation, cheat-sheet]
sources: [xbrl-international-web]
links: [[Arelle]], [[Arelle-CLI-Workflows]], [[Arelle-Python-API-Tutorial]], [[Arelle-Database-Integration]], [[Formula-Asersi-XBRL]], [[Inline-XBRL]], [[XBRL-IDXnet-Submission]]
---

# Arelle CLI Quick Reference — XBRL Validation and Conversion

**Summary:** Complete Arelle command-line reference covering all common workflows for XBRL validation, conversion, extraction, and batch processing. Organized by use case with exact commands, flags, and output examples.

---

## Installation & Setup

```bash
# Install via pip
pip install arelle

# Install latest dev version
pip install git+https://github.com/Arelle/Arelle.git

# Verify installation
arelleCmdLine --version

# Docker usage
docker pull arelle/arelle
alias arelle='docker run --rm -v "$PWD:/tmp/work" arelle/arelle'
```

---

## Quick Start — Common Commands

```bash
# Validate an XBRL instance
arelleCmdLine --file instance.xbrl --validate

# Validate with taxonomy
arelleCmdLine --file instance.xbrl --taxonomy taxonomy.xsd --validate

# Export to JSON (OIM)
arelleCmdLine --file instance.xbrl --exportToJSON output.json

# Convert XBRL to CSV
arelleCmdLine --file instance.xbrl --convertToCSV --output output/

# Show help
arelleCmdLine --help
arelleCmdLine --help-verbose
```

---

## Validation Commands

### Full Validation

```bash
# Complete XBRL 2.1 validation + formula
arelleCmdLine \
  --file PT-Test-Tbk-2012-Instance-Document.xml \
  --taxonomy idx-taxonomy-2020/idx-2020.xsd \
  --validate \
  --formula True

# Validate with all checks (XBRL 2.1 + Dimensions + Formula)
arelleCmdLine \
  --file filing.xbrl \
  --taxonomy taxonomy.zip \
  --validate \
  --formula True \
  --dimensions True

# Validate EDINET filing (Japanese taxonomy)
arelleCmdLine \
  --file edinet_filing.xbrl \
  --taxonomy https://www.fsa.go.jp/jigyouyou/kessan/t有価証言／
  --validate
```

### Formula/Assertion Validation

```bash
# Run formula validation only
arelleCmdLine \
  --file instance.xbrl \
  --taxonomy taxonomy.zip \
  --formula True \
  --noValidate

# Validate with custom formula linkbase
arelleCmdLine \
  --file instance.xbrl \
  --taxonomy taxonomy.zip \
  --formula True \
  --formulaFormula true \
  --formulaVars 10 \
  --formulaTimeout 300

# Validate ESEF (EU) inline XBRL
arelleCmdLine \
  --file esef_report.xhtml \
  --file 'https://example.com/esef-package.zip' \
  --plugins transforms/ESEF \
  --validate
```

### Validation Output Options

```bash
# Save validation log to file
arelleCmdLine \
  --file instance.xbrl \
  --validate \
  --logFile validation.log \
  --logLevel WARNING

# Show validation results as JSON
arelleCmdLine \
  --file instance.xbrl \
  --validate \
  --logToJson \
  --logFile validation.json

# Quiet mode (errors only)
arelleCmdLine \
  --file instance.xbrl \
  --validate \
  --logLevel ERROR
```

---

## Format Conversion

### Export to JSON (xBRL-JSON / OIM)

```bash
# Basic JSON export
arelleCmdLine \
  --file instance.xbrl \
  --exportToJSON \
  --output /tmp/converted/

# JSON with metadata
arelleCmdLine \
  --file instance.xbrl \
  --exportToJSON \
  --oimMetadataFacts \
  --output /tmp/converted/

# JSON-LD (RDF)
arelleCmdLine \
  --file instance.xbrl \
  --exportRDF \
  --output /tmp/converted/facts.rdf
```

### Export to CSV

```bash
# Convert to CSV (one file per concept)
arelleCmdLine \
  --file instance.xbrl \
  --convertToCSV \
  --output /tmp/csv_output/

# CSV with specific format
arelleCmdLine \
  --file instance.xbrl \
  --convertToCSV \
  --csvDelimiter ',' \
  --output /tmp/csv_output/

# List available output formats
arelleCmdLine --help | grep -i export
```

### Inline XBRL Conversion

```bash
# Convert plain XBRL to iXBRL (XHTML with embedded facts)
arelleCmdLine \
  --file instance.xbrl \
  --plugins transforms/IXBRL \
  --output /tmp/ixbrl_output/

# Extract iXBRL to plain XBRL
arelleCmdLine \
  --file report.xhtml \
  --plugins transforms/IXBRL \
  --ixdsExtract \
  --output /tmp/extracted/
```

---

## Database Export

### SQLite Export

```bash
# Export to SQLite
arelleCmdLine \
  --file instance.xbrl \
  --persistenceBackend SQLite \
  --fileDest /tmp/xbrl.db

# Open interactive shell
arelleCmdLine \
  --persistenceBackend SQLite \
  --sqliteDB /tmp/xbrl.db \
  --query "SELECT * FROM xbrl_fact"

# Export multiple filings to one DB
arelleCmdLine \
  --file filing1.xbrl \
  --persistenceBackend SQLite \
  --fileDest /tmp/xbrl_filings.db \
  --keepOpen

arelleCmdLine \
  --persistenceBackend SQLite \
  --sqliteDB /tmp/xbrl_filings.db \
  --file filing2.xbrl \
  --keepOpen
```

### PostgreSQL Export

```bash
# Export to PostgreSQL
arelleCmdLine \
  --file instance.xbrl \
  --persistenceBackend PostgreSQL \
  --pgHost localhost \
  --pgPort 5432 \
  --pgDatabase xbrl \
  --pgUser postgres \
  --pgPassword secret \
  --createDB

# Query PostgreSQL directly
arelleCmdLine \
  --persistenceBackend PostgreSQL \
  --pgHost localhost \
  --pgDatabase xbrl \
  --query "SELECT concept, value FROM xbrl_fact WHERE period_end > '2024-01-01'"
```

---

## Querying and Extraction

### Fact Extraction

```bash
# List all facts
arelleCmdLine \
  --file instance.xbrl \
  --facts

# Extract specific concept
arelleCmdLine \
  --file instance.xbrl \
  --facts \
  --concept Assets

# Extract with context filter
arelleCmdLine \
  --file instance.xbrl \
  --facts \
  --contextRef FY2024

# Show concept tree (taxonomy structure)
arelleCmdLine \
  --file taxonomy.zip \
  --showConcepts
```

### Python Plugin for Custom Queries

```python
"""
Custom Arelle CLI plugin for fact extraction
Save as: arelle/plugin/custom_extract.py
"""
from arelle import ModelXbrl, XbrlProcessing
from arelle.CntlrCmdLine import CntlrCmdLine

def customExtract(cntlr: CntlrCmdLine, options, files, *args, **kwargs):
    """Custom fact extraction command."""
    for file in files:
        model = ModelXbrl.load(file)

        facts_by_concept = {}
        for fact in model.facts:
            concept_name = fact.concept.name if fact.concept else 'unknown'
            if concept_name not in facts_by_concept:
                facts_by_concept[concept_name] = []
            facts_by_concept[concept_name].append({
                'value': fact.value,
                'context': fact.contextID,
                'unit': str(fact.unit) if fact.unit else None,
            })

        print(f"\n=== {model.modelDocument.uri} ===")
        for concept, facts in facts_by_concept.items():
            print(f"  {concept}: {len(facts)} facts")

        model.close()

# Register plugin entry point
def cntlrCmdLineFilingClass():
    return customExtract

__pluginInfo__ = {
    'name': 'Custom Extract',
    'version': '1.0',
    'description': 'Custom fact extraction plugin',
}
```

---

## Batch Processing

### Multiple Files

```bash
# Process all XBRL files in directory
arelleCmdLine \
  --file /path/to/filings/*.xbrl \
  --validate \
  --logFile batch_validation.log

# Process directory recursively
arelleCmdLine \
  --file /path/to/filings/ \
  --recursive \
  --validate \
  --logFile batch_validation.log

# Parallel processing (4 workers)
arelleCmdLine \
  --file /path/to/filings/ \
  --workers 4 \
  --validate \
  --formula True
```

### GitHub Actions Integration

```yaml
# .github/workflows/xbrl-validation.yml
name: XBRL Validation

on:
  push:
    paths:
      - 'filings/*.xbrl'
  pull_request:

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install Arelle
        run: pip install arelle

      - name: Download IDX Taxonomy
        run: |
          wget -q -O idx-taxonomy.zip \
            "https://www.idx.co.id/xbrl/idx-taxonomy-2020.zip"

      - name: Validate all XBRL files
        run: |
          find filings -name "*.xbrl" -print0 | while IFS= read -r f; do
            echo "Validating: $f"
            arelleCmdLine \
              --file "$f" \
              --taxonomy idx-taxonomy.zip \
              --validate \
              --formula True \
              --logFile "logs/$(basename $f).log"
          done

      - name: Upload logs
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: xbrl-validation-logs
          path: logs/
```

---

## Taxonomy Operations

### Taxonomy Comparison

```bash
# Compare two taxonomy versions (IDX 2014 vs 2020)
arelleCmdLine \
  --compareVersions \
  /taxonomies/idx-2014.zip \
  /taxonomies/idx-2020.zip \
  --output /tmp/version_report

# Show taxonomy statistics
arelleCmdLine \
  --file taxonomy.zip \
  --showTaxonomyStats
```

### Taxonomy Discovery

```bash
# Discover taxonomy entry points
arelleCmdLine \
  --discoverTaxonomy \
  https://www.idx.co.id/xbrl/idx-taxonomy-2020.zip

# List taxonomy roles
arelleCmdLine \
  --file taxonomy.zip \
  --listRoles

# List linkbase roles
arelleCmdLine \
  --file taxonomy.zip \
  --listLinkbaseRoles
```

---

## Web Server

```bash
# Start web server
arelleCmdLine --webserver port=8080

# With HTTPS
arelleCmdLine \
  --webserver port=8443 \
  --https \
  --authKey "secret-key"

# With CORS
arelleCmdLine \
  --webserver port=8080 \
  --cors "*"

# Docker web server
docker run -p 8080:8080 \
  -v /data/taxonomies:/opt/taxonomies \
  arelle/arelle \
  --webserver port=8080 \
  --preLoad /opt/taxonomies/idx-2020.zip
```

---

## Configuration Files

```ini
# arelle.conf — Global configuration
[general]
locale = en_US
internetConnectionPycurl = True
httpTimeout = 30
maxThreadPoolSize = 4

[validation]
validateXBRL = True
validateFormula = True
validateDimensions = True

[logging]
logFile = /var/log/arelle.log
logLevel = INFO

[database]
# SQLite default
persistenceBackend = SQLite
fileDest = /var/lib/arelle/xbrl.db

[cache]
# Taxonomy cache
cacheDir = /var/cache/arelle
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success (validation passed) |
| 1 | Validation errors found |
| 2 | File not found or cannot be opened |
| 3 | Command-line argument error |
| 4 | Taxonomy loading error |
| 5 | Formula timeout |
| 6 | Plugin error |
| 7 | Network/connection error |
| 99 | Internal error |

---

## Quick Reference Card

```
╔══════════════════════════════════════════════════════╗
║             ARELLE CLI QUICK REFERENCE               ║
╠══════════════════════════════════════════════════════╣
║ VALIDATE                                           ║
║ arelle --file X --taxonomy Y --validate --formula   ║
║                                                      ║
║ CONVERT TO JSON                                     ║
║ arelle --file X --exportToJSON --output /tmp/       ║
║                                                      ║
║ CONVERT TO CSV                                      ║
║ arelle --file X --convertToCSV --output /tmp/       ║
║                                                      ║
║ EXPORT TO DATABASE                                  ║
║ arelle --file X --persistenceBackend SQLite \       ║
║   --fileDest db.sqlite                              ║
║                                                      ║
║ BATCH VALIDATE                                      ║
║ arelle --file *.xbrl --validate --logFile log.txt  ║
║                                                      ║
║ EXPORT TO RDF                                       ║
║ arelle --file X --exportRDF --output out.rdf       ║
║                                                      ║
║ TAXONOMY COMPARE                                    ║
║ arelle --compareVersions tax1.zip tax2.zip         ║
║                                                      ║
║ WEB SERVER                                          ║
║ arelle --webserver port=8080 --cors "*"             ║
╚══════════════════════════════════════════════════════╝
```

---

## Related

- [[Arelle]] — Arelle platform overview
- [[Arelle-Python-API-Tutorial]] — Python API reference
- [[Arelle-CLI-Workflows]] — Detailed CLI workflow patterns
- [[Arelle-Database-Integration]] — Database export patterns
- [[Formula-Asersi-XBRL]] — Formula validation rules
- [[Inline-XBRL]] — iXBRL conversion workflow
- [[Arelle-Web-Service-API]] — REST API deployment

## Sources

- [Arelle Documentation](https://arelle.readthedocs.io/en/latest/)
- [Arelle GitHub](https://github.com/Arelle/Arelle)
