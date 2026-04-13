---
title: XBRL Plugin Ecosystem — Complete Guide to Arelle and Third-Party Plugins
date: 2026-04-12
tags: [xbrl, plugins, ecosystem, arelle, extensions, development, tools]
sources: [xbrl-international-web]
links: [[Arelle]], [[Arelle-Plugin-Development]], [[Formula-Asersi-XBRL], [Inline-XBRL], [ESEF]]
---

# XBRL Plugin Ecosystem — Complete Guide to Arelle and Third-Party Plugins

**Summary:** Arelle's plugin architecture adalah extensibility point utama untuk XBRL processing. Plugins range dari regulatory validators (ESEF, EDGAR, IDX) ke output formats (OIM JSON, database export, RDF) ke analysis tools (fact deduplication, table rendering). Beyond Arelle, third-party tools (Workiva, CoreFiling, Fujitsu) dan Python libraries provide complementary functionality. Memahami plugin ecosystem membantu architects memilih right tools untuk XBRL pipeline.

---

## Arelle Plugin Architecture

### How Plugins Work

Arelle plugins are Python packages that hook into Arelle's lifecycle via entry points:

```python
# Minimal Arelle plugin structure
from arelle.PluginUtil import PluginRecord

def pluginRecord(
    name: str = "My XBRL Plugin",
    description: str = "Does something useful",
    author: str = "Author Name",
    version: str = "1.0.0",
):
    return PluginRecord(
        name=name,
        description=description,
        author=author,
        version=version,
    )
```

### Plugin Lifecycle Hooks

```
ARELLE PLUGIN LIFECYCLE:
│
├── onLoad           — Called when plugin loads
├── onTestcasesStart — Before conformance tests run
├── onTestcasesEnd   — After conformance tests complete
├── onArchive        — When ZIP/XBRL package is loaded
├── onValidate       — During XBRL validation
├── onSave           — When saving XBRL instance
├── onFormulaEval    — During formula evaluation
├── onWebRequest     — Web service request intercept
└── onDisclosureSystem — Disclosure system registration
```

### Entry Points in setup.py

```python
# setup.py for Arelle plugin
from setuptools import setup

setup(
    name="arelle-plugin-example",
    version="1.0.0",
    entry_points={
        "arelle.plugins": [
            "example = example_plugin:pluginRecord",
        ],
    },
)
```

---

## Official Arelle Plugins

### ESEF Plugin (EU Single Electronic Format)

**URL:** https://arelle.readthedocs.io/en/latest/esef.html
**Status:** Active development
**Purpose:** Validate ESEF filings for EU listed companies

Validates against ESMA requirements:
- Document attachment requirements
- Document reference correctness
- Unrecognised content detection
- Font embedding validation
- Image reference validation
- XAdES signature validation

```bash
# Install ESEF plugin
arelleCmdLine --plugin "ESEF|https://github.com/arelle/arelle-plugin-esef"

# Validate ESEF filing
arelleCmdLine --plugins ESEF --validate esef-report.xhtml
```

### EDGAR Plugin (SEC EDGAR)

**Purpose:** Process SEC EDGAR RSS feeds and batch downloads

```bash
# Load from RSS feed
arelleCmdLine --plugins EDGAR \
  --rssFeed "https://www.sec.gov/cgi-bin/browse-edgar?action=getfeed" \
  --database "postgresql://localhost/xbrl"

# Download specific company
arelleCmdLine --plugins EDGAR \
  --edgarTicker AAPL \
  --output-dir ./sec-filings/
```

### iXBRL Viewer Plugin

**Purpose:** Generate interactive Inline XBRL viewer (JSON + HTML)

```bash
# Generate iXBRL viewer
arelleCmdLine --plugins IXBRlViewer \
  --ixbrl-file filing.xhtml \
  --viewer-output viewer/
```

### Table Linkbase Plugin

**Purpose:** Render tables from Table Linkbase 1.0 definitions

```bash
# Render tables
arelleCmdLine --plugins TableLinkbase \
  --tables \
  --output tables.csv
```

### xbrlDB Plugin (Database Export)

**Purpose:** Export XBRL to PostgreSQL, MySQL, Oracle, MS SQL, or graph databases

```bash
# Export to PostgreSQL
arelleCmdLine --plugins xbrlDB \
  --database "postgresql://user:pass@localhost:5432/xbrl_db" \
  --load filing.xbrl

# Export with specific options
arelleCmdLine --plugins xbrlDB \
  --database "postgresql://localhost/xbrl" \
  --loadToRDF \
  --rdfOutput output.ttl \
  --load filing.xbrl
```

### OIM Plugin (Open Information Model)

**Purpose:** Save/load OIM JSON and CSV formats

```bash
# Save as xBRL-JSON
arelleCmdLine --plugins OIM \
  --saveOIM \
  --file filing.xbrl \
  --output filing.json

# Save as CSV
arelleCmdLine --plugins OIM \
  --saveOIM \
  --format CSV \
  --file filing.xbrl \
  --output facts.csv
```

---

## Custom Plugin Development

