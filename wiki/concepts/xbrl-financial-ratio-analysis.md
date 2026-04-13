---
title: XBRL Financial Ratio Analysis — Computation, Benchmarks, and AI Applications
date: 2026-04-13
tags: [xbrl, financial-ratios, analysis, computation, benchmarks, python, development, profitability, leverage, liquidity]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-Data-Extraction-Patterns], [XBRL-AI-ML-Pipeline], [XBRL-SEC-EDGAR-API]]
---

# XBRL Financial Ratio Analysis — Computation, Benchmarks, and AI Applications

**Summary:** XBRL menyediakan structured data yang ideal untuk automated financial ratio computation. Dari basic ratios (ROE, ROA, current ratio) ke advanced metrics (Altman Z-score, interest coverage, EBIT margin), semua dapat di-compute dari XBRL facts. Aplikasi: fundamental screening (stock screener), peer comparison, credit risk assessment, dan AI-driven financial analysis pipelines.

---

## Ratio Categories

```
FINANCIAL RATIO TAXONOMY:
│
├── 1. Profitability Ratios
│   ├── Gross Margin = (Revenue - COGS) / Revenue
│   ├── Operating Margin = Operating Income / Revenue
│   ├── Net Margin = Net Income / Revenue
│   ├── ROE = Net Income / Shareholders' Equity
│   ├── ROA = Net Income / Total Assets
│   ├── ROIC = NOPAT / Invested Capital
│   └── EBITDA Margin = EBITDA / Revenue
│
├── 2. Liquidity Ratios
│   ├── Current Ratio = Current Assets / Current Liabilities
│   ├── Quick Ratio = (Current Assets - Inventory) / Current Liabilities
│   ├── Cash Ratio = Cash / Current Liabilities
│   ├── Working Capital = Current Assets - Current Liabilities
│   └── Defensive Interval = (Cash + Receivables) / Daily Operating Expenses
│
├── 3. Leverage / Solvency Ratios
│   ├── Debt-to-Equity = Total Debt / Shareholders' Equity
│   ├── Debt-to-Assets = Total Debt / Total Assets
│   ├── Interest Coverage = EBIT / Interest Expense
│   ├── Net Debt / EBITDA = (Total Debt - Cash) / EBITDA
│   └── Financial Leverage = Total Assets / Total Equity
│
├── 4. Efficiency / Activity Ratios
│   ├── Asset Turnover = Revenue / Total Assets
│   ├── Inventory Turnover = COGS / Inventory
│   ├── Receivables Turnover = Revenue / Trade Receivables
│   ├── Days Sales Outstanding (DSO) = 365 × Receivables / Revenue
│   ├── Days Inventory Outstanding (DIO) = 365 × Inventory / COGS
│   └── Payables Period = 365 × Payables / COGS
│
├── 5. Valuation Ratios
│   ├── P/E = Market Cap / Net Income
│   ├── P/B = Market Cap / Book Value
│   ├── EV/EBITDA = Enterprise Value / EBITDA
│   └── Price/Revenue = Market Cap / Revenue
│
└── 6. Altman Z-Score (Bankruptcy Prediction)
    ├── Z = 1.2×X1 + 1.4×X2 + 3.3×X3 + 0.6×X4 + 1.0×X5
    ├── X1 = Working Capital / Total Assets
    ├── X2 = Retained Earnings / Total Assets
    ├── X3 = EBIT / Total Assets
    ├── X4 = Equity / Total Liabilities
    └── X5 = Sales / Total Assets
```

---

## XBRL Ratio Computation Engine

### Core Computation Class

