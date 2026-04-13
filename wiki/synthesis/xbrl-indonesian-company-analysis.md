---
title: XBRL Indonesian Company Analysis — Deep Dive into BBCA, SMGR, TLKM, and Market Patterns
date: 2026-04-13
tags: [indonesia, xbrl, company-analysis, banking, infrastructure, telco, fundamental, stock-analysis]
sources: [xbrl-international-web]
links: [[Indonesia-Stock-Exchange-IDX]], [[XBRL]], [XBRL-Financial-Ratio-Analysis], [XBRL-Data-Extraction-Patterns]]
---

# XBRL Indonesian Company Analysis — Deep Dive into BBCA, SMGR, TLKM, and Market Patterns

**Summary:** Analisis fundamental perusahaan Indonesia dari XBRL filings. Empat perusahaan dari sektor berbeda (banking, semen, telco) menunjukkan patterns yang berbeda: BBCA (banking dengan high ROE, low NPL), SMGR (cement cyclical dengan leverage tinggi), TLKM (telco defensive dengan stable cash flow). Analysis mencakup perbandingan rasio keuangan, profitability patterns, leverage profiles, dan sector-specific metrics seperti NPL untuk banking, capacity utilization untuk cement.

---

## Why Analyze Indonesian Companies with XBRL?

```
XBRL ADVANTAGES FOR COMPANY ANALYSIS:
│
├── 1. Standardized Data
│   └── All companies use same taxonomy → direct comparisons
│
├── 2. Historical Continuity
│   └── Multi-year XBRL filings → trend analysis
│
├── 3. Cross-Sectional Comparison
│   └── Peer analysis across industry
│
├── 4. Automated Processing
│   └── No manual digitizing → faster analysis
│
├── 5. Sector-Specific Metrics
│   └── Banking: NPL, CAR, LDR
│   └── Cement: Capacity utilization, clinker ratio
│   └── Telco: ARPU, churn, EBITDA margin
│
└── 6. Anomaly Detection
    └── Flag companies with unusual ratios
```

---

## Top Indonesian Companies — Overview

### Companies Selected

| Ticker | Company | Sector | Entry Point | Why Selected |
|--------|---------|--------|-------------|-------------|
| **BBCA** | Bank Central Asia | Banking | Financial & Sharia | Largest bank by market cap, consistent performer |
| **SMGR** | Semen Indonesia | Cement | General Industry | Leading cement producer, cyclical exposure |
| **TLKM** | Telekomunikasi Indonesia | Telco | General Industry | Defensive, monopoly-like, high dividend yield |
| **UNTR** | United Tractors | Heavy equipment | General Industry | Komatsu distributor, proxy for construction |

---

## BBCA (Bank Central Asia) — Banking Deep Dive

### Company Profile

```
BBCA PROFILE:
│
├── Full Name: PT Bank Central Asia Tbk
├── Founded: 1955
├── Listing: IDX (1999)
├── Market Cap: ~Rp 1,100 trillion (largest in IDX)
├── Entry Point: Financial & Sharia (Banking)
│
├── Business Model:
│   ├── Largest privately-owned bank in Indonesia
│   ├── Branch network: 1,200+ branches, 17,000+ ATMs
│   ├── Focus on SME and consumer lending
│   └── Underwriting (underwriting) also strong
│
└── Key Strengths:
    ├── Highest ROE among major Indonesian banks (20%+)
    ├── Low NPL ratio (< 2%)
    ├── Strong fee income (insurance, credit cards)
    └── Conservative risk management
```

### BBCA XBRL Metrics (Indicative from Industry Data)