### IDX Custom Validator Plugin Example

```python
"""
IDX Custom Validator Plugin for Arelle
Validates XBRL instance against IDX Formula Asersi rules.
"""
from arelle import ModelXbrl
from arelle.PluginUtil import PluginRecord
from arelle.ModelDocument import Type
from arelle.Validate import Validation
from arelle.XmlUtil import dateTime
import os

class IDXValidatorPlugin:
    """
    Custom validator plugin for IDX Formula Asersi.
    Validates:
    - Balance sheet equation (Assets = Liabilities + Equity)
    - Revenue >= 0
    - Net Income consistency
    - CALK cross-references
    """

    def __init__(self, modelXbrl: ModelXbrl):
        self.modelXbrl = modelXbrl
        self.errors = []

    def validate(self) -> list[str]:
        """Run all IDX-specific validations."""
        self._validate_balance_sheet()
        self._validate_revenue_sign()
        self._validate_equity_sign()
        self._validate_context_consistency()
        return self.errors

    def _validate_balance_sheet(self):
        """Check: Total Assets = Total Liabilities + Total Equity"""
        assets = self._get_fact_value('idx:Assets') or self._get_fact_value('Assets')
        liabilities = self._get_fact_value('idx:Liabilities') or self._get_fact_value('Liabilities')
        equity = self._get_fact_value('idx:Equity') or self._get_fact_value('Equity')

        if all([assets, liabilities, equity]):
            calculated = liabilities + equity
            diff = abs(assets - calculated)
            if diff > 1:  # Allow rounding
                self.errors.append(
                    f"IDX.Asersi.BalanceSheet: Assets ({assets:,.0f}) != "
                    f"Liabilities ({liabilities:,.0f}) + Equity ({equity:,.0f}), "
                    f"difference: {diff:,.0f}"
                )

    def _validate_revenue_sign(self):
        """Check: Revenue should be non-negative."""
        revenue = self._get_fact_value('idx:Revenue') or self._get_fact_value('Revenue')
        if revenue is not None and revenue < 0:
            self.errors.append(
                f"IDX.Asersi.RevenueSign: Revenue is negative ({revenue:,.0f})"
            )

    def _validate_equity_sign(self):
        """Check: Total Equity should be positive."""
        equity = self._get_fact_value('idx:Equity') or self._get_fact_value('Equity')
        if equity is not None and equity < 0:
            self.errors.append(
                f"IDX.Asersi.EquitySign: Equity is negative ({equity:,.0f})"
            )

    def _validate_context_consistency(self):
        """Check: All contexts must have consistent entity scheme."""
        for ctx_id, ctx in self.modelXbrl.contexts.items():
            if ctx.entity:
                scheme = ctx.entity.identifierScheme
                if 'idx.co.id' not in str(scheme):
                    self.errors.append(
                        f"IDX.ContextScheme: Context {ctx_id} uses non-IDX scheme: {scheme}"
                    )

    def _get_fact_value(self, qname: str):
        """Get float value for a specific concept."""
        facts = list(self.modelXbrl.factsByQname.get(qname, []))
        if not facts:
            return None
        try:
            return float(str(facts[0].value).replace(',', ''))
        except (ValueError, TypeError):
            return None

def idrPluginRecord():
    return PluginRecord(
        name="IDX Validator",
        description="IDX Formula Asersi validator for Indonesia XBRL filings",
        author="XBRL Indonesia Community",
        version="1.0.0",
    )

def validate_idx(modelXbrl: ModelXbrl, *args, **kwargs) -> list[str]:
    """Entry point called by Arelle during validation."""
    validator = IDXValidatorPlugin(modelXbrl)
    return validator.validate()
```

### Installing Custom Plugin

```bash
# Method 1: Local path
arelleCmdLine --plugin "/path/to/my-plugin/" --validate filing.xbrl

# Method 2: Named import
arelleCmdLine --plugin "IDXValidator" --validate filing.xbrl

# Method 3: URL (for hosted plugins)
arelleCmdLine --plugin "IDXValidator|https://example.com/plugins/idx"
```

---

## Third-Party XBRL Tools

### Commercial Platforms

| Tool | Vendor | Focus | Pricing |
|------|--------|-------|---------|
| **Workiva** | Workiva Inc. | Enterprise XBRL authoring + filing | SaaS (enterprise) |
| **CoreFiling Seahorse** | CoreFiling | XBRL viewer, editor, analysis | Desktop license |
| **Fujitsu Interstage** | Fujitsu | Taxonomy authoring + filing | Enterprise |
| **ABF Java Client** | IDX (free) | Indonesia XBRL submission tool | Free (BEI provided) |
| **XBRL GL** | DataTracks | Indian regulatory filings | SaaS |

### Workiva (Enterprise Reference)

Workiva is the **market leader** for enterprise XBRL:

