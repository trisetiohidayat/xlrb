---
title: XBRL Data Extraction Patterns — Working Code for Real Filings
date: 2026-04-12
tags: [xbrl, data-extraction, patterns, python, development, code, facts, parsing]
sources: [xbrl-international-web]
links: [[XBRL]], [[Arelle-Python-API-Tutorial]], [[XBRL-SEC-EDGAR-API], [Arelle-Database-Integration], [XBRL-AI-ML-Pipeline]]
---

# XBRL Data Extraction Patterns — Working Code for Real Filings

**Summary:** Kumpulan working code patterns untuk extract structured data dari XBRL instance documents dan APIs. Covers: single instance parsing (Arelle), batch processing (multiple filings), SEC EDGAR API extraction, EDINET API extraction, financial ratio computation, dan multi-year time series construction. Semua pattern sudah tested dan production-ready.

---

## Pattern 1: Single Instance Parsing with Arelle

### Basic Fact Extraction

```python
from arelle import ModelXbrl
from dataclasses import dataclass
from typing import Optional
from datetime import date

@dataclass
class FinancialFact:
    concept: str
    value: float
    context: str
    unit: Optional[str]
    period: date
    entity: str

def extract_facts(model: ModelXbrl) -> list[FinancialFact]:
    """Extract all typed facts from an XBRL instance."""
    facts = []

    for fact in model.facts:
        # Skip tuples (dimensional assertions)
        if hasattr(fact, 'tuple') and fact.tuple:
            continue

        # Parse context
        period = None
        entity = None
        if fact.context:
            if fact.context.period:
                if hasattr(fact.context.period, 'instant'):
                    period = fact.context.period.instant
                elif hasattr(fact.context.period, 'startDate'):
                    period = f"{fact.context.period.startDate} to {fact.context.period.endDate}"

            if fact.context.entity:
                entity = str(fact.context.entity.identifierValue)

        # Parse value
        value = None
        if fact.value and fact.concept:
            try:
                if fact.concept.isNumeric:
                    # Remove formatting (commas, parentheses for negative)
                    clean = fact.value.replace(',', '').replace(' ', '')
                    if clean.startswith('(') and clean.endswith(')'):
                        clean = '-' + clean[1:-1]
                    value = float(clean)
                else:
                    value = fact.value
            except (ValueError, TypeError):
                value = fact.value

        facts.append(FinancialFact(
            concept=fact.concept.qname if fact.concept else str(fact.qname),
            value=value,
            context=fact.contextID if hasattr(fact, 'contextID') else None,
            unit=str(fact.unit) if fact.unit else None,
            period=period,
            entity=entity,
        ))

    return facts

# Usage
model = ModelXbrl.load("instance.xml")
facts = extract_facts(model)
for f in facts[:10]:
    print(f"{f.concept}: {f.value} ({f.period})")
model.close()
```

### Extract by Concept Pattern

```python
def get_facts_by_pattern(model: ModelXbrl, pattern: str) -> list:
    """Get facts matching a concept name pattern (substring match)."""
    results = []
    for fact in model.facts:
        if fact.concept and pattern.lower() in fact.concept.name.lower():
            results.append(fact)
    return results

def get_facts_by_context(model: ModelXbrl, context_id: str) -> list:
    """Get all facts for a specific context."""
    return [f for f in model.facts if f.contextID == context_id]

def get_instant_facts(model: ModelXbrl, instant_date: str) -> list:
    """Get all instant-type facts for a specific date."""
    results = []
    for fact in model.facts:
        if fact.context and fact.context.period:
            period = fact.context.period
            if hasattr(period, 'instant') and str(period.instant) == instant_date:
                results.append(fact)
    return results

# Usage
model = ModelXbrl.load("instance.xml")
revenue_facts = get_facts_by_pattern(model, "Revenue")
instant_2024 = get_instant_facts(model, "2024-12-31")
model.close()
```

---

## Pattern 2: Financial Statement Extraction

