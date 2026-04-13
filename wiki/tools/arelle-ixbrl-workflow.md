---
title: Inline XBRL (iXBRL) Workflow
date: 2026-04-12
tags: [arelle, xbrl, ixbrl, inline, html, workflow, development]
sources: [xbrl-international-web]
links: [[Arelle]], [[Inline-XBRL]], [[Formula-Asersi-XBRL]], [[ESEF]], [[Arelle-Python-API-Tutorial]]
---

# Inline XBRL (iXBRL) Workflow

**Summary:** Inline XBRL (iXBRL) adalah format XBRL yang embedded dalam HTML — membuat dokumen readable oleh manusia dan machine secara bersamaan. EU (ESEF) mandatory menggunakan iXBRL. Arelle menyediakan plugin untuk processing dan validasi iXBRL.

## iXBRL vs Plain XBRL

| Aspect | Plain XBRL | Inline XBRL (iXBRL) |
|--------|-----------|-------------------|
| **Format** | Standalone XML | XBRL embedded in HTML |
| **Human readable** | No (XML) | Yes (renders in browser) |
| **Machine readable** | Yes | Yes |
| **Adoption** | IDX, EDINET | ESEF (EU mandatory), SEC |
| **Namespace** | `xbrli:` | `ixbrl:` elements in HTML |

---

## iXBRL Document Structure

### Basic iXBRL HTML

```html
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:ix="http://www.xbrl.org/2008/inlineXBRL"
      xmlns:xbrli="http://www.xbrl.org/2003/instance">

  <head>
    <title>Annual Report 2024</title>
    <ix:header>
      <ix:nonNumeric name="idx:EntityName">PT Test Tbk</ix:nonNumeric>
      <ix:nonNumeric name="idx:AccountingPeriodEndDate">2024-12-31</ix:nonNumeric>
    </ix:header>
  </head>

  <body>
    <ix:nonFraction name="idx:Revenue" contextRef="current" unitRef="IDR"
                    scale="6" decimals="-3">1,234,567</ix:nonFraction>

    <ix:nonNumeric name="idx:RevenueExplanation" contextRef="current">
      Revenue increased by 15% due to market expansion.
    </ix:nonNumeric>
  </body>

</html>
```

### Key iXBRL Elements

| Element | Purpose |
|---------|---------|
| `ix:nonNumeric` | Text facts (labels, explanations) |
| `ix:nonFraction` | Numeric facts |
| `ix:fraction` | Fraction facts |
| `ix:header` | Document Entity Information (DEI) |
| `ix:tuple` | Repeating data structures |

---

## Arelle iXBRL Processing

### Parse iXBRL Document

```python
from arelle import ModelXbrl

# Load iXBRL document
model = ModelXbrl.load("annual-report.xhtml")

# Facts are extracted automatically
for fact in model.facts:
    print(f"{fact.concept.name}: {fact.value}")

model.close()
```

### Extract Facts

```python
# Get all numeric facts
numeric_facts = [
    f for f in model.facts
    if hasattr(f, 'value') and f.value is not None
]

# Get all text facts
text_facts = [
    f for f in model.facts
    if hasattr(f, 'text') and f.text
]
```

### Convert to Plain XBRL

```bash
# Using Arelle CLI
arelleCmdLine \
  --file annual-report.xhtml \
  --ixbrl \
  --output extracted-instance.xml
```

### Generate iXBRL from Plain XBRL

```python
from arelle import ModelXbrl
from arelle.ixbrl import iXBRL

# Load plain XBRL
model = ModelXbrl.load("instance.xml")

# Generate iXBRL
iXBRL.convertToiXBRL(
    model,
    output="annual-report.xhtml",
    style="inline-xbrl.css"
)

model.close()
```

---

## ESEF iXBRL Validation

EU mandatory iXBRL (ESEF) requires strict validation:

### Validation Plugin

```bash
arelleCmdLine \
  --file annual-report.xhtml \
  --plugin ESEF \
  --validate
```

### Validation Checks

| Check | Description |
|-------|-------------|
| **Well-formed HTML** | Valid XHTML structure |
| **ix: elements** | All XBRL facts in ix: namespace |
| **DEI completeness** | All required DEI fields present |
| **Taxonomy conformance** | Tags match IFRS taxonomy |
| **Unit validity** | Units are defined |
| **Scale/precision** | Scale and decimals consistent |

### ESEF-specific Rules