```python
"""
XBRL Financial Ratio Engine
Computes financial ratios from XBRL instance documents.
Designed for both single-instance and batch processing.
"""
from dataclasses import dataclass
from typing import Optional
from datetime import datetime

@dataclass
class RatioResult:
    name: str
    value: float
    benchmark: Optional[float] = None
    status: str  # "OK", "WARNING", "CRITICAL"
    details: str = ""

@dataclass
class RatioReport:
    company: str
    period: str
    ratios: list[RatioResult]
    overall_score: float
    flags: list[str]

class XBRLRatioEngine:
    """
    Compute financial ratios from XBRL facts.
    Supports both IDX (Indonesian) and US GAAP taxonomies.
    """

    # IDX concept mappings
    IDX_CONCEPTS = {
        'revenue': ['idx:Revenue', 'Revenue', 'idx:RevenueFromContractWithCustomerExcludingAssessedTax'],
        'cost_of_revenue': ['idx:CostOfRevenue', 'CostOfRevenue'],
        'gross_profit': ['idx:GrossProfit', 'GrossProfit', 'idx:ProfitLossFromOperatingActivities'],
        'operating_income': ['idx:OperatingProfitLoss', 'OperatingProfitLoss', 'OperatingIncome'],
        'net_income': ['idx:ProfitLossAfterTax', 'ProfitLossAfterTax', 'idx:ProfitLossAttributableToOwnerOfParent'],
        'ebit': ['idx:OperatingProfitLoss', 'OperatingProfitLoss'],  # approximation
        'ebitda': ['idx:OperatingProfitLoss', 'OperatingProfitLoss'],  # approximation (no depreciation in IDX)
        'total_assets': ['idx:Assets', 'Assets'],
        'current_assets': ['idx:CurrentAssets', 'CurrentAssets'],
        'non_current_assets': ['idx:NoncurrentAssets', 'NoncurrentAssets'],
        'total_liabilities': ['idx:Liabilities', 'Liabilities'],
        'current_liabilities': ['idx:CurrentLiabilities', 'CurrentLiabilities'],
        'equity': ['idx:Equity', 'Equity'],
        'total_debt': ['idx:FinancialLiabilities', 'FinancialLiabilities',
                       'idx:Liabilities', 'Liabilities'],  # approximation
        'cash': ['idx:CashAndCashEquivalents', 'CashAndCashEquivalents'],
        'inventory': ['idx:Inventory', 'Inventory'],
        'trade_receivables': ['idx:TradeReceivablesThirdParties', 'TradeReceivablesThirdParties'],
        'trade_payables': ['idx:TradePayablesThirdParties', 'TradePayablesThirdParties'],
        'interest_expense': ['idx:FinanceCosts', 'FinanceCosts', 'idx:InterestExpense'],
        'tax_expense': ['idx:TaxExpense', 'TaxExpense'],
        'working_capital': None,  # computed
        'retained_earnings': ['idx:RetainedEarnings', 'RetainedEarnings'],
        'market_cap': None,  # not in XBRL, needs external data
    }

    # US GAAP concept mappings (for SEC filings)
    US_GAAP_CONCEPTS = {
        'revenue': ['us-gaap-Revenue', 'RevenueFromContractWithCustomerExcludingAssessedTax'],
        'cost_of_revenue': ['us-gaap-CostOfRevenue'],
        'gross_profit': ['us-gaap-GrossProfit'],
        'net_income': ['us-gaap-NetIncomeLoss'],
        'operating_income': ['us-gaap-OperatingIncomeLoss'],
        'total_assets': ['us-gaap-Assets'],
        'current_assets': ['us-gaap-CurrentAssets'],
        'total_liabilities': ['us-gaap-Liabilities'],
        'current_liabilities': ['us-gaap-CurrentLiabilities'],
        'equity': ['us-gaap-Equity'],
        'cash': ['us-gaap-CashAndCashEquivalentsAtCarryingValue'],
        'inventory': ['us-gaap-InventoryNet'],
        'interest_expense': ['us-gaap-InterestExpense'],
    }

    # Default benchmarks (Indonesian industry averages)
    IDX_BENCHMARKS = {
        'gross_margin': 0.30,
        'operating_margin': 0.15,
        'net_margin': 0.08,
        'roe': 0.15,
        'roa': 0.05,
        'current_ratio': 1.5,
        'quick_ratio': 1.0,
        'debt_to_equity': 1.0,
        'interest_coverage': 3.0,
    }

    def __init__(self, model, concept_map: dict = None):
        self.model = model
        self.concepts = concept_map or self.IDX_CONCEPTS
        self._values = {}  # cached fact values

    def _get_value(self, concept_names: list) -> Optional[float]:
        """Get float value for first matching concept."""
        if concept_names in self._values:
            return self._values[concept_names]

        for name in concept_names:
            qname = f"idx:{name}" if not name.startswith(('idx:', 'us-gaap:')) else name
            facts = list(self.model.factsByQname.get(qname, []))
            if facts:
                try:
                    val = float(str(facts[0].value).replace(',', ''))
                    self._values[concept_names] = val
                    return val
                except (ValueError, TypeError):
                    continue
        return None

    def get_values(self) -> dict[str, float]:
        """Get all available values from XBRL."""
        values = {}
        for key, concept_names in self.concepts.items():
            if concept_names is None:  # computed fields
                if key == 'working_capital':
                    ca = self._get_value(self.concepts['current_assets'])
                    cl = self._get_value(self.concepts['current_liabilities'])
                    if ca and cl:
                        values['working_capital'] = ca - cl
            else:
                val = self._get_value(concept_names)
                if val is not None:
                    values[key] = val
        return values

    # ---- Profitability Ratios ----

    def gross_margin(self) -> RatioResult:
        revenue = self._get_value(self.concepts['revenue'])
        gross_profit = self._get_value(self.concepts['gross_profit'])
        if revenue and gross_profit and revenue != 0:
            value = (gross_profit / revenue)
            return RatioResult(
                name="Gross Margin",
                value=value,
                benchmark=self.IDX_BENCHMARKS.get('gross_margin'),
                status="OK" if value > 0.2 else "WARNING" if value > 0 else "CRITICAL",
                details=f"({gross_profit:,.0f} / {revenue:,.0f})"
            )
        return RatioResult(name="Gross Margin", value=0, status="N/A", details="Missing revenue or gross profit")

    def net_margin(self) -> RatioResult:
        revenue = self._get_value(self.concepts['revenue'])
        net_income = self._get_value(self.concepts['net_income'])
        if revenue and net_income and revenue != 0:
            value = net_income / revenue
            return RatioResult(
                name="Net Margin",
                value=value,
                benchmark=self.IDX_BENCHMARKS.get('net_margin'),
                status="OK" if value > 0.05 else "WARNING" if value > 0 else "CRITICAL",
                details=f"({net_income:,.0f} / {revenue:,.0f})"
            )
        return RatioResult(name="Net Margin", value=0, status="N/A", details="Missing data")

    def roe(self) -> RatioResult:
        equity = self._get_value(self.concepts['equity'])
        net_income = self._get_value(self.concepts['net_income'])
        if equity and net_income and equity != 0:
            value = net_income / equity
            return RatioResult(
                name="ROE",
                value=value,
                benchmark=self.IDX_BENCHMARKS.get('roe'),
                status="OK" if value > 0.10 else "WARNING" if value > 0 else "CRITICAL",
                details=f"({net_income:,.0f} / {equity:,.0f})"
            )
        return RatioResult(name="ROE", value=0, status="N/A", details="Missing equity or net income")

    def roa(self) -> RatioResult:
        assets = self._get_value(self.concepts['total_assets'])
        net_income = self._get_value(self.concepts['net_income'])
        if assets and net_income and assets != 0:
            value = net_income / assets
            return RatioResult(
                name="ROA",
                value=value,
                benchmark=self.IDX_BENCHMARKS.get('roa'),
                status="OK" if value > 0.03 else "WARNING" if value > 0 else "CRITICAL",
                details=f"({net_income:,.0f} / {assets:,.0f})"
            )
        return RatioResult(name="ROA", value=0, status="N/A", details="Missing data")

    # ---- Liquidity Ratios ----

    def current_ratio(self) -> RatioResult:
        ca = self._get_value(self.concepts['current_assets'])
        cl = self._get_value(self.concepts['current_liabilities'])
        if ca and cl and cl != 0:
            value = ca / cl
            return RatioResult(
                name="Current Ratio",
                value=value,
                benchmark=self.IDX_BENCHMARKS.get('current_ratio'),
                status="OK" if value > 1.2 else "WARNING" if value > 1.0 else "CRITICAL",
                details=f"({ca:,.0f} / {cl:,.0f})"
            )
        return RatioResult(name="Current Ratio", value=0, status="N/A", details="Missing current assets or liabilities")

    def quick_ratio(self) -> RatioResult:
        ca = self._get_value(self.concepts['current_assets'])
        inventory = self._get_value(self.concepts['inventory'])
        cl = self._get_value(self.concepts['current_liabilities'])
        if ca and cl and cl != 0:
            quick_assets = ca - (inventory or 0)
            value = quick_assets / cl
            return RatioResult(
                name="Quick Ratio",
                value=value,
                benchmark=self.IDX_BENCHMARKS.get('quick_ratio'),
                status="OK" if value > 0.8 else "WARNING" if value > 0.5 else "CRITICAL",
                details=f"(CA {ca:,.0f} - Inv {inventory or 0:,.0f}) / CL {cl:,.0f}"
            )
        return RatioResult(name="Quick Ratio", value=0, status="N/A", details="Missing data")

    # ---- Leverage Ratios ----

    def debt_to_equity(self) -> RatioResult:
        equity = self._get_value(self.concepts['equity'])
        debt = self._get_value(self.concepts['total_debt'])
        if equity and debt and equity != 0:
            value = debt / equity
            return RatioResult(
                name="Debt-to-Equity",
                value=value,
                benchmark=self.IDX_BENCHMARKS.get('debt_to_equity'),
                status="OK" if value < 1.5 else "WARNING" if value < 2.5 else "CRITICAL",
                details=f"({debt:,.0f} / {equity:,.0f})"
            )
        return RatioResult(name="Debt-to-Equity", value=0, status="N/A", details="Missing data")

    def interest_coverage(self) -> RatioResult:
        ebit = self._get_value(self.concepts['ebit'])
        interest = self._get_value(self.concepts['interest_expense'])
        if ebit and interest and interest != 0:
            value = ebit / abs(interest)
            return RatioResult(
                name="Interest Coverage",
                value=value,
                benchmark=self.IDX_BENCHMARKS.get('interest_coverage'),
                status="OK" if value > 4 else "WARNING" if value > 2 else "CRITICAL",
                details=f"({ebit:,.0f} / {abs(interest):,.0f})"
            )
        return RatioResult(name="Interest Coverage", value=0, status="N/A", details="Missing EBIT or interest expense")

    # ---- Altman Z-Score ----

    def altman_z_score(self) -> RatioResult:
        """
        Altman Z-Score for emerging markets (Indonesia适用).
        Z' = 3.25 + 6.56×X1 + 6.72×X2 + 5.24×X3 + 6.43×X4
        where:
            X1 = Working Capital / Total Assets
            X2 = Retained Earnings / Total Assets
            X3 = EBIT / Total Assets
            X4 = Equity / Total Liabilities
        """
        total_assets = self._get_value(self.concepts['total_assets'])
        equity = self._get_value(self.concepts['equity'])
        current_assets = self._get_value(self.concepts['current_assets'])
        current_liabilities = self._get_value(self.concepts['current_liabilities'])
        retained_earnings = self._get_value(self.concepts['retained_earnings'])
        ebit = self._get_value(self.concepts['ebit'])
        revenue = self._get_value(self.concepts['revenue'])
        total_liabilities = self._get_value(self.concepts['total_debt'])  # approximation

        if not all([total_assets, equity, current_assets, current_liabilities, total_liabilities]):
            return RatioResult(name="Altman Z-Score", value=0, status="N/A", details="Insufficient data")

        # Calculate components
        x1 = (current_assets - current_liabilities) / total_assets if total_assets else 0
        x2 = (retained_earnings or 0) / total_assets if total_assets else 0
        x3 = (ebit or 0) / total_assets if total_assets else 0
        x4 = equity / total_liabilities if total_liabilities else 0

        # Altman Z-Score for emerging markets
        z = 3.25 + 6.56 * x1 + 6.72 * x2 + 5.24 * x3 + 6.43 * x4

        status = "OK" if z > 2.6 else "WARNING" if z > 1.1 else "CRITICAL"
        details = f"X1={x1:.3f}, X2={x2:.3f}, X3={x3:.3f}, X4={x4:.3f}"

        return RatioResult(name="Altman Z-Score", value=z, status=status, details=details)

    # ---- Full Report ----

    def generate_report(self) -> RatioReport:
        """Generate comprehensive ratio report."""
        ratios = [
            self.gross_margin(),
            self.net_margin(),
            self.roe(),
            self.roa(),
            self.current_ratio(),
            self.quick_ratio(),
            self.debt_to_equity(),
            self.interest_coverage(),
            self.altman_z_score(),
        ]

        # Calculate overall score (0-100)
        score_map = {"OK": 100, "WARNING": 60, "CRITICAL": 20, "N/A": 50}
        valid_ratios = [r for r in ratios if r.status != "N/A"]
        overall_score = sum(score_map[r.status] for r in valid_ratios) / len(valid_ratios) if valid_ratios else 50

        # Collect flags
        flags = [f"{r.name}: {r.status}" for r in ratios if r.status in ("WARNING", "CRITICAL")]

        return RatioReport(
            company="Unknown",
            period="Unknown",
            ratios=ratios,
            overall_score=overall_score,
            flags=flags,
        )

# Usage
from arelle import ModelXbrl

model = ModelXbrl.load("BBCA-2024.xbrl", taxonomy="idx-taxonomy-2020.zip")
engine = XBRLRatioEngine(model)
report = engine.generate_report()

print(f"Overall Score: {report.overall_score:.1f}/100")
for r in report.ratios:
    print(f"  {r.name}: {r.value:.2f} [{r.status}] {r.details}")
if report.flags:
    print("FLAGS:")
    for f in report.flags:
        print(f"  - {f}")

model.close()
```

