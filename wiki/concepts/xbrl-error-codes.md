---
title: XBRL Error Codes Reference — Complete Code Table
date: 2026-04-12
tags: [xbrl, error, validation, reference, development, arelle, debugging]
sources: [xbrl-international-web]
links: [[XBRL]], [[Arelle]], [[Formula-Asersi-XBRL]], [[XBRL-Data-Quality-Issues]], [[XBRL-Pipeline-End-to-End]]
---

# XBRL Error Codes Reference — Complete Code Table

**Summary:** XBRL validation menghasilkan hundreds of error codes — XBRL 2.1 spec defines core codes, Dimensions/Formula specs add more, dan IDX Taxonomy 2020 adds asersi-specific codes. Setiap kode memiliki meaning yang spesifik, severity level, dan fix action yang terdefinisi. Having a complete reference table accelerates debugging XBRL validation failures.

---

## Error Code Taxonomy

```
XBRL Error Code Taxonomy:
│
├── Core XBRL 2.1 Errors (xbrli:)
│   ├── Structure errors     → syntax, schema, namespace
│   ├── Linkbase errors     → missing/duplicate links
│   ├── Context errors     → entity, period, segment
│   ├── Unit errors        → measure, divide
│   ├── Fact errors        → concept type, decimals
│   └── arcrole errors     → invalid arcrole usage
│
├── Dimensions Errors (xbrldi:)
│   ├── Dimension not found
│   ├── Member not in domain
│   ├── Default dimension conflict
│   └── Hypercube constraint violations
│
├── Formula Errors (xbrli:formula)
│   ├── Consistency assertion failures
│   ├── Existence assertion failures
│   ├── Value assertion failures
│   └── XPath evaluation errors
│
├── IDX Asersi Errors (idx:*)
│   ├── Balance sheet assertions
│   ├── Income statement assertions
│   ├── Cash flow assertions
│   └── CALK cross-checks
│
└── ESEF Errors (esef:)
    ├── Document structure violations
    ├── Signature requirements
    ├── Accessibility requirements
    └── iXBRL markup errors
```

---

## XBRL 2.1 Core Errors

### Structure Errors

| Code | Severity | Message | Cause | Fix |
|------|----------|---------|-------|-----|
| `xbrli:missingContext` | ERROR | Context not found for fact | Fact references non-existent context | Add context or fix contextRef |
| `xbrli:invalidContextPeriodType` | ERROR | Context period type not allowed | Concept periodType conflicts with context | Match context period type to concept |
| `xbrli:contextNotEqualToPeriod` | ERROR | Context period does not match fact period | Period mismatch | Fix context or use correct context |
| `xbrli:duplicateContext` | ERROR | Duplicate context ID | Two contexts with same ID | Rename context IDs |
| `xbrli:missingUnit` | ERROR | Unit not found | Fact references non-existent unit | Add unit or fix unitRef |
| `xbrli:invalidUnitMeasure` | ERROR | Invalid unit measure | Currency code not ISO 4217 | Use valid ISO 4217 code |
| `xbrli:circularUnitDivide` | ERROR | Circular unit divide | Unit references itself | Fix unit structure |
| `xbrli:duplicateUnit` | ERROR | Duplicate unit ID | Two units with same ID | Rename unit IDs |

### Schema Errors

| Code | Severity | Message | Cause | Fix |
|------|----------|---------|-------|-----|
| `xbrli:schemaError` | ERROR | Schema validation error | XML doesn't match XSD | Fix XML structure |
| `xbrli:elementNotDefined` | ERROR | Concept not in taxonomy | Fact uses concept not in taxonomy | Add concept to taxonomy or fix |
| `xbrli:unexpectedElement` | ERROR | Unexpected element | Wrong element in wrong place | Remove or move element |
| `xbrli:invalidNamespace` | ERROR | Wrong namespace | Concept in wrong namespace | Use correct namespace prefix |
| `xbrli:nilFactWithValue` | ERROR | Nil fact with value | xsi:nil="true" but has value | Remove value or nil attribute |
| `xbrli:valueNotString` | ERROR | Value not string type | String concept with non-string value | Encode value as string |

### Precision and Decimals