```python
from arelle.Esefrules import setup

def validate_esef(xhtml_path):
    from arelle import CntlrCmdLine

    controller = CntlrCmdLine()
    result = controller.run([
        "--file", xhtml_path,
        "--plugin", "ESEF|validate",
        "--esefRulesMode", "all",  # strict
    ])

    return result == 0
```

---

## Generation Workflow

### Create iXBRL from Odoo Data

```python
from arelle import ModelXbrl
from arelle.ixbrl import iXBRLBuilder

def generate_ixbrl_from_odoo(odoo_filings, entity_info):
    """Generate iXBRL report from Odoo accounting data."""

    builder = iXBRLBuilder()

    # Set DEI fields
    builder.setDEI({
        'EntityName': entity_info['name'],
        'EntityCentralIndexKey': entity_info['ticker'],
        'DocumentType': 'AnnualReport',
        'AccountingPeriodEndDate': entity_info['period_end'],
        'CurrencyCode': 'IDR',
    })

    # Add facts from Odoo
    for account, concept, value in odoo_filings:
        builder.addFact(concept, {
            'value': value,
            'context': 'current_period',
            'unit': 'IDR',
            'scale': 6,
        })

    # Generate iXBRL HTML
    html = builder.build(
        template='ixbrl_template.html',
        title=f"{entity_info['name']} Annual Report"
    )

    return html
```

### iXBRL Template

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:ix="http://www.xbrl.org/2008/inlineXBRL"
      xmlns:xbrli="http://www.xbrl.org/2003/instance">
<head>
  <title>${title}</title>
  <link rel="stylesheet" href="report.css"/>
</head>
<body>
  <header>
    <h1>${entity_name}</h1>
    <p>Annual Report ${period}</p>
  </header>

  <section id="balance-sheet">
    <h2>Balance Sheet</h2>
    <table>
      <tr>
        <td>Total Assets</td>
        <td>
          <ix:nonFraction
            name="idx:Assets"
            contextRef="current"
            unitRef="IDR"
            scale="6"
            decimals="-3">${assets}</ix:nonFraction>
        </td>
      </tr>
      <!-- more rows -->
    </table>
  </section>

  <ix:header>
    <ix:nonNumeric name="idx:EntityName">${entity_name}</ix:nonNumeric>
  </ix:header>
</body>
</html>
```

---

## iXBRL Viewer

### SEC IX Viewer

US SEC menyediakan web viewer untuk iXBRL:
- [SEC IX Viewer](https://www.sec.gov/ixviewer/)
- Supports SEC and EDGAR filings
- Shows XBRL tags overlaid on HTML

### Arelle GUI

```bash
# Launch Arelle GUI
arelleGUI &
```

GUI dapat:
- View iXBRL documents
- Highlight tagged elements
- Export facts
- Run validation

---

## Quality Checks

### Checklist Before Filing

```
□ All required DEI fields present
□ Each numeric fact has unitRef
□ Scale and decimals consistent
□ No duplicate facts
□ All contexts defined
□ All units defined
□ No orphaned facts (no concept reference)
□ Dimension values match taxonomy
□ iXBRL namespace correct
□ Valid XHTML structure
□ All ix: elements closed
```

### Automated Check Script

```python
from arelle import ModelXbrl

def ixbrl_quality_check(xhtml_path):
    model = ModelXbrl.load(xhtml_path)

    issues = []

    # Check for missing units
    for fact in model.facts:
        if hasattr(fact, 'unit') and fact.unit is None:
            issues.append(f"Missing unit: {fact.concept.name}")

    # Check for orphaned facts
    for fact in model.facts:
        if fact.concept is None:
            issues.append(f"Orphaned fact: {fact.id}")

    # Check scale consistency
    scales = set()
    for fact in model.facts:
        if hasattr(fact, 'scale'):
            scales.add(fact.scale)

    if len(scales) > 2:  # Allow IDR + USD mix
        issues.append(f"Inconsistent scales: {scales}")

    model.close()
    return issues
```

---

## Related

- [[Inline-XBRL]] — Concept page (spec details)
- [[ESEF]] — EU mandatory iXBRL
- [[Arelle]] — Processing tool
- [[Formula-Asersi-XBRL]] — Validation
- [[Odoo-XBRL-Integration]] — Odoo integration

## Sources

- [iXBRL Specification](https://www.xbrl.org/spec/inline-xbrl-part-one-specification-REC-2008-12-31.htm)
- [Arelle iXBRL](https://arelle.readthedocs.io/en/latest/)
- [ESEF Reference](https://www.esma.europa.eu/)