---

## Batch Ratio Screening

```python
"""
Screen Indonesian companies by financial ratios.
Use case: filter stocks by ROE > 15%, Debt/Equity < 1.0, Current Ratio > 1.5
"""
from arelle import ModelXbrl
from pathlib import Path
from dataclasses import dataclass
from typing import Optional

@dataclass
class CompanyScreen:
    ticker: str
    period: str
    roe: float
    debt_to_equity: float
    current_ratio: float
    net_margin: float
    score: float
    pass_filters: bool

def screen_companies(
    filings_dir: str,
    taxonomy: str,
    filters: dict
) -> list[CompanyScreen]:
    """
    Screen all XBRL filings against ratio filters.

    filters example:
        {
            'min_roe': 0.15,
            'max_debt_to_equity': 1.0,
            'min_current_ratio': 1.5,
            'min_net_margin': 0.05,
        }
    """
    results = []
    filings = list(Path(filings_dir).glob("*.xml"))

    for filing in filings:
        try:
            model = ModelXbrl.load(str(filing), taxonomy=taxonomy)
            engine = XBRLRatioEngine(model)
            report = engine.generate_report()

            # Extract specific values
            roe = next((r.value for r in report.ratios if r.name == "ROE"), 0)
            de = next((r.value for r in report.ratios if r.name == "Debt-to-Equity"), 0)
            cr = next((r.value for r in report.ratios if r.name == "Current Ratio"), 0)
            nm = next((r.value for r in report.ratios if r.name == "Net Margin"), 0)

            # Check filters
            pass_filters = True
            if 'min_roe' in filters and roe < filters['min_roe']:
                pass_filters = False
            if 'max_debt_to_equity' in filters and de > filters['max_debt_to_equity']:
                pass_filters = False
            if 'min_current_ratio' in filters and cr < filters['min_current_ratio']:
                pass_filters = False
            if 'min_net_margin' in filters and nm < filters['min_net_margin']:
                pass_filters = False

            # Extract ticker from filename
            ticker = filing.stem.split('-')[0]

            results.append(CompanyScreen(
                ticker=ticker,
                period="2024",
                roe=roe,
                debt_to_equity=de,
                current_ratio=cr,
                net_margin=nm,
                score=report.overall_score,
                pass_filters=pass_filters,
            ))

            model.close()

        except Exception as e:
            print(f"Error processing {filing}: {e}")
            continue

    # Sort by score
    results.sort(key=lambda x: x.score, reverse=True)
    return results

# Usage
results = screen_companies(
    filings_dir="filings/idx-2024/",
    taxonomy="idx-taxonomy-2020.zip",
    filters={
        'min_roe': 0.15,
        'max_debt_to_equity': 1.0,
        'min_current_ratio': 1.5,
        'min_net_margin': 0.05,
    }
)

print("COMPANIES PASSING FILTERS:")
for r in results:
    if r.pass_filters:
        print(f"  {r.ticker}: ROE={r.roe:.1%}, D/E={r.debt_to_equity:.2f}, "
              f"CR={r.current_ratio:.2f}, Score={r.score:.0f}")
```

