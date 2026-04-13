---
title: XBRL Formula Development — XPath Expressions & Assertion Design
date: 2026-04-12
tags: [xbrl, formula, xpath, assertion, development, validation, linkbase]
sources: [xbrl-international-web]
links: [[XBRL]], [[Formula-Asersi-XBRL]], [[Arelle]], [[XBRL-Pipeline-End-to-End], [Arelle-Python-API-Tutorial]]
---

# XBRL Formula Development — XPath Expressions & Assertion Design

**Summary:** XBRL Formula adalah mesin validasi berbasis XPath yang declarative — mendefinisikan aturan business logic sebagai expressions yang dievaluasi terhadap instance document. IDX Formula Asersi, SEC EFM rules, dan ESMA Filing Checks semua dibangun di atas XBRL Formula specification. Memahami XPath dan assertion design adalah core skill untuk XBRL development.

---

## XBRL Formula Specification

**Spec:** [XBRL Formula 1.0](https://www.xbrl.org/specification/formula/rec-2012-01-25/)

**Key concept:** Formula adalah `<link:formula>` dalam Formula Linkbase — declarative rules yang validasi facts.

```xml
<!-- Formula Linkbase (.xml extension, referenced in taxonomy) -->
<linkbase xmlns="http://www.xbrl.org/2003/linkbase"
          xmlns:link="http://www.xbrl.org/2003/linkbase"
          xmlns:xbrli="http://www.xbrl.org/2003/instance"
          xmlns:idx="http://www.idx.co.id/taxonomy/2020-04-01">

  <!-- Formula: total assets = current + non-current assets -->
  <link:formulaLink xlink:type="extended"
    xlink:href="idx-formula-2020.xml#asr-total-assets">

    <link:loc xlink:type="locator"
      xlink:href="idx-concepts-2020.xsd#idx_Assets"
      xlink:label="totalAssets"/>

    <link:formula xlink:type="resource"
      xlink:label="asr-total-assets"
      xlink:title="Total Assets = Current + NonCurrent">

      <!-- Aspect filter: instant period, no dimensions -->
      <xbrli:conceptFilter>
        <xbrli:conceptId>
          <xbrli:qnameExpression>
            xbrli:qname('idx:Assets')
          </xbrli:qnameExpression>
        </xbrli:conceptId>
      </xbrli:conceptFilter>

      <!-- The formula expression -->
      <xbrli:expression>
        <!-- XPath: left side must equal sum of right sides -->
        ($Assets) = ($CurrentAssets + $NonCurrentAssets)
      </xbrli:expression>

    </link:formula>
  </link:formulaLink>
</linkbase>
```

---

## Assertion Types

### 1. Consistency Assertion

**Purpose:** Check that a relationship between facts always holds.

```
Assets = Liabilities + Equity
Total Revenue = Sum(Individual Revenue Lines)
Gross Profit = Revenue - Cost of Revenue
```

```xml
<!-- Consistency Assertion: Assets = Current + NonCurrent -->
<link:consistencyAssertion
  xlink:type="resource"
  xlink:label="ca-balance-sheet"
  xbrli:aspectModel="dimensional"
  xbrli:blabel="Assets must equal Liabilities + Equity"
  xbrli:culpritExpression="$Liabilities + $Equity"
  xbrli:test="$Assets = ($Liabilities + $Equity)">

  <!-- Variable: Assets -->
  <xbrli:variable id="Assets"
    xbrli:bindAsSequence="false"
    xbrli:qnameExpression="xbrli:qname('idx:Assets')"/>

  <!-- Variable: Liabilities -->
  <xbrli:variable id="Liabilities"
    xbrli:bindAsSequence="false"
    xbrli:qnameExpression="xbrli:qname('idx:Liabilities')"/>

  <!-- Variable: Equity -->
  <xbrli:variable id="Equity"
    xbrli:bindAsSequence="false"
    xbrli:qnameExpression="xbrli:qname('idx:Equity')"/>

</link:consistencyAssertion>
```

### 2. Existence Assertion

**Purpose:** Check that required facts are present.

```xml
<!-- Existence Assertion: all balance sheet items must be present -->
<link:existenceAssertion
  xlink:type="resource"
  xlink:label="ea-balance-sheet-complete"
  xbrli:aspectModel="dimensional"
  xbrli:test="count($Assets) = 1 and count($Liabilities) = 1">

  <!-- Variables bound to concept sequences -->
  <xbrli:variableSet>
    <xbrli:variable xbrli:qnameExpression="xbrli:qname('idx:Assets')"/>
    <xbrli:variable xbrli:qnameExpression="xbrli:qname('idx:Liabilities')"/>
    <xbrli:variable xbrli:qnameExpression="xbrli:qname('idx:Equity')"/>
  </xbrli:variableSet>

</link:existenceAssertion>
```

### 3. Value Assertion

**Purpose:** Check that fact values meet a condition.

```xml
<!-- Value Assertion: revenue must be positive -->
<link:valueAssertion
  xlink:type="resource"
  xlink:label="va-revenue-positive"
  xbrli:aspectModel="dimensional"
  xbrli:test="$Revenue >= 0">

  <xbrli:variable
    xbrli:id="Revenue"
    xbrli:bindAsSequence="false"
    xbrli:qnameExpression="xbrli:qname('idx:Revenue')"/>

</link:valueAssertion>

<!-- Value Assertion: EPS denominator cannot be zero -->
<link:valueAssertion
  xlink:type="resource"
  xlink:label="va-eps-valid"
  xbrli:test="$SharesOutstanding > 0">

  <xbrli:variable
    xbrli:qnameExpression="xbrli:qname('idx:WeightedAverageSharesOutstanding')"/>
</link:valueAssertion>
```

---

## XPath in XBRL Formula

### Core XPath 2.0 Functions

XBRL Formula uses XPath 2.0 (not 1.0):

```xpath
<!-- Get concept value by QName -->
xbrli:qname('idx:Revenue')

<!-- Period aspect extraction -->
xbrli:period-end($context)
xbrli:start-date($context)
xbrli:instant($context)

<!-- Dimension values -->
xbrli:explicit-dimension($fact, 'xbrldi:explicitMember(dimension)')
xbrli:typed-dimension($fact, 'xbrldi:typedMember(dimension)')

<!-- Date functions -->
op:date('2024-12-31')
xs:dateTime('2024-12-31T00:00:00')

<!-- String functions -->
fn:string-length($label) > 0
fn:matches($value, '^\d+$')

<!-- Numeric functions -->
fn:sum($items)
fn:abs($value)
xs:decimal($value) >= 0
```

### XPath Variables and Bindings

```xpath
<!-- Variable binding: get all facts for a concept -->
xbrli:concept-balance('debit')     -- returns balance type
xbrli:concept-period-type('instant') -- instant or duration

<!-- Binding by aspect filters -->
$Revenue   -- bound to Revenue concept facts matching aspects
$Assets    -- bound to Assets concept facts

<!-- Complete formula: Gross Profit = Revenue - CostOfRevenue -->
($Revenue - $CostOfRevenue) = $GrossProfit
```

### Dimension-Aware XPath

```xpath
<!-- Filter facts by dimension -->
xbrli:explicit-dimension-value(
  $context,
  xbrli:qname('xbrldi:explicitMember(dimension:idx:IndustrySegment)')
)

<!-- Filter by period -->
xbrli:period($fact) = xbrli:period($thisFact)

<!-- Compare across segments -->
$Revenue[dimension('idx:Segment') = 'Banking'] >
$Revenue[dimension('idx:Segment') = 'NonBanking']
```

---

## IDX Formula Asersi Deep Dive

### Sheet Structure

IDX Taxonomy 2020 Formula Asersi dikembangkan dalam 15+ sheet Excel:

```
IDX Formula Asersi (15+ sheets)
├── Sheet 1: Neraca (Balance Sheet)
│   ├── asr-total-assets       → Assets = Current + NonCurrent
│   ├── asr-total-liabilities   → Liabilities = Current + NonCurrent
│   ├── asr-balance-sheet      → Assets = Liabilities + Equity
│   └── asr-current-ratio      → Current Assets > Current Liabilities
│
├── Sheet 2: Laba Rugi (Income Statement)
│   ├── asr-gross-profit       → Gross Profit = Revenue - COGS
│   ├── asr-operating-income   → Operating Income = GP - OpEx
│   ├── asr-net-income        → Net = Operating + Non-Operating
│   └── asr-eps-valid         → EPS denominator > 0
│
├── Sheet 3: Arus Kas (Cash Flow)
│   ├── asr-cf-total          → Sum CF sections = Net change
│   └── asr-cf-operating      → CFO sign consistency
│
├── Sheet 4-15: CALK Assertions
│   ├── asr-assets-equals-calk → Tagged assets = CALK disclosed
│   ├── asr-revenue-calk      → Revenue notes consistency
│   └── ... (per CALK account)
```

### IDX Asersi XML Structure

```xml
<!-- Extract from IDX formula-asersi-2020.xml -->
<xl:linkbase xmlns:xl="http://www.xbrl.org/2003/linkbase"
             xmlns:xbrli="http://www.xbrl.org/2003/instance"
             xmlns:idx="http://www.idx.co.id/taxonomy/2020-04-01">

  <!-- Balance Sheet Consistency Assertion -->
  <xl:consistencyAssertion
    xl:id="idx_asr_bs_001"
    xl:label="Balance Sheet: Assets = Liabilities + Equity"
    xbrli:aspectModel="dimensional"
    xbrli:severity="error">

    <!-- Variables -->
    <xbrli:variable xl:id="v_assets"
      xbrli:bindAsSequence="false"
      xbrli:qnameExpression="xbrli:qname('idx:Assets')"/>
    <xbrli:variable xl:id="v_liabilities"
      xbrli:bindAsSequence="false"
      xbrli:qnameExpression="xbrli:qname('idx:Liabilities')"/>
    <xbrli:variable xl:id="v_equity"
      xbrli:bindAsSequence="false"
      xbrli:qnameExpression="xbrli:qname('idx:Equity')"/>

    <!-- The assertion: Assets = Liabilities + Equity -->
    <xbrli:test>
      fn:abs($v_assets - ($v_liabilities + $v_equity)) &lt; 1
    </xbrli:test>

  </xl:consistencyAssertion>

  <!-- Calculation: Total Assets = Current + NonCurrent -->
  <xl:consistencyAssertion
    xl:id="idx_asr_calc_001"
    xl:label="Assets = Current + NonCurrent"
    xbrli:severity="error">

    <xbrli:variable xbrli:qnameExpression="xbrli:qname('idx:Assets')"/>
    <xbrli:variable xbrli:qnameExpression="xbrli:qname('idx:CurrentAssets')"/>
    <xbrli:variable xbrli:qnameExpression="xbrli:qname('idx:NonCurrentAssets')"/>

    <xbrli:test>
      $Assets = ($CurrentAssets + $NonCurrentAssets)
    </xbrli:test>

  </xl:consistencyAssertion>

</xl:linkbase>
```

---

## Arelle Formula Validation

### CLI Formula Validation

```bash
# Run with formula assertions
arelleCmdLine \
  --file instance.xml \
  --taxonomy idx-taxonomy-2020.zip \
  --validate \
  --formula \
  --formulaAsserTable \
  --output assertion-results.xml
```

### Python API Formula Validation

```python
from arelle import ModelXbrl

def validate_formulas(instance_path, taxonomy_path):
    """Run full formula validation including assertions."""
    model = ModelXbrl.load(
        instance_path,
        taxonomy=taxonomy_path,
        validate=True,
        arcroleFilters=[
            "http://www.xbrl.org/2003/arcrole/concept-calculation",
            "http://www.xbrl.org/2003/arcrole/formula",
            "http://www.xbrl.org/2004/formula一致性asr",
            "http://www.xbrl.org/2004/formula存在性asr",
            "http://www.xbrl.org/2004/formula値asr",
        ]
    )

    results = {
        "consistency_assertions": [],
        "existence_assertions": [],
        "value_assertions": [],
        "errors": [],
    }

    # Get assertion results
    for assertion in getattr(model, 'modelAssertions', []) or []:
        status = assertion.status if hasattr(assertion, 'status') else 'UNKNOWN'
        results[assertion.type].append({
            "id": assertion.id,
            "label": assertion.label,
            "status": status,
        })

    # Get validation messages
    for msg in model.validation_messages or []:
        results["errors"].append({
            "code": msg.get("code"),
            "text": msg.get("text"),
        })

    model.close()
    return results
```

### Formula Linkbase Parsing

```python
from arelle import ModelXbrl

def parse_formula_linkbase(taxonomy_zip):
    """Parse and inspect formula linkbase."""
    model = ModelXbrl.load(taxonomy_zip)

    formulas = []
    assertions = []

    for obj in model.objects:
        if obj.__class__.__name__ == 'ModelFormula':
            formulas.append({
                'id': obj.id,
                'name': getattr(obj, 'name', None),
                'xpath': getattr(obj, 'expression', None),
                'aspectModel': getattr(obj, 'aspectModel', None),
            })
        elif 'Assertion' in obj.__class__.__name__:
            assertions.append({
                'id': obj.id,
                'type': obj.__class__.__name__,
                'test': getattr(obj, 'test', None),
                'severity': getattr(obj, 'severity', None),
            })

    model.close()
    return {"formulas": formulas, "assertions": assertions}
```

---

## Custom Formula Development for IDX

### Creating IDX Extension Formulas

```xml
<!-- Custom formula linkbase for company-specific rules -->
<!-- file: custom-formula-pt-test.xml -->
<link:linkbase
  xmlns:link="http://www.xbrl.org/2003/linkbase"
  xmlns:xbrli="http://www.xbrl.org/2003/instance"
  xmlns:idx="http://www.idx.co.id/taxonomy/2020-04-01"
  xmlns:pt="http://www.pttest.co.id/xbrl/extension/2024">

  <!-- Custom: Cash Ratio must be > 0.5 for banking -->
  <link:valueAssertion
    link:id="pt_asr_cash_ratio"
    link:label="Cash Ratio for Banking"
    xbrli:aspectModel="dimensional"
    xbrli:severity="warning">

    <xbrli:variable
      link:label="v_cash"
      xbrli:qnameExpression="xbrli:qname('idx:CashAndCashEquivalents')"/>
    <xbrli:variable
      link:label="v_current_liab"
      xbrli:qnameExpression="xbrli:qname('idx:CurrentLiabilities')"/>

    <!-- Cash / Current Liabilities > 0.5 -->
    <xbrli:test>
      ($v_cash div $v_current_liab) > 0.5
    </xbrli:test>

  </link:valueAssertion>

  <!-- Custom: Revenue growth within reasonable range -->
  <link:valueAssertion
    link:id="pt_asr_revenue_growth"
    link:label="Revenue Growth Reasonableness"
    xbrli:severity="warning">

    <xbrli:variable link:label="v_curr_revenue"
      xbrli:qnameExpression="xbrli:qname('idx:Revenue')"/>
    <!-- Prior year: use dimension filter -->
    <xbrli:variable link:label="v_prior_revenue"
      xbrli:qnameExpression="xbrli:qname('idx:Revenue')"/>

    <xbrli:test>
      let $growth := ($v_curr_revenue - $v_prior_revenue) div $v_prior_revenue
      return ($growth &lt;= 2.0 and $growth &gt;= -0.5)
    </xbrli:test>

  </link:valueAssertion>

</link:linkbase>
```

---

## XULE: Rule-Based Alternative to Formula

XULE (eXtensible Universal Linking Engine) is a **higher-level rule language** that compiles to XBRL Formula:

```python
# XULE rule: Balance Sheet must balance
rule "Balance Sheet Assets = Liabilities + Equity" {
    check {
        assets.value == liabilities.value + equity.value
    } using factSet "idx:Assets"
    assert assets
}
```

### XULE vs Formula: When to Use

| Aspect | XBRL Formula | XULE |
|--------|-------------|------|
| Standard | XBRL International REC | Apperceptive (open source) |
| Complexity | Lower-level XPath | Higher-level rule syntax |
| Readability | Verbose XML | Python-like DSL |
| IDX Asersi | XML-based (Formula spec) | Not used |
| SEC EFM | Mixed | XULE preferred |
| Best for | Taxonomy-defined rules | Business-specific rules |

---

## Related

- [[Formula-Asersi-XBRL]] — IDX formula assertions
- [[Arelle]] — Formula validation tool
- [[Arelle-Python-API-Tutorial]] — API for formula processing
- [[XBRL-Pipeline-End-to-End]] — Formula in the pipeline

## Sources

- [XBRL Formula 1.0 Spec](https://www.xbrl.org/specification/formula/rec-2012-01-25/)
- [Arelle Formula Module](https://arelle.readthedocs.io/en/latest/)
- [XULE](https://github.com/apperceptive/xule)