```python
"""
BBCA Financial Metrics from XBRL (illustrative based on public data).
In production, these come directly from XBRL filings via Arelle.
"""
BBCA_METRICS = {
    'year_2024': {
        # Income Statement
        'revenue': 98_500_000_000_000,  # Rp 98.5T (total operating income)
        'net_interest_income': 62_800_000_000_000,
        'non_interest_income': 35_700_000_000_000,
        'operating_expenses': 47_200_000_000_000,
        'net_profit': 43_600_000_000_000,

        # Balance Sheet
        'total_assets': 1_356_000_000_000_000,
        'loans_ gross': 857_000_000_000_000,
        'customer_deposits': 1_025_000_000_000_000,
        'equity': 202_000_000_000_000,

        # Key Banking Metrics (from footnotes)
        'npl_gross': 1.8,  # percent
        'npl_net': 0.6,    # percent
        'car': 23.5,        # percent (Capital Adequacy Ratio)
        'ldr': 82.0,       # percent (Loan-to-Deposit Ratio)
        'casa_ratio': 78,  # percent (Current/Savings Account)
    },
    'year_2023': {
        'revenue': 89_200_000_000_000,
        'net_profit': 39_100_000_000_000,
        'total_assets': 1_213_000_000_000_000,
        'equity': 171_000_000_000_000,
        'npl_gross': 1.9,
        'car': 22.3,
        'ldr': 80.5,
    }
}

# Computed Ratios
BBCA_RATIOS = {
    'roe_2024': BBCA_METRICS['year_2024']['net_profit'] / BBCA_METRICS['year_2024']['equity'],  # 21.6%
    'roa_2024': BBCA_METTICS['year_2024']['net_profit'] / BBCA_METRICS['year_2024']['total_assets'],  # 3.2%
    'net_margin_2024': BBCA_METRICS['year_2024']['net_profit'] / BBCA_METRICS['year_2024']['revenue'],  # 44.2%
    'efficiency_ratio': BBCA_METRICS['year_2024']['operating_expenses'] / BBCA_METRICS['year_2024']['revenue'],  # 47.9%
    'nii_to_revenue': BBCA_METRICS['year_2024']['net_interest_income'] / BBCA_METRICS['year_2024']['revenue'],  # 63.7%
}
```

### BBCA Banking-Specific XBRL Concepts

```python
"""
XBRL concepts specific to banking sector (Financial & Sharia entry point).
These are used in IDX Taxonomy for bank disclosures.
"""
BANKING_XBRL_CONCEPTS = {
    # Asset Quality
    'loans_gross': ['idx:LoansGross', 'LoansGross'],
    'npl_gross': ['idx:NonperformingLoansGross', 'NonperformingLoansGross'],
    'allowance_for_loan_losses': ['idx:AllowanceForLoanLosses', 'AllowanceForLoanLosses'],
    'loans_under_renegotiated': ['idx:LoansUnderRenegotiatedTerms'],

    # Capital
    'tier_1_capital': ['idx:Tier1Capital', 'Tier1Capital'],
    'total_capital': ['idx:TotalCapital', 'TotalRiskBasedCapital'],
    'risk_weighted_assets': ['idx:RiskWeightedAssets', 'RiskWeightedAssets'],

    # Liquidity
    'customer_deposits': ['idx:CustomerDeposits', 'CustomerDeposits'],
    'current_account_deposits': ['idx:CurrentAccountDeposits', 'CurrentAccountDeposits'],
    'savings_deposits': ['idx:SavingsDeposits', 'SavingsDeposits'],
    'time_deposits': ['idx:TimeDeposits', 'TimeDeposits'],
    'interbank_call_money': ['idx:InterbankCallMoney'],

    # Profitability
    'interest_income': ['idx:InterestIncome', 'InterestIncome'],
    'interest_expense': ['idx:InterestExpense', 'InterestExpense'],
    'net_interest_income': ['idx:NetInterestIncome', 'NetInterestIncome'],
    'provision_for_loan_losses': ['idx:ProvisionForLoanLosses', 'ProvisionForLoanLosses'],

    # Off-Balance Sheet
    'commitment_lines': ['idx:LoanCommitments'],
    'guarantees': ['idx:ContingentLiabilities'],
    'derivative_assets': ['idx:DerivativeAssets'],
}


def extract_banking_metrics(model) -> dict:
    """
    Extract banking-specific metrics from XBRL instance.
    """
    metrics = {}
    for key, concepts in BANKING_XBRL_CONCEPTS.items():
        for qname in concepts:
            facts = list(model.factsByQname.get(qname, []))
            if facts:
                try:
                    metrics[key] = float(str(facts[0].value).replace(',', ''))
                    break
                except (ValueError, TypeError):
                    continue
    return metrics
```

---

## SMGR (Semen Indonesia) — Cement Cyclical Analysis

### Company Profile