---

## Multi-Year Trend Analysis

```python
"""
Analyze financial ratio trends across multiple years.
Use case: Identify companies with improving profitability or deteriorating leverage.
"""
from collections import defaultdict
import json

def analyze_ratio_trends(
    multi_year_dir: str,
    company_ticker: str,
    ratio_name: str
) -> dict:
    """
    Track a specific ratio across multiple years for one company.

    Args:
        multi_year_dir: Directory with yearly XBRL filings
        company_ticker: e.g., "BBCA", "SMGR"
        ratio_name: "roe", "net_margin", "current_ratio", etc.
    """
    from arelle import ModelXbrl

    yearly_ratios = {}

    for year_dir in sorted(Path(multi_year_dir).glob(f"{company_ticker}-*")):
        year = year_dir.name.split('-')[1]  # e.g., "2022", "2023"
        instance_file = list(year_dir.glob("*.xml"))

        if not instance_file:
            continue

        try:
            model = ModelXbrl.load(str(instance_file[0]))
            engine = XBRLRatioEngine(model)

            # Get the specific ratio
            ratio_method = getattr(engine, ratio_name, None)
            if ratio_method:
                result = ratio_method()
                yearly_ratios[year] = {
                    'value': result.value,
                    'status': result.status,
                    'benchmark': result.benchmark,
                }

            model.close()

        except Exception as e:
            print(f"Error processing {year_dir}: {e}")
            continue

    # Calculate trends
    years = sorted(yearly_ratios.keys())
    if len(years) >= 2:
        first = yearly_ratios[years[0]]['value']
        last = yearly_ratios[years[-1]]['value']
        change = last - first
        cagr = (last / first) ** (1 / (len(years) - 1)) - 1 if first > 0 else 0

        trend_direction = "IMPROVING" if change > 0 else "DETERIORATING"
        if abs(change) < 0.02:
            trend_direction = "STABLE"
    else:
        change = cagr = 0
        trend_direction = "INSUFFICIENT DATA"

    return {
        'ticker': company_ticker,
        'ratio': ratio_name,
        'yearly_values': yearly_ratios,
        'trend': trend_direction,
        'total_change': change,
        'cagr': cagr,
    }

# Usage
trend = analyze_ratio_trends(
    multi_year_dir="filings/bbca/",
    company_ticker="BBCA",
    ratio_name="net_margin"
)

print(f"BBCA Net Margin Trend: {trend['trend']}")
print(f"  Total change: {trend['total_change']:+.1%}")
print(f"  CAGR: {trend['cagr']:+.1%}")
for year, data in trend['yearly_values'].items():
    print(f"  {year}: {data['value']:.1%} [{data['status']}]")
```

---

## Related

- [[XBRL-Data-Extraction-Patterns]] — Extraction code patterns
- [[XBRL-SEC-EDGAR-API]] — SEC API for multi-year data
- [[XBRL-AI-ML-Pipeline]] — AI/ML pipeline using ratios
- [[Indonesia-Stock-Exchange-IDX]] — IDX context

## Sources

- [Financial Ratio Analysis](https://www.investopedia.com/financial-ratios-4689817)
- [Altman Z-Score](https://www.investopedia.com/terms/a/altmanzscore.asp)
- [IFRS Standards](https://www.ifrs.org/)