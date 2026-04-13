---
title: Arelle CLI Workflows
date: 2026-04-12
tags: [arelle, xbrl, cli, command-line, workflow, automation]
sources: [xbrl-international-web]
links: [[Arelle]], [[Arelle-Python-API-Tutorial]], [[Formula-Asersi-XBRL]], [[Odoo-XBRL-Integration]]
---

# Arelle CLI Workflows

**Summary:** Arelle command-line interface (`arelleCmdLine`) mendukung workflow automation untuk XBRL validation, transformation, dan export tanpa perlu menulis Python code. Ideal untuk CI/CD pipelines, batch processing, dan shell scripts.

## Installation

```bash
pip install arelle
```

Verify installation:
```bash
arelleCmdLine --version
```

---

## Core Commands

### Load and Validate

```bash
# Basic validation
arelleCmdLine --file instance.xml --validate

# Validate against specific taxonomy
arelleCmdLine --file instance.xml --taxonomy idx-taxonomy-2020.zip --validate

# With verbose output
arelleCmdLine --file instance.xml --validate --showInfo
```

### Load Taxonomy Only

```bash
# List entry points
arelleCmdLine --file taxonomy.zip --preplements --show

# Show labels
arelleCmdLine --file taxonomy.zip --labels --labelLang id

# List concepts
arelleCmdLine --file taxonomy.zip --labelConcepts
```

---

## Validation Modes

### XBRL 2.1 Validation

```bash
arelleCmdLine --file instance.xml --validate
```

### Formula Validation

```bash
arelleCmdLine \
  --file instance.xml \
  --validate \
  --formula --formulaParam1=value1
```

### ESEF Validation (EU)

```bash
arelleCmdLine \
  --file annual-report.xhtml \
  --plugin ESEF \
  --validate
```

### SEC/EDGAR Validation

```bash
arelleCmdLine \
  --file instance.xml \
  --plugin SEC \
  --validate
```

### EDINET Validation (Japan)

```bash
arelleCmdLine \
  --file instance.xml \
  --plugin EDINET \
  --validate
```

### IDX Taxonomy Validation

```bash
# Load IDX Taxonomy 2020
arelleCmdLine \
  --file instance.xml \
  --taxonomy idx-taxonomy-2020.zip \
  --validate \
  --formula \
  --formulaAsserTable
```

---

## Export Formats

### Fact Table Export

```bash
# Export to CSV
arelleCmdLine \
  --file instance.xml \
  --factTable facts.csv

# Export with dimensions
arelleCmdLine \
  --file instance.xml \
  --factTable facts.csv \
  --dimensions
```

### OIM Export

```bash
# Export as JSON (OIM)
arelleCmdLine \
  --file instance.xml \
  --outputFormat JSON \
  --saveOutput instance.oim.json

# Export as CSV (OIM)
arelleCmdLine \
  --file instance.xml \
  --outputFormat CSV \
  --saveOutput instance.oim.csv
```

### SQLite Database

```bash
# Save to SQLite
arelleCmdLine \
  --file instance.xml \
  --saveOutput instance.db \
  --outputFormat SQLite
```

---

## Versioning Report

```bash
# Compare two taxonomy versions
arelleCmdLine \
  --file taxonomy-2020.zip \
  --compare taxonomy-2014.zip \
  --output versioning-report.xml

# HTML output
arelleCmdLine \
  --file taxonomy-2020.zip \
  --compare taxonomy-2014.zip \
  --output versioning-report.html
```

---

## Plugin Management

### List Installed Plugins

```bash
arelleCmdLine --listPlugins
```

### Custom Plugin Path

```bash
# From local directory
arelleCmdLine \
  --plugin /path/to/my/plugin \
  --file instance.xml

# Multiple plugins
arelleCmdLine \
  --plugin "ESEF|validate" \
  --plugin "/path/to/idx-plugin" \
  --file instance.xml
```

---

## Batch Processing

### Multiple Files

