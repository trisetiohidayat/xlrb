---
title: XBRL Conformance Testing — Suites, Test-Driven Validation, CI/CD
date: 2026-04-12
tags: [xbrl, conformance, testing, ci-cd, tdd, validation, development]
sources: [xbrl-international-web]
links: [[XBRL]], [[Arelle], [Formula-Asersi-XBRL], [Arelle-Plugin-Development]]
---

# XBRL Conformance Testing — Suites, Test-Driven Validation, CI/CD

**Summary:** XBRL Conformance Testing adalah proses memvalidasi bahwa implementasi (parser, generator, validator) conform terhadap spesifikasi XBRL International. Ada standardized conformance test suites dari XBRL International, dan developer yang membangun XBRL tools harus memastikan conformance sebelum production deployment. Pendekatan TDD dengan conformance suites adalah best practice untuk XBRL development.

---

## XBRL Conformance Framework

### What is Conformance?

```
Conformance = Implementation meets specification requirements
              │
              ├── Does your parser handle all valid XBRL syntax?
              ├── Does your generator produce valid XBRL output?
              ├── Does your validator find all required errors?
              └── Does your system pass the official test suites?

XBRL International publishes conformance suites:
├── XBRL 2.1 Conformance Suite      → Core XBRL instance/taxonomy
├── Dimensions Conformance Suite      → XBRL Dimensions spec
├── Formula Conformance Suite        → XBRL Formula spec
├── Versioning Conformance Suite     → XBRL Versioning spec
└── Registry Conformance (EDINET/SEC/ESEF) → Jurisdiction-specific
```

---

## Official XBRL Conformance Suites

### XBRL 2.1 Conformance Suite

Tests for XBRL instance document validity:

| Test Category | Tests | What it Checks |
|-------------|-------|---------------|
| **Syntax** | 200+ | Valid XML, namespace, schema refs |
| **Linkbase** | 150+ | All 5 linkbase types valid |
| **Context** | 80+ | Entity, period, segment valid |
| **Unit** | 50+ | Currency, divide, pure measures |
| **Fact** | 300+ | Concept type, nil, precision, decimals |
| **arcrole** | 100+ | All arcroles properly used |
| **DRS** | 60+ | Document rrelationship set |

### Formula Conformance Suite

Tests for XBRL Formula evaluation:

```xml
<!-- Example conformance test case from Formula suite -->
<testcase name="consistency-assertion-sum-of"
           description="Assertion that sum of items equals total">
  <input>
    <instance>input-instance.xml</instance>
    <formulalinkbase>input-formula.xml</formulalinkbase>
  </input>
  <output>
    <assertionResults>
      <assertion id="asr-sum" status="pass">
        <message>All assertions satisfied</message>
      </assertion>
    </assertionResults>
  </output>
</testcase>
```

### Dimensions Conformance Suite

Tests for XBRL Dimensions (hypercubes, typed dimensions):

```
Dimensions test coverage:
├── explicitDimension       → Dimension as typed member
├── typedDimension          → Complex typed dimension values
├── hypercubeDimension      → Table definition via hypercube
├── domainMember           → Domain and member relationships
├── segmentScenario        → Context segment/scenario usage
└── defaultDimension       → Default member resolution
```

---

## Running Conformance Suites with Arelle

### Install Conformance Suite

```bash
# Download official conformance suites
# From XBRL International: https://www.xbrl.org/conformance/

# XBRL 2.1 conformance suite
wget https://www.xbrl.org/Conformance/2.1/xbrl21-conformance-suites.zip
unzip xbrl21-conformance-suites.zip -d conformance/

# Formula conformance suite
wget https://www.xbrl.org/Conformance/Formula/xbrl-formula-conformance-suites.zip
unzip xbrl-formula-conformance-suites.zip -d conformance/formula/

# ESEF conformance suite (ESMA)
wget https://www.esma.europa.eu/conformance/esef-conformance-suite.zip
```

### Run Full Conformance Suite

```bash
# Run XBRL 2.1 conformance suite
arelleCmdLine \
  --testsuite "/path/to/XBRL21-CONF-SUITE.zip" \
  --testcasePatterns "*" \
  --validate

# Run with verbose output
arelleCmdLine \
  --testsuite "/path/to/XBRL21-CONF-SUITE.zip" \
  --testcasePatterns "*" \
  --validate \
  --verbose \
  --logFile conformance-results.txt
```

### Run Specific Test Suite