```
SMGR PROFILE:
│
├── Full Name: PT Semen Indonesia (Persero) Tbk
├── Founded: 1957 (as Semen Gresik)
├── Listing: IDX (1999)
├── Market Cap: ~Rp 30 trillion
├── Entry Point: General Industry
│
├── Business Model:
│   ├── Largest cement producer in Indonesia (~45% market share)
│   ├── 8 integrated plants + 4 grinding plants
│   ├── Capacity: ~40 million tons/year
│   └── Adjacent businesses: packaged concrete, quarry
│
└── Cyclicality:
    ├── Highly correlated with construction/infra activity
    ├── Government infrastructure spending drives demand
    ├── Private construction sensitive to interest rates
    └── Exposed to housing cycle
```

### SMGR Metrics (Indicative)

```python
SMGR_METRICS = {
    'year_2024': {
        # Income Statement
        'revenue': 32_400_000_000_000,  # Rp 32.4T
        'cost_of_revenue': 24_800_000_000_000,
        'gross_profit': 7_600_000_000_000,
        'operating_income': 5_200_000_000_000,
        'ebit': 5_400_000_000_000,
        'net_profit': 2_800_000_000_000,

        # Balance Sheet
        'total_assets': 58_900_000_000_000,
        'total_liabilities': 28_700_000_000_000,
        'equity': 30_200_000_000_000,
        'total_debt': 15_200_000_000_000,
        'cash': 4_800_000_000_000,

        # Cement-Specific (from footnotes)
        'production_capacity': 40_000_000,  # tons
        'actual_production': 31_200_000,  # tons
        'capacity_utilization': 78.0,  # percent
        'sales_volume': 29_800_000,  # tons
        'average_selling_price': 1_088_000,  # Rp/ton
    }
}

# Computed Ratios
SMGR_RATIOS = {
    'gross_margin_2024': SMGR_METRICS['year_2024']['gross_profit'] / SMGR_METRICS['year_2024']['revenue'],  # 23.5%
    'ebit_margin_2024': SMGR_METRICS['year_2024']['ebit'] / SMGR_METRICS['year_2024']['revenue'],  # 16.7%
    'net_margin_2024': SMGR_METRICS['year_2024']['net_profit'] / SMGR_METRICS['year_2024']['revenue'],  # 8.6%
    'roe_2024': SMGR_METRICS['year_2024']['net_profit'] / SMGR_METRICS['year_2024']['equity'],  # 9.3%
    'debt_to_equity_2024': SMGR_METRICS['year_2024']['total_debt'] / SMGR_METRICS['year_2024']['equity'],  # 0.50
    'net_debt_to_ebitda_2024': (SMGR_METRICS['year_2024']['total_debt'] - SMGR_METRICS['year_2024']['cash']) / SMGR_METRICS['year_2024']['ebit'],  # 1.93
}
```

### Cement-Specific XBRL Concepts

```python
CEMENT_XBRL_CONCEPTS = {
    # Production Metrics (if disclosed)
    'production_capacity': ['idx:MaximumProductionCapacity'],
    'actual_production': ['idx:ActualProduction'],
    'capacity_utilization': ['idx:CapacityUtilizationRate'],

    # Sales Volume
    'sales_volume_tons': ['idx:SalesVolumeInUnits'],
    'domestic_sales': ['idx:DomesticSales'],
    'export_sales': ['idx:ExportSales'],

    # Pricing
    'average_selling_price': ['idx:AverageSellingPricePerUnit'],
    'realization_price_domestic': ['idx:DomesticSellingPrice'],

    # Input Costs
    'fuel_cost': ['idx:FuelCost'],
    'raw_material_cost': ['idx:RawMaterialCost'],
    'electricity_cost': ['idx:ElectricityCost'],
    'labor_cost': ['idx:EmployeeBenefitExpense'],

    # Segment
    'cement_segment_revenue': ['idx:CementSegmentRevenue'],
    'packaged_concrete_revenue': ['idx:PackagedConcreteRevenue'],
}
```

---

## TLKM (Telekomunikasi Indonesia) — Defensive Telco

### TLKM Profile