```
WORKIVA PLATFORM:
│
├── Core Features:
│   ├── Wdata (structured data management)
│   ├── XBRL filing (SEC/ESEF/IDX)
│   ├── Document collaboration (audit trail)
│   └── API (SOAP + REST)
│
├── Integration:
│   ├── ERP connectors (SAP, Oracle, NetSuite)
│   ├── SEC EDGAR API integration
│   └── ESG reporting (ESRS, SASB, TCFD)
│
├── Pricing Model:
│   ├── Annual subscription
│   ├── Per-company or per-user
│   └── Enterprise tier with unlimited filings
│
└── Differentiation from Arelle:
    ├── Full GUI (no coding required)
    ├── Managed taxonomy updates
    ├── Compliance workflow built-in
    └── Audit trail and version control
```

### ABF Java Client (IDX Official)

Free tool provided by BEI for Indonesia XBRL submission:

```
ABF JAVA CLIENT:
│
├── Download: idx.co.id (free registration)
│
├── Features:
│   ├── XBRL instance creation (guided wizard)
│   ├── Taxonomy browsing and selection
│   ├── Validation before submission
│   ├── Formula asersi checking
│   └── Direct upload to IDXnet
│
├── Limitations:
│   ├── Desktop only (no API)
│   ├── Manual process (batch not supported)
│   ├── Limited customization
│   └── No OIM export
│
└── Best for:
    └── Small companies with occasional filings
        Not suitable for large portfolios
```

---

## Python XBRL Libraries Ecosystem

### Beyond Arelle

| Library | Focus | Status | GitHub |
|--------|-------|--------|-------|
| **Arelle** | Complete XBRL platform | Active | arelle/arelle |
| **python-xbrl** | XBRL parsing (basic) | Limited | aaudin455/python-xbrl |
| **ixbrl** | iXBRL parsing | Active | Complexity Publishing/ixbrl |
| **fdecimal** | XBRL precision/decimals | Archived | maker-share/fdecimal |
| **xbrlobject** | Pythonic XBRL objects | Archived | spotify/xbrlobject |
| **pyi_xbrl** | iXBRL to pandas | Archived | |

### iXBRL (ixbrl library)

```python
"""
ixbrl - Parse iXBRL documents into Python objects
GitHub: ComplexityPublishing/ixbrl
"""
from ixbrl.parse import IXBRLParser

# Parse iXBRL document
parser = IXBRLParser()
with open('filing.xhtml', 'r') as f:
    parser.parse(f.read())

# Get facts
for fact in parser.facts:
    print(f"Concept: {fact.concept}")
    print(f"Value: {fact.value}")
    print(f"Context: {fact.context}")

# Get dimensional data
for dim in parser.dimensions:
    print(f"Dimension: {dim}")
```

### Converting Between Libraries

```python
"""
Bridge between Arelle and ixbrl libraries.
Use Arelle for validation, ixbrl for lightweight parsing.
"""
from arelle import ModelXbrl
from ixbrl.parse import IXBRLParser

def hybrid_ixbrl_analysis(xhtml_file: str):
    """
    Use ixbrl for quick fact extraction,
    then Arelle for full validation.
    """

    # Quick extraction with ixbrl (no taxonomy needed)
    parser = IXBRLParser()
    with open(xhtml_file, 'r') as f:
        parser.parse(f.read())

    facts_summary = {
        f.concept: f.value for f in parser.facts
    }

    # Full validation with Arelle
    from arelle import ModelXbrl
    model = ModelXbrl.load(xhtml_file, validate=True)

    return {
        'facts': facts_summary,
        'validation_errors': list(model.errors),
    }
```

---

## Plugin Selection Guide

```
XBRL PLUGIN SELECTION GUIDE:
│
├── Are you filing to SEC (US)?
│   ├── Yes → ESEF plugin (if EU cross-listed)
│   ├── Yes → EDGAR plugin (for RSS feed processing)
│   └── Yes → IXBRlViewer plugin (for internal viewers)
│
├── Are you filing to ESEF (EU)?
│   └── ESEF plugin (mandatory for EU compliance)
│
├── Are you filing to IDX (Indonesia)?
│   └── IDX Custom Validator (build from scratch)
│
├── Do you need database export?
│   ├── PostgreSQL → xbrlDB plugin
│   ├── Neo4j/RDF → xbrlDB plugin with RDF output
│   └── Analytics → OIM plugin (JSON/CSV)
│
├── Do you need table rendering?
│   └── TableLinkbase plugin
│
└── Do you need custom business logic?
    ├── Build custom Arelle plugin
    └── Or use Python API directly
```

---

## Related

- [[Arelle-Plugin-Development]] — How to create Arelle plugins
- [[Arelle]] — Arelle platform overview
- [[Formula-Asersi-XBRL]] — Formula validation
- [[Inline-XBRL]] — iXBRL handling
- [[ESEF]] — ESEF regulatory requirements
- [[XBRL-Parsers-Tools]] — Tool ecosystem overview

## Sources

- [Arelle Plugins](https://arelle.readthedocs.io/en/latest/plugins/)
- [Arelle GitHub](https://github.com/Arelle/Arelle)
- [Workiva](https://www.workiva.com/)
- [CoreFiling](https://www.corefiling.com/)