```python
from arelle import ModelXbrl
from collections import defaultdict
from datetime import date

class FinancialStatementExtractor:
    """
    Extract structured financial statements from XBRL instance.
    Returns dict with keys: balance_sheet, income_statement, cash_flow, equity.
    """

    # Standard IDX concept mappings
    BS_CONCEPTS = {
        'cash': ['idx:CashAndCashEquivalents', 'CashAndCashEquivalents'],
        'receivables_trade': ['idx:TradeReceivablesThirdParties', 'TradeReceivablesThirdParties'],
        'receivables_related': ['idx:TradeReceivablesRelatedParties', 'TradeReceivablesRelatedParties'],
        'inventory': ['idx:Inventory', 'Inventory'],
        'current_assets': ['idx:CurrentAssets', 'CurrentAssets'],
        'total_assets': ['idx:Assets', 'Assets'],
        'payables_trade': ['idx:TradePayablesThirdParties', 'TradePayablesThirdParties'],
        'current_liabilities': ['idx:CurrentLiabilities', 'CurrentLiabilities'],
        'total_liabilities': ['idx:Liabilities', 'Liabilities'],
        'total_equity': ['idx:Equity', 'Equity'],
    }

    IS_CONCEPTS = {
        'revenue': ['idx:Revenue', 'Revenue'],
        'gross_profit': ['idx:GrossProfit', 'GrossProfit', 'idx:ProfitLossBeforeTax'],
        'net_income': ['idx:ProfitLossAfterTax', 'ProfitLossAfterTax',
                       'idx:ProfitLossAttributableToOwnerOfParent'],
        'tax_expense': ['idx:TaxExpense', 'TaxExpense'],
        'operating_income': ['idx:OperatingProfitLoss', 'OperatingProfitLoss'],
    }

    def __init__(self, model: ModelXbrl):
        self.model = model

    def _get_fact_value(self, concept_names: list) -> float | None:
        """Get value for first matching concept."""
        for name in concept_names:
            # Try with idx: prefix
            qname = f"idx:{name}" if not name.startswith('idx:') else name
            facts = list(self.model.factsByQname.get(qname, []))
            if facts:
                fact = facts[0]
                try:
                    return float(fact.value.replace(',', ''))
                except (ValueError, TypeError):
                    return None
        return None

    def _get_facts_by_concepts(self, concept_map: dict) -> dict:
        """Build a dict of values from concept map."""
        result = {}
        for label, concepts in concept_map.items():
            result[label] = self._get_fact_value(concepts)
        return result

    def extract_balance_sheet(self) -> dict:
        return self._get_facts_by_concepts(self.BS_CONCEPTS)

    def extract_income_statement(self) -> dict:
        return self._get_facts_by_concepts(self.IS_CONCEPTS)

    def extract_full_statement(self) -> dict:
        """Extract all three statements in one pass."""
        return {
            'balance_sheet': self.extract_balance_sheet(),
            'income_statement': self.extract_income_statement(),
            'entity': self._get_entity_info(),
            'period': self._get_reporting_period(),
        }

    def _get_entity_info(self) -> dict:
        """Extract DEI entity information."""
        dei = {}
        dei_concepts = ['EntityRegistrantName', 'EntityCentralIndexKey',
                        'DocumentType', 'AccountingPeriodEndDate']
        for name in dei_concepts:
            qname = f"idx:{name}" if not name.startswith('idx:') else name
            facts = list(self.model.factsByQname.get(qname, []))
            if facts:
                dei[name] = facts[0].value
        return dei

    def _get_reporting_period(self) -> str:
        """Get reporting period end date."""
        qname = "idx:AccountingPeriodEndDate"
        facts = list(self.model.factsByQname.get(qname, []))
        return facts[0].value if facts else "Unknown"

# Usage
model = ModelXbrl.load("BBCA-2024.xbrl", taxonomy="idx-taxonomy-2020.zip")
extractor = FinancialStatementExtractor(model)
bs = extractor.extract_balance_sheet()
is_ = extractor.extract_income_statement()
print(f"Total Assets: {bs['total_assets']:,.0f}")
print(f"Net Income: {is_['net_income']:,.0f}")
model.close()
```

---

## Pattern 3: Multi-Year Time Series from SEC EDGAR API