| Code | Severity | Message | Cause | Fix |
|------|----------|---------|-------|-----|
| `xbrli:exceedsPrecision` | WARNING | Value exceeds precision | Value has more digits than precision | Reduce value or increase precision |
| `xbrli:decimalsNotInteger` | ERROR | Decimals not integer | decimals="INF" or non-integer | Use integer or INF |
| `xbrli:invalidPrecision` | ERROR | Invalid precision value | Precision value invalid | Use integer 0+ or INF |
| `xbrli:noDecimalsOrPrecision` | WARNING | Neither decimals nor precision | Best practice violation | Add decimals attribute |
| `xbrli:inconsistentDecimalsPrecision` | WARNING | Inconsistent decimals/precision | Mix of attributes across facts | Standardize |

### Linkbase Errors

| Code | Severity | Message | Cause | Fix |
|------|----------|---------|-------|-----|
| `xbrli:requiredLinkbase` | ERROR | Required linkbase missing | Calculation or definition linkbase missing | Add linkbase |
| `xbrli:missingLabel` | ERROR | No label for concept | Concept has no label in label linkbase | Add label for language |
| `xbrli:duplicateLabel` | WARNING | Duplicate label | Same label exists for concept | Remove duplicate |
| `xbrli:missingTarget` | ERROR | Link target not found | Arc points to non-existent concept | Add target concept or remove arc |
| `xbrli:arcroleCycle` | ERROR | Cycle detected in arcrole | Circular calculation relationship | Fix calculation hierarchy |
| `xbrli:sumOfNotSumming` | WARNING | Calculation items do not sum to parent | Arithmetic mismatch | Fix values or calculation |

---

## Dimensions Errors

| Code | Severity | Message | Cause | Fix |
|------|----------|---------|-------|-----|
| `xbrldi:dimensionNotInDTS` | ERROR | Dimension not in DTS | Dimension not declared | Add dimension to taxonomy |
| `xbrldi:memberNotInDomain` | ERROR | Member not in dimension domain | Member not valid for dimension | Use correct member |
| `xbrldi:explicitMemberNotAllowed` | ERROR | Explicit member not allowed | Typed dimension used as explicit | Change to typed dimension |
| `xbrldi:typedMemberNotAllowed` | ERROR | Typed member not allowed | Explicit dimension used as typed | Change to explicit dimension |
| `xbrldi:defaultDimensionConflict` | WARNING | Default dimension conflict | Multiple defaults specified | Remove duplicate default |
| `xbrldi:hypercubeDimensionNotInDTS` | ERROR | Hypercube-dimension not in DTS | Reference to non-existent hypercube | Fix hypercube definition |
| `xbrldi:primaryDimensionNotInHypercube` | ERROR | Primary dimension not in hypercube | Fact has dimension not in hypercube | Use correct dimension |
| `xbrldi:hypercubeConstraintViolation` | ERROR | Fact violates hypercube constraint | Fact has disallowed dimension combination | Remove dimension or update hypercube |
| `xbrldi:dimensionRelationshipNotExpressed` | ERROR | Dimension relationship not expressed | Required dimension missing | Add dimension to fact |

---

## Formula Assertion Errors

### Consistency Assertion Errors

| Code | Severity | Message | Cause | Fix |
|------|----------|---------|-------|-----|
| `xbrli:assertionFailed` | ERROR | Consistency assertion failed | LHS ≠ RHS in formula | Fix values or context |
| `xbrli:assertionFailedSeverity` | WARNING | Consistency assertion failed (severity) | Assertion evaluates to false | Review assertion logic |
| `xbrli:noValueForVariable` | ERROR | Variable has no value | Fact referenced in formula not found | Add fact or fix variable binding |
| `xbrli:multipleValuesForVariable` | ERROR | Multiple values for variable | Multiple facts match variable | Add aspect filter |
| `xbrli:xpathEvaluationError` | ERROR | XPath evaluation error | Bad XPath expression | Fix XPath syntax |
| `xbrli:undefinedVariable` | ERROR | Variable not defined | Variable referenced but not bound | Define variable |
| `xbrli:invalidQNameExpression` | ERROR | Invalid QName expression | xbrli:qname() syntax error | Fix qname expression |

### IDX Asersi Error Codes

IDX Taxonomy 2020 formula asersi produces specific error codes:

| Code | Sheet | Description | Check |
|------|-------|-------------|-------|
| `idx:asr_total_assets` | Neraca | Assets = Current + NonCurrent Assets | `abs(Assets - (Current + NonCurrent)) < 1` |
| `idx:asr_total_liabilities` | Neraca | Liabilities = Current + NonCurrent | `abs(Liabilities - (Current + NonCurrent)) < 1` |
| `idx:asr_balance_sheet` | Neraca | Assets = Liabilities + Equity | `abs(Assets - (Liabilities + Equity)) < 1` |
| `idx:asr_gross_profit` | Laba Rugi | Gross Profit = Revenue - COGS | `abs(GrossProfit - (Revenue - COGS)) < 1` |
| `idx:asr_operating_income` | Laba Rugi | Operating Income = Gross Profit - OpEx | Check arithmetic relationship |
| `idx:asr_net_income` | Laba Rugi | Net Income = Operating + Non-Operating | Check net income calculation |
| `idx:asr_eps_denominator` | Laba Rugi | Shares Outstanding > 0 | EPS denominator not zero |
| `idx:asr_cash_flow` | Arus Kas | Sum sections = Net change | Cash flow equation balances |
| `idx:asr_calk_assets` | CALK | Tagged assets = CALK disclosed | CALK cross-check |
| `idx:asr_calk_liabilities` | CALK | Tagged liabilities = CALK disclosed | CALK cross-check |

---

## ESEF Errors

### Document Structure Errors

| Code | Severity | Message | Cause | Fix |
|------|----------|---------|-------|-----|
| `esef:missingRequiredNamespace` | ERROR | Required namespace missing | ix: or xbrli: namespace missing | Add namespace declaration |
| `esef:incorrectRootElement` | ERROR | Incorrect root element | Must be html or xhtml | Fix DOCTYPE/root |
| `esef:duplicateDocumentId` | ERROR | Duplicate document ID | Multiple ix:documents | Remove duplicates |
| `esef:missingIXDSInfo` | ERROR | Missing iXBRL document info | Cannot identify document | Add ix:header |

### Signature Errors (ESEF)

| Code | Severity | Message | Cause | Fix |
|------|----------|---------|-------|-----|
| `esef:signatureNotFound` | ERROR | Signature not found | Required signature missing | Add XMLDSig signature |
| `esef:signatureAlgorithmNotAllowed` | ERROR | Signature algorithm not allowed | Only rsa-sha256 allowed | Use rsa-sha256 |
| `esef:certificateNotQualified` | ERROR | Certificate not qualified | Non-QC certificate | Use eIDAS qualified cert |
| `esef:certificateChainInvalid` | ERROR | Certificate chain invalid | CA not trusted | Validate to root CA |
| `esef:signatureNotValid` | ERROR | Signature validation failed | Document modified after signing | Verify signature |
| `esef:xadesMinimumNotMet` | ERROR | XAdES level not minimum A | Below XAdES-A level | Upgrade to XAdES-A |

### iXBRL Markup Errors

| Code | Severity | Message | Cause | Fix |
|------|----------|---------|-------|-----|
| `esef:ixElementWithoutAttributes` | ERROR | ix: element missing attributes | name/contextRef required | Add attributes |
| `esef:inlineRootElementNotDocument` | ERROR | Root not ix:document | Wrong wrapper structure | Fix structure |
| `esef:nonFractionWithIncompatibleAttrs` | ERROR | Incompatible attributes | scale + format conflict | Use correct attribute combo |
| `esef:untaggedNumericFact` | WARNING | Numeric fact not tagged | Value could be tagged | Consider adding tag |

---

## Python: Error Code Handler

### Parse Arelle Errors