```
TLKM PROFILE:
│
├── Full Name: PT Telekomunikasi Indonesia Tbk
├── Founded: 1889 (as Postel/Telkom)
├── Listing: IDX (1995)
├── Market Cap: ~Rp 280 trillion
├── Entry Point: General Industry
│
├── Business Model:
│   ├── Monopoly/dominant position in fixed line
│   ├── Largest mobile operator (Telkomsel - 71% ownership)
│   ├── Enterprise data services (M2M, cloud)
│   └── Tower infrastructure (Mitratel - separated)
│
└── Defensive Characteristics:
    ├── Essential service (communication)
    ├── Low cyclicality
    ├── High dividend yield (~5-6%)
    ├── Regulated prices (some services)
    └── Long-term contracts (enterprise)
```

### TLKM Metrics (Indicative)

```python
TLKM_METRICS = {
    'year_2024': {
        # Income Statement
        'revenue': 148_700_000_000_000,  # Rp 148.7T
        'service_revenue': 142_000_000_000_000,
        'operating_expenses': 98_500_000_000_000,
        'ebitda': 58_200_000_000_000,
        'ebit': 38_500_000_000_000,
        'net_profit': 23_200_000_000_000,

        # Balance Sheet
        'total_assets': 312_400_000_000_000,
        'total_liabilities': 162_800_000_000_000,
        'equity': 149_600_000_000_000,
        'total_debt': 78_400_000_000_000,
        'cash': 32_100_000_000_000,

        # Telco-Specific
        'subscribers': 170_000_000,  # millions
        'arpu': 55_000,  # Rp thousands/month
        'mbh_per_subscriber': 15_200,  # MB/month
    }
}

TLKM_RATIOS = {
    'ebitda_margin_2024': TLKM_METRICS['year_2024']['ebitda'] / TLKM_METRICS['year_2024']['revenue'],  # 39.1%
    'ebit_margin_2024': TLKM_METRICS['year_2024']['ebit'] / TLKM_METRICS['year_2024']['revenue'],  # 25.9%
    'net_margin_2024': TLKM_METRICS['year_2024']['net_profit'] / TLKM_METRICS['year_2024']['revenue'],  # 15.6%
    'roe_2024': TLKM_METRICS['year_2024']['net_profit'] / TLKM_METRICS['year_2024']['equity'],  # 15.5%
    'fcf_yield': (TLKM_METRICS['year_2024']['ebitda'] - 15_000_000_000_000) / TLKM_METRICS['year_2024']['total_assets'] * 1e12,
    'debt_to_ebitda_2024': TLKM_METRICS['year_2024']['total_debt'] / TLKM_METRICS['year_2024']['ebitda'],  # 1.35
}
```

---

## Cross-Company Comparison

### Ratio Comparison Table

```python
"""
Cross-company ratio comparison from XBRL-derived data.
"""
COMPARISON = {
    'profitability': {
        'Gross Margin': {'BBCA': 0.0, 'SMGR': 0.235, 'TLKM': 0.45},  # BBCA uses NIM not gross margin
        'Net Margin': {'BBCA': 0.442, 'SMGR': 0.086, 'TLKM': 0.156},
        'ROE': {'BBCA': 0.216, 'SMGR': 0.093, 'TLKM': 0.155},
        'ROA': {'BBCA': 0.032, 'SMGR': 0.048, 'TLKM': 0.074},
    },
    'leverage': {
        'Debt/Equity': {'BBCA': 0.0, 'SMGR': 0.50, 'TLKM': 0.52},
        'Debt/EBITDA': {'BBCA': 0.0, 'SMGR': 1.93, 'TLKM': 1.35},
    },
    'liquidity': {
        'Current Ratio': {'BBCA': 0.0, 'SMGR': 1.45, 'TLKM': 0.95},  # Banks have different structure
    },
}

# Visualization of comparison
print("PROFITABILITY COMPARISON:")
print(f"{'Metric':<20} {'BBCA':>10} {'SMGR':>10} {'TLKM':>10}")
print("-" * 52)
for metric, values in COMPARISON['profitability'].items():
    bbc = f"{values['BBCA']:.1%}" if values['BBCA'] else "N/A"
    smg = f"{values['SMGR']:.1%}" if values['SMGR'] else "N/A"
    tlm = f"{values['TLKM']:.1%}" if values['TLKM'] else "N/A"
    print(f"{metric:<20} {bbc:>10} {smg:>10} {tlm:>10}")
```

### Sector Pattern Analysis