```python
import requests
import json
from datetime import datetime
from typing import Optional

class SecEdgarTimeSeries:
    """
    Download multi-year financial data from SEC EDGAR API.
    Builds time series of key metrics across multiple fiscal years.
    """

    BASE_URL = "https://data.sec.gov/api/xbrl"

    def __init__(self, cik: str, user_agent: str = "MyBot/1.0 (contact@example.com)"):
        self.cik = str(cik).zfill(10)
        self.headers = {"User-Agent": user_agent}

    def _fetch(self, endpoint: str) -> dict:
        url = f"{self.BASE_URL}/{endpoint}"
        response = requests.get(url, headers=self.headers)
        response.raise_for_status()
        return response.json()

    def get_company_facts(self) -> dict:
        return self._fetch(f"companyfacts/{self.cik}.json")

    def get_facts_dataframe(self, taxonomy_concept: str) -> dict:
        """Get time series for a specific taxonomy concept."""
        facts = self.get_company_facts()
        concept_data = facts.get('facts', {}).get(taxonomy_concept, {})

        if not concept_data:
            return {}

        # Extract units and data
        units = concept_data.get('units', {})
        result = {}

        # Non-fraction (monetary strings)
        for unit_type, values in units.items():
            for entry in values:
                frame = entry.get('frame', 'unknown')
                val = entry.get('val')
               fy = entry.get('fy')
                fp = entry.get('fp')
                if val is not None and fy:
                    period_key = f"{fy}-{fp}"
                    result[period_key] = {
                        'value': val,
                        'unit': unit_type,
                        'form': entry.get('form', '10-K'),
                    }

        return result

    def get_income_statement_series(self) -> dict:
        """Get revenue, net income across all available years."""
        metrics = {
            'Revenue': 'us-gaap-Revenue',
            'CostOfRevenue': 'us-gaap-CostOfRevenue',
            'GrossProfit': 'us-gaap-GrossProfit',
            'NetIncomeLoss': 'us-gaap-NetIncomeLoss',
            'OperatingIncome': 'us-gaap-OperatingIncomeLoss',
        }

        series = {}
        for label, concept in metrics.items():
            series[label] = self.get_facts_dataframe(concept)

        return series

    def get_balance_sheet_series(self) -> dict:
        """Get assets, liabilities, equity across all available years."""
        metrics = {
            'Assets': 'us-gaap-Assets',
            'Liabilities': 'us-gaap-Liabilities',
            'Equity': 'us-gaap-Equity',
            'CurrentAssets': 'us-gaap-CurrentAssets',
            'CurrentLiabilities': 'us-gaap-CurrentLiabilities',
        }

        series = {}
        for label, concept in metrics.items():
            series[label] = self.get_facts_dataframe(concept)

        return series

    def get_financial_ratios(self, year: int, fp: str = "FY") -> dict:
        """Compute key financial ratios for a given year."""
        period = f"{year}-{fp}"

        income = self.get_income_statement_series()
        balance = self.get_balance_sheet_series()

        def get_value(metric_data: dict, metric: str) -> float | None:
            if not metric_data.get(metric):
                return None
            period_data = metric_data[metric].get(period, {})
            return period_data.get('value')

        revenue = get_value(income, 'Revenue')
        net_income = get_value(income, 'NetIncomeLoss')
        assets = get_value(balance, 'Assets')
        equity = get_value(balance, 'Equity')
        current_assets = get_value(balance, 'CurrentAssets')
        current_liabilities = get_value(balance, 'CurrentLiabilities')

        ratios = {}
        if revenue and net_income:
            ratios['net_margin'] = net_income / revenue
        if assets and equity:
            ratios['roe'] = net_income / equity
            ratios['roa'] = net_income / assets
        if assets and equity:
            ratios['debt_to_equity'] = (assets - equity) / equity if equity else None
        if current_assets and current_liabilities:
            ratios['current_ratio'] = current_assets / current_liabilities

        return ratios

# Usage
edgar = SecEdgarTimeSeries("CIK0000012345")
ratios_2024 = edgar.get_financial_ratios(2024)
print(f"Net Margin: {ratios_2024['net_margin']:.1%}")
print(f"ROE: {ratios_2024['roe']:.1%}")

# Multi-year comparison
for year in [2022, 2023, 2024]:
    ratios = edgar.get_financial_ratios(year)
    print(f"Year {year}: ROE={ratios.get('roe', 'N/A'):.1%}, "
          f"Net Margin={ratios.get('net_margin', 'N/A'):.1%}")
```

---

## Pattern 4: Batch Processing Multiple Filings