```bash
# Only formula tests
arelleCmdLine \
  --testsuite "/path/to/formula-conformance-suite.zip" \
  --testcasePatterns "consistency-assertion-*" \
  --validate

# Only ESEF tests
arelleCmdLine \
  --plugin "ESEF|conformance" \
  --testsuite "/path/to/esef-conformance-suite.zip" \
  --validate
```

---

## Test-Driven XBRL Development

### Python Test Framework

```python
import pytest
from arelle import ModelXbrl
from pathlib import Path

# === UNIT TESTS ===

class TestXBRLInstance:
    """Unit tests for XBRL instance generation."""

    def test_context_creation(self):
        """Context with entity and instant period."""
        model = ModelXbrl.new()
        ctx = model.createContext(
            entityId="BBCA",
            scheme="https://idx.co.id",
            periodType="instant",
            instant="2024-12-31"
        )
        assert ctx.entityIdentifier == "BBCA"
        assert str(ctx.period.instant) == "2024-12-31"

    def test_unit_definition(self):
        """Currency unit for IDR."""
        model = ModelXbrl.new()
        unit = model.createUnit(
            measure="iso4217:IDR"
        )
        assert "IDR" in str(unit)

    def test_fact_with_context(self):
        """Fact correctly references context and unit."""
        model = ModelXbrl.new()
        model.createContext(entityId="BBCA", periodType="instant", instant="2024-12-31")
        model.createUnit(measure="iso4217:IDR")
        fact = model.createFact("idx:Revenue", value=1000000)
        assert fact.value == 1000000
        assert fact.contextID == "ctx_0"

    def test_dimensions_on_fact(self):
        """Fact correctly carries dimensional information."""
        model = ModelXbrl.new()
        ctx = model.createContext(
            entityId="BBCA",
            periodType="duration",
            startDate="2024-01-01",
            endDate="2024-12-31",
            dimensions={"idx:SegmentDimension": "idx:BankingSegment"}
        )
        assert "idx:SegmentDimension" in str(ctx.segment)


class TestXBRLValidation:
    """Validation tests."""

    def test_valid_instance_passes(self):
        """A valid instance should pass XBRL 2.1 validation."""
        model = ModelXbrl.load("test_fixtures/valid-instance.xml")
        errors = list(model.errors)
        assert len(errors) == 0, f"Unexpected errors: {errors}"
        model.close()

    def test_missing_context_fails(self):
        """Fact without context should fail."""
        model = ModelXbrl.load("test_fixtures/missing-context.xml")
        assert any('context' in str(e).lower() for e in model.errors)
        model.close()

    def test_formula_assertion_balances(self):
        """Balance sheet formula: Assets = Liabilities + Equity."""
        model = ModelXbrl.load("test_fixtures/balanced-instance.xml")
        # Formula should pass
        model.validate()
        # No assertion errors
        assertion_errors = [e for e in model.errors if 'assertion' in str(e).lower()]
        assert len(assertion_errors) == 0
        model.close()


# === INTEGRATION TESTS ===

class TestXBRLPipeline:
    """End-to-end pipeline tests."""

    def test_odoo_to_xbrl_to_idxnet(self):
        """Full pipeline: Odoo → XBRL → Validate → Package."""
        # Step 1: Extract from Odoo
        odoo_data = extract_from_odoo(company_id=1, period="2024")

        # Step 2: Generate XBRL
        instance_path = generate_xbrl_instance(odoo_data)

        # Step 3: Validate
        errors = preflight_validate(instance_path)
        assert len(errors['fatal']) == 0, f"Validation errors: {errors}"

        # Step 4: Package
        zip_path = create_submission_package(instance_path)
        assert Path(zip_path).exists()
        assert Path(zip_path).stat().st_size < 50_000_000  # < 50MB limit

    def test_idxtaxonomy_coverage(self):
        """All Odoo accounts map to IDX taxonomy concepts."""
        odoo_accounts = get_all_odoo_accounts()
        taxonomy = load_idx_taxonomy()

        unmapped = []
        for account in odoo_accounts:
            if account['code'].startswith(('4', '5')):  # Revenue/Expense
                if not find_concept_mapping(taxonomy, account['code']):
                    unmapped.append(account)

        # Require 100% mapping for P&L accounts
        assert len(unmapped) == 0, f"Unmapped accounts: {unmapped}"
```

---

## CI/CD Integration

### GitHub Actions