```python
from arelle import ModelXbrl
from dataclasses import dataclass
from typing import Optional

@dataclass
class XBRLValidationError:
    code: str
    severity: str  # ERROR, WARNING, INFO
    message: str
    element: Optional[str]
    concept: Optional[str]
    context: Optional[str]

    def to_dict(self) -> dict:
        return {
            'code': self.code,
            'severity': self.severity,
            'message': self.message,
            'element': self.element,
            'concept': self.concept,
            'context': self.context,
        }


def parse_arelle_errors(model: ModelXbrl) -> list[XBRLValidationError]:
    """Parse Arelle validation messages into structured errors."""
    errors = []

    for msg_code in model.errors:
        msg_str = str(msg_code)

        # Determine severity
        severity = 'ERROR'
        if msg_code.level and msg_code.level.lower() == 'warning':
            severity = 'WARNING'
        elif msg_code.level and msg_code.level.lower() == 'info':
            severity = 'INFO'

        # Parse error code
        if 'xbrli' in msg_str or ':' in msg_str:
            parts = msg_str.split(':')
            code = msg_str if len(parts) == 1 else parts[-1]
        else:
            code = msg_str

        errors.append(XBRLValidationError(
            code=code,
            severity=severity,
            message=str(msg_code),
            element=None,
            concept=None,
            context=None,
        ))

    return errors


def categorize_errors(errors: list[XBRLValidationError]) -> dict:
    """Categorize errors by type."""
    categories = {
        'context': [],
        'unit': [],
        'schema': [],
        'formula': [],
        'dimensions': [],
        'linkbase': [],
        'other': [],
    }

    for error in errors:
        code = error.code.lower()
        if 'context' in code:
            categories['context'].append(error)
        elif 'unit' in code:
            categories['unit'].append(error)
        elif 'schema' in code or 'element' in code:
            categories['schema'].append(error)
        elif 'assertion' in code or 'formula' in code:
            categories['formula'].append(error)
        elif 'dimension' in code or 'xbrldi' in code:
            categories['dimensions'].append(error)
        elif 'linkbase' in code or 'label' in code or 'arc' in code:
            categories['linkbase'].append(error)
        else:
            categories['other'].append(error)

    return categories


def error_summary(errors: list[XBRLValidationError]) -> str:
    """Generate error summary report."""
    by_category = categorize_errors(errors)

    lines = [
        "=" * 60,
        "XBRL VALIDATION ERROR SUMMARY",
        "=" * 60,
        f"Total errors: {len(errors)}",
        f"  Errors:    {len([e for e in errors if e.severity == 'ERROR'])}",
        f"  Warnings:  {len([e for e in errors if e.severity == 'WARNING'])}",
        f"  Info:     {len([e for e in errors if e.severity == 'INFO'])}",
        "",
    ]

    for category, cat_errors in by_category.items():
        if cat_errors:
            lines.append(f"--- {category.upper()} ({len(cat_errors)}) ---")
            for error in cat_errors[:5]:  # First 5 per category
                lines.append(f"  [{error.severity}] {error.code}: {error.message}")
            if len(cat_errors) > 5:
                lines.append(f"  ... and {len(cat_errors) - 5} more")
            lines.append("")

    return "\n".join(lines)
```

### IDX Asersi Error Handler

```python
def parse_idx_asersi_errors(model: ModelXbrl) -> dict:
    """
    Parse IDX formula asersi errors specifically.
    Returns structured asersi failure report.
    """
    asersi_results = {
        'passed': [],
        'failed': [],
        'not_evaluated': [],
    }

    for assertion in getattr(model, 'modelAssertions', []) or []:
        label = getattr(assertion, 'label', str(assertion.id))
        status = getattr(assertion, 'status', 'UNKNOWN')

        result = {
            'id': assertion.id,
            'label': label,
            'status': status,
            'severity': getattr(assertion, 'severity', 'error'),
        }

        if status == 'PASS':
            asersi_results['passed'].append(result)
        elif status == 'FAIL':
            asersi_results['failed'].append(result)
        else:
            asersi_results['not_evaluated'].append(result)

    return asersi_results


def format_asersi_report(results: dict) -> str:
    """Format asersi results as human-readable report."""
    lines = [
        "=" * 60,
        "IDX FORMULA ASERSI VALIDATION REPORT",
        "=" * 60,
        "",
        f"Passed:      {len(results['passed'])}",
        f"Failed:      {len(results['failed'])}",
        f"Not Eval:    {len(results['not_evaluated'])}",
        "",
    ]

    if results['failed']:
        lines.append("--- FAILURES ---")
        for fail in results['failed']:
            lines.append(f"  ❌ {fail['label']} (id: {fail['id']})")
        lines.append("")

    if results['not_evaluated']:
        lines.append("--- NOT EVALUATED ---")
        for ne in results['not_evaluated']:
            lines.append(f"  ⚠️  {ne['label']} — {ne['status']}")

    return "\n".join(lines)
```

---

## Related

- [[Arelle]] — Validation engine producing these errors
- [[Formula-Asersi-XBRL]] — IDX assertion rules
- [[XBRL-Data-Quality-Issues]] — Common issues and fixes
- [[XBRL-Pipeline-End-to-End]] — Error handling in pipeline
- [[XBRL-Conformance-Testing]] — Conformance suite test cases

## Sources

- [XBRL 2.1 Errata](https://www.xbrl.org/specification/xbrl-xml/rec-2003-12-31/xbrl-xml-errata-2003-12-31.htm)
- [Arelle Error Codes](https://arelle.readthedocs.io/en/latest/)
- [IDX Taxonomy 2020 Asersi](https://www.idx.co.id/)