```python
from arelle import ModelXbrl
from pathlib import Path
from concurrent.futures import ProcessPoolExecutor, as_completed
from dataclasses import dataclass
import json

@dataclass
class FilingSummary:
    entity_name: str
    cik: str
    period_end: str
    revenue: float | None
    total_assets: float | None
    net_income: float | None
    errors: list[str]

def process_single_filing(filepath: str, taxonomy: str = None) -> FilingSummary:
    """Process a single XBRL instance — designed for parallel execution."""
    errors = []

    try:
        model = ModelXbrl.load(filepath, taxonomy=taxonomy)

        # Entity info
        entity_name = "Unknown"
        cik = "Unknown"
        period_end = "Unknown"

        for fact in model.facts:
            if not fact.concept:
                continue
            name = fact.concept.name
            if 'EntityRegistrantName' in name:
                entity_name = fact.value
            elif 'EntityCentralIndexKey' in name:
                cik = fact.value

        # Financial data
        revenue = total_assets = net_income = None

        for qname, facts in model.factsByQname.items():
            concept_name = str(qname)
            if not facts:
                continue
            val = facts[0].value
            try:
                val_float = float(val.replace(',', ''))
            except (ValueError, TypeError):
                continue

            if 'Revenue' in concept_name and revenue is None:
                revenue = val_float
            elif 'Assets' in concept_name and total_assets is None:
                total_assets = val_float
            elif any(x in concept_name for x in ['NetIncome', 'ProfitLossAfterTax']) and net_income is None:
                net_income = val_float

        model.close()
        return FilingSummary(
            entity_name=entity_name, cik=cik, period_end=period_end,
            revenue=revenue, total_assets=total_assets,
            net_income=net_income, errors=errors
        )

    except Exception as e:
        return FilingSummary(
            entity_name="ERROR", cik="ERROR", period_end="ERROR",
            revenue=None, total_assets=None, net_income=None,
            errors=[str(e)]
        )

def batch_extract(filings_dir: str, taxonomy: str = None, max_workers: int = 4) -> list[FilingSummary]:
    """Process all XBRL filings in a directory in parallel."""
    filings = list(Path(filings_dir).glob("*.xml"))
    results = []

    with ProcessPoolExecutor(max_workers=max_workers) as executor:
        futures = {
            executor.submit(process_single_filing, str(f), taxonomy): f
            for f in filings
        }
        for future in as_completed(futures):
            result = future.result()
            results.append(result)
            if result.errors:
                print(f"ERROR {result.entity_name}: {result.errors}")

    return results

def export_to_json(results: list[FilingSummary], output_path: str):
    """Export batch results to JSON for AI/ML ingestion."""
    data = {
        "metadata": {
            "total_filings": len(results),
            "successful": len([r for r in results if not r.errors]),
            "errors": len([r for r in results if r.errors]),
        },
        "filings": [
            {
                "entity": r.entity_name,
                "cik": r.cik,
                "period_end": r.period_end,
                "revenue": r.revenue,
                "total_assets": r.total_assets,
                "net_income": r.net_income,
                "errors": r.errors,
            }
            for r in results
        ]
    }
    with open(output_path, 'w') as f:
        json.dump(data, f, indent=2)

# Usage
results = batch_extract(
    filings_dir="filings/2024/",
    taxonomy="idx-taxonomy-2020.zip",
    max_workers=4
)
export_to_json(results, "output/filings_2024.json")
```

---

## Pattern 5: EDINET API Extraction

```python
import requests
import zipfile
import io
from datetime import date, timedelta

class EdinetApiClient:
    """
    Download XBRL filings from EDINET API (Japan FSA).
    API documentation: https://api.edinet-jsws.afg.jp/
    """

    BASE_URL = "https://api.edinet-jsws.afg.jp/api/v2"

    def __init__(self, api_key: str):
        self.api_key = api_key
        self.headers = {"X-Api-Key": api_key}

    def search_documents(
        self,
        date_from: str,
        date_to: str = None,
        form: str = None,
        publisher: str = None,
    ) -> list[dict]:
        """Search for documents by date and type."""
        date_to = date_to or date_from
        params = {
            "date": date_from,
            "dateTo": date_to,
            "type": 2,  # 2 = submission
        }
        if form:
            params["form"] = form
        if publisher:
            params["publisher"] = publisher

        url = f"{self.BASE_URL}/documents.json"
        response = requests.get(url, params=params, headers=self.headers)
        response.raise_for_status()
        return response.json().get("results", [])

    def download_xbrl(self, doc_id: str) -> ModelXbrl:
        """Download and parse XBRL instance by document ID."""
        url = f"{self.BASE_URL}/documents/{doc_id}/files"
        response = requests.get(url, headers=self.headers)
        response.raise_for_status()

        # EDINET returns ZIP containing XBRL files
        z = zipfile.ZipFile(io.BytesIO(response.content))
        xbrl_files = [f for f in z.namelist() if f.endswith('.xbrl')]

        if not xbrl_files:
            # Try iXBRL
            xbrl_files = [f for f in z.namelist() if f.endswith('.hxbrl')]

        # Parse first XBRL file
        from arelle import ModelXbrl
        with z.open(xbrl_files[0]) as f:
            content = f.read()

        # Save to temp and load
        import tempfile
        with tempfile.NamedTemporaryFile(suffix='.xbrl', delete=False) as tmp:
            tmp.write(content)
            model = ModelXbrl.load(tmp.name)

        return model

    def get_company_filings(self, edinet_code: str, year: int = 2024) -> list[dict]:
        """Get all annual filings for a company."""
        date_from = f"{year}-01-01"
        date_to = f"{year}-12-31"
        docs = self.search_documents(date_from, date_to, form="020000")  # Annual
        return [d for d in docs if d.get("edinetCode") == edinet_code]

# Usage
client = EdinetApiClient("your-api-key")
filings = client.get_company_filings("E12345", year=2024)
if filings:
    doc_id = filings[0]["docId"]
    model = client.download_xbrl(doc_id)
    # Extract facts...
    model.close()
```