```yaml
name: XBRL Validation CI

on:
  push:
    branches: [main]
    paths:
      - 'instances/**'
      - 'taxonomy/**'
  pull_request:
    branches: [main]

jobs:
  xbrl-validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install Arelle
        run: pip install arelle pytest

      - name: Download IDX Taxonomy
        run: |
          wget -q https://idx.co.id/taxonomy/idx-taxonomy-2020.zip
          unzip -q idx-taxonomy-2020.zip

      - name: Validate all instances
        run: |
          for instance in instances/*.xml; do
            echo "Validating: $instance"
            arelleCmdLine \
              --file "$instance" \
              --taxonomy idx-taxonomy-2020.zip \
              --validate \
              --formula \
              --formulaAsserTable \
              --output "reports/$(basename $instance .xml).xml"
            if [ $? -ne 0 ]; then
              echo "FAIL: $instance failed validation"
              exit 1
            fi
          done

      - name: Run conformance tests
        run: |
          pytest tests/ -v --tb=short

      - name: Upload validation reports
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: validation-reports
          path: reports/

  xbrl-conformance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install Arelle
        run: pip install arelle

      - name: Download Conformance Suite
        run: |
          wget -q https://www.xbrl.org/Conformance/2.1/xbrl21-conformance-suites.zip
          unzip -q xbrl21-conformance-suites.zip

      - name: Run Conformance Suite
        run: |
          arelleCmdLine \
            --testsuite XBRL21-CONF-SUITE.zip \
            --testcasePatterns "*" \
            --validate \
            --output conformance-results.xml

      - name: Check conformance
        run: |
          FAILED=$(grep -c '<status>failed</status>' conformance-results.xml || true)
          if [ "$FAILED" -gt 0 ]; then
            echo "Conformance failures: $FAILED"
            exit 1
          fi
          echo "All conformance tests passed"
```

---

## Test Data Fixtures

### Creating Test Fixtures

```python
def create_test_fixture(name, template_vars):
    """Create a test XBRL fixture file."""

    template = """<?xml version="1.0" encoding="UTF-8"?>
<xbrli:xbrl xmlns:xbrli="http://www.xbrl.org/2003/instance"
            xmlns:idx="http://www.idx.co.id/taxonomy/2020-04-01">

  <xbrli:context id="ctx-current">
    <xbrli:entity>
      <xbrli:identifier scheme="https://idx.co.id">{entity_id}</xbrli:identifier>
    </xbrli:entity>
    <xbrli:period>
      <xbrli:instant>{period}</xbrli:instant>
    </xbrli:period>
  </xbrli:context>

  <xbrli:unit id="u-IDR-millions">
    <xbrli:divide>
      <xbrli:measure>iso4217:IDR</xbrli:measure>
      <xbrli:measure>iso4217:XXX</xbrli:measure>
    </xbrli:divide>
  </xbrli:unit>

  <idx:Assets contextRef="ctx-current" unitRef="u-IDR-millions"
              decimals="-3">{assets}</idx:Assets>
  <idx:Liabilities contextRef="ctx-current" unitRef="u-IDR-millions"
                    decimals="-3">{liabilities}</idx:Liabilities>
  <idx:Equity contextRef="ctx-current" unitRef="u-IDR-millions"
              decimals="-3">{equity}</idx:Equity>

</xbrli:xbrl>"""

    xml = template.format(**template_vars)
    path = f"tests/fixtures/{name}.xml"
    with open(path, 'w') as f:
        f.write(xml)
    return path


# Balanced balance sheet (should pass)
create_test_fixture("balanced", {
    "entity_id": "BBCA",
    "period": "2024-12-31",
    "assets": "12500000",  # 12.5B IDR millions
    "liabilities": "7500000",
    "equity": "5000000",
})

# Unbalanced (should fail formula assertion)
create_test_fixture("unbalanced", {
    "entity_id": "BBCA",
    "period": "2024-12-31",
    "assets": "12500000",
    "liabilities": "7500000",
    "equity": "4000000",  # wrong: 7.5B + 4B != 12.5B
})
```

---

## Related

- [[Arelle]] — Tool for conformance testing
- [[Formula-Asersi-XBRL]] — IDX assertion tests
- [[Arelle-Plugin-Development]] — Build custom validation plugins
- [[XBRL-Pipeline-End-to-End]] — Conformance in the pipeline

## Sources

- [XBRL International Conformance](https://www.xbrl.org/specification/conformance-requirements/)
- [Arelle Conformance](https://arelle.readthedocs.io/en/latest/)