```bash
# Process directory
arelleCmdLine \
  --file "filings/*/*.xml" \
  --validate

# Multiple specific files
arelleCmdLine \
  --file "instance1.xml+instance2.xml+instance3.xml" \
  --validate
```

### Using xargs

```bash
find ./filings -name "*.xml" | xargs -I {} \
  arelleCmdLine --file {} --validate
```

### Using find + arelle

```bash
# Validate all in directory
for f in ./filings/*.xml; do
  arelleCmdLine --file "$f" --validate --output "$f.report"
done
```

---

## CI/CD Integration

### GitHub Actions

```yaml
- name: Validate XBRL Filings
  run: |
    pip install arelle
    arelleCmdLine \
      --file "filings/${{ github.event.number }}/*.xml" \
      --plugin "ESEF|validate" \
      --output report.xml
  env:
    ARELLE_HOME: /tmp/arelle
```

### GitLab CI

```yaml
validate:xbrl:
  image: python:3.11
  script:
    - pip install arelle
    - arelleCmdLine --file instance.xml --validate
  artifacts:
    reports:
      junit: report.xml
```

### Docker

```dockerfile
FROM python:3.11
RUN pip install arelle
COPY entrypoint.sh /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```

```bash
#!/bin/bash
# entrypoint.sh
arelleCmdLine --file "$1" --validate --output report.xml
```

---

## Automation Scripts

### Python Wrapper Script

```python
#!/usr/bin/env python3
"""Validate XBRL instances with Arelle CLI."""
import subprocess
import sys
import os

def validate_file(filepath, taxonomy=None, plugin=None):
    cmd = ["arelleCmdLine", "--file", filepath, "--validate"]

    if taxonomy:
        cmd.extend(["--taxonomy", taxonomy])

    if plugin:
        cmd.extend(["--plugin", plugin])

    result = subprocess.run(cmd, capture_output=True, text=True)
    return result.returncode == 0, result.stdout, result.stderr

if __name__ == "__main__":
    filepath = sys.argv[1]
    success, stdout, stderr = validate_file(
        filepath,
        taxonomy="idx-taxonomy-2020.zip",
        plugin="IDX"
    )
    print(stdout or stderr)
    sys.exit(0 if success else 1)
```

### Shell Aliases

```bash
# ~/.bashrc or ~/.zshrc
alias arelle-validate='arelleCmdLine --file'
alias arelle-esef='arelleCmdLine --plugin ESEF --validate'
alias arelle-idx='arelleCmdLine --taxonomy ~/taxonomies/idx-2020.zip --validate'
```

---

## Output Options

### Quiet Mode

```bash
arelleCmdLine --file instance.xml --validate --quiet
```

### Log to File

```bash
arelleCmdLine --file instance.xml --validate --logFile validation.log
```

### JSON Results

```bash
arelleCmdLine \
  --file instance.xml \
  --report json \
  --output result.json
```

---

## Common Workflows

### Full IDX Filing Validation

```bash
arelleCmdLine \
  --file PT-Test-Tbk-2012-Instance-Document.xml \
  --taxonomy idx-taxonomy-2020.zip \
  --plugin "validate" \
  --formula \
  --formulaAsserTable \
  --output validation-report.xml
```

### Export for Data Analysis

```bash
arelleCmdLine \
  --file instance.xml \
  --factTable analysis/facts.csv \
  --dimensions \
  --labelLang en
```

### Taxonomy Comparison

```bash
arelleCmdLine \
  --file idx-taxonomy-2020.zip \
  --compare idx-taxonomy-2014.zip \
  --output versioning/v2020-vs-v2014.html
```

---

## Related

- [[Arelle]] — Entity page
- [[Arelle-Python-API-Tutorial]] — Programmatic API
- [[Arelle-Plugin-Development]] — Custom plugins
- [[Formula-Asersi-XBRL]] — IDX formula assertions
- [[Odoo-XBRL-Integration]] — Integration with Odoo

## Sources

- [Arelle Command Line](https://arelle.readthedocs.io/en/latest/command_line.html)
- [Arelle GitHub](https://github.com/Arelle/Arelle)