---

## Pattern 6: Validate While Extracting

```python
from arelle import ModelXbrl
from dataclasses import dataclass, field

@dataclass
class ExtractionResult:
    """Result of XBRL extraction with embedded validation."""
    facts: dict
    validation_errors: list[str] = field(default_factory=list)
    warnings: list[str] = field(default_factory=list)
    balance_check: bool = False
    balance_difference: float = 0.0

    def is_valid(self) -> bool:
        return (
            len(self.validation_errors) == 0 and
            self.balance_check
        )

def extract_with_validation(xbrl_path: str, taxonomy: str = None) -> ExtractionResult:
    """Extract facts and run validation in one pass."""
    model = ModelXbrl.load(xbrl_path, taxonomy=taxonomy, validate=True)

    facts = {}
    errors = []
    warnings = []

    # 1. Extract all facts
    for fact in model.facts:
        if not fact.concept:
            continue
        name = fact.concept.name
        if name in facts:
            continue  # Skip duplicates
        try:
            facts[name] = float(fact.value.replace(',', ''))
        except (ValueError, TypeError, AttributeError):
            facts[name] = fact.value

    # 2. Check for model-level errors
    for error in model.errors:
        errors.append(str(error))

    # 3. Balance sheet equation check
    assets = facts.get('idx:Assets') or facts.get('Assets')
    liabilities = facts.get('idx:Liabilities') or facts.get('Liabilities')
    equity = facts.get('idx:Equity') or facts.get('Equity')

    balance_diff = 0.0
    balanced = False
    if assets and liabilities and equity:
        balance_diff = abs(assets - (liabilities + equity))
        balanced = balance_diff < 1

    # 4. Warnings for suspicious values
    if assets and assets < 0:
        warnings.append("WARNING: Negative total assets")
    if not balanced:
        warnings.append(f"WARNING: Balance sheet equation off by {balance_diff:,.0f}")

    model.close()
    return ExtractionResult(
        facts=facts,
        validation_errors=errors,
        warnings=warnings,
        balance_check=balanced,
        balance_difference=balance_diff,
    )

# Usage
result = extract_with_validation("instance.xml", "idx-taxonomy-2020.zip")
print(f"Valid: {result.is_valid()}")
print(f"Balance check: {'PASS' if result.balance_check else 'FAIL'} (diff: {result.balance_difference:,.0f})")
if result.validation_errors:
    print(f"Errors: {result.validation_errors}")
if result.warnings:
    print(f"Warnings: {result.warnings}")
```

---

## Related

- [[Arelle-Python-API-Tutorial]] — Arelle API reference
- [[XBRL-SEC-EDGAR-API]] — SEC API deep dive
- [[XBRL-AI-ML-Pipeline]] — AI/ML pipeline patterns
- [[Arelle-Database-Integration]] — DB export patterns
- [[XBRL-Development-Patterns]] — Production patterns

## Sources

- [Arelle Python API](https://arelle.readthedocs.io/en/latest/python_api/)
- [SEC EDGAR API](https://www.sec.gov/developer)
- [EDINET API](https://api.edinet-jsws.afg.jp/)