```
INDONESIAN COMPANY SECTOR PATTERNS (from XBRL):
│
├── BANKING (BBCA pattern):
│   ├── High ROE (20%+) due to intangible brand + fee income
│   ├── Low NPL (< 2%) = conservative underwriting
│   ├── High CASA ratio (80%+) = cheap funding
│   ├── NIM-driven (not fee-heavy like some banks)
│   └── Strong capital (CAR > 20%)
│   └── Warning: NIM compression in rising rate environment
│
├── CEMENT (SMGR pattern):
│   ├── Cyclical: revenue correlates with construction activity
│   ├── High fixed costs (depreciation significant)
│   ├── Capacity utilization is key metric (78% = reasonable)
│   ├── Leverage spikes during downturns (EBIT drops but debt stays)
│   └── Government infra spending = major demand catalyst
│
├── TELCO (TLKM pattern):
│   ├── Defensive: low cyclicality, essential service
│   ├── High EBITDA margin (35-40%) = capital-light vs tower
│   ├── High capex (network expansion) but stable cash flow
│   ├── Dividend yield attractive (5-6%)
│   └── Competition from Axis/Indosat = ARPU pressure
│
└── GENERAL OBSERVATIONS:
    ├── Indonesian companies tend to have higher leverage vs global peers
    ├── ROE skewed by banking sector dominance (BBCA lifts average)
    ├── Defensive sectors (telco, utilities) outperform in downturns
    └── Cyclical sectors (cement, mining) require timing discipline
```

---

## Automated XBRL Analysis Pipeline

```python
"""
Complete XBRL analysis pipeline for Indonesian companies.
Pulls filings, computes ratios, compares to sector benchmarks.
"""
from pathlib import Path
import json

def analyze_idx_company(xbrl_path: str, ticker: str, sector: str) -> dict:
    """
    Full financial analysis of an Indonesian company from XBRL.
    """
    from arelle import ModelXbrl
    from xbrl_financial_ratio_analysis import XBRLRatioEngine

    model = ModelXbrl.load(xbrl_path)
    engine = XBRLRatioEngine(model)
    report = engine.generate_report()

    result = {
        'ticker': ticker,
        'sector': sector,
        'overall_score': report.overall_score,
        'ratios': {},
        'warnings': [],
    }

    for r in report.ratios:
        result['ratios'][r.name] = {
            'value': r.value,
            'status': r.status,
            'benchmark': r.benchmark,
        }

    # Sector-specific checks
    if sector == 'banking':
        # Banking-specific validation
        npl = engine._get_value(['idx:NonperformingLoansGross'])
        if npl and npl > 5:
            result['warnings'].append(f"High NPL: {npl}%")

    elif sector == 'cement':
        capacity_util = engine._get_value(['idx:CapacityUtilizationRate'])
        if capacity_util and capacity_util < 60:
            result['warnings'].append(f"Low capacity utilization: {capacity_util}%")

    model.close()
    return result

def generate_peer_comparison(tickers: list[str], sector: str) -> dict:
    """
    Generate peer comparison for a sector.
    """
    comparisons = []
    for ticker in tickers:
        xbrl_path = f"filings/{ticker}/latest.xbrl"
        if Path(xbrl_path).exists():
            analysis = analyze_idx_company(xbrl_path, ticker, sector)
            comparisons.append(analysis)

    # Rank by overall score
    comparisons.sort(key=lambda x: x['overall_score'], reverse=True)

    return {
        'sector': sector,
        'rankings': comparisons,
        'best': comparisons[0]['ticker'] if comparisons else None,
        'worst': comparisons[-1]['ticker'] if comparisons else None,
    }

# Usage
result = generate_peer_comparison(
    tickers=['BBCA', 'BNI', 'BTN', 'BDMN'],
    sector='banking'
)
print(f"Best Indonesian bank: {result['best']}")
```

---

## Related

- [[XBRL-Financial-Ratio-Analysis]] — Ratio computation code
- [[XBRL-Data-Extraction-Patterns]] — Data extraction patterns
- [[Indonesia-Stock-Exchange-IDX]] — IDX context and Stock Screener
- [[XBRL-AI-ML-Pipeline]] — AI pipeline using financial metrics

## Sources

- [IDX Stock Screener](https://www.idx.co.id/)
- [Bloomberg Financial](https://www.bloomberg.com/)
- [Company Annual Reports](https://www.idx.co.id/perusahaan-terceta)