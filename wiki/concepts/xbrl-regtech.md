---
title: XBRL RegTech — Regulatory Technology for Capital Market Compliance
date: 2026-04-13
tags: [xbrl, regtech, regulatory-tech, compliance, capital-market, automation, supervision, sandboxes, BEI, OJK]
sources: [xbrl-international-web]
links: [[XBRL]], [[Indonesia-Stock-Exchange-IDX]], [[Indonesia-Regulatory-Landscape]], [[Formula-Asersi-XBRL]], [[XBRL-Indonesia-Capital-Market-Regulations]]
---

# XBRL RegTech — Regulatory Technology for Capital Market Compliance

**Summary:** RegTech (Regulatory Technology) applies technology to regulatory compliance. XBRL is the foundational data format for modern financial RegTech — enabling automated compliance monitoring, cross-border regulatory coordination, supervisory analytics, and real-time market surveillance. This page covers: XBRL's role in the global RegTech ecosystem, Indonesia's RegTech landscape, how regulators use XBRL data, and what a future XBRL-powered RegTech system would look like.

---

## What is RegTech?

```
REGULATORY TECHNOLOGY ECOSYSTEM:
│
├── RegTech (Regulatory Technology)
│   ├── Purpose: Help firms comply with regulations
│   ├── Used by: Companies (compliance), Regulators (supervision)
│   └── XBRL Role: Primary data format for financial reporting RegTech
│
├── SupTech (Supervisory Technology)
│   ├── Purpose: Help regulators monitor markets
│   ├── Used by: BEI, OJK, DJP, BAPEPAM
│   └── XBRL Role: XBRL filings as structured data for analytics
│
└── Compliance Automation
    ├── Continuous compliance monitoring
    ├── Automated regulatory reporting
    └── Real-time risk assessment
```

### RegTech Market Landscape

| Category | Products | XBRL Usage |
|----------|----------|------------|
| **Filing Automation** | Workiva, SAP FCS, Oracle FCCS | XBRL as native format |
| **Compliance Monitoring** | Nasdaq BWise, Diligent, MetricStream | XBRL for data aggregation |
| **Supervisory Analytics** | Regulator internal tools | XBRL filings → analytics |
| **Risk Reporting** | RiskInsights, RiskAnalytics | XBRL facts for risk metrics |
| **Audit Assurance** | Big 4 audit platforms | XBRL for audit analytics |

---

## How Regulators Use XBRL Data

### BEI (Indonesia) — Current State

```
BEI XBRL USAGE (CURRENT):
│
├── Filing Receipt:
│   ├── IDXnet receives XBRL filings
│   ├── Validates against IDX Taxonomy 2020
│   ├── Checks formula asersi
│   └── Stores in Oracle database
│
├── Monitoring:
│   ├── Deadline tracking (automated email reminders)
│   ├── Formula asersi failure flagging
│   ├── Notasi khusus (W/Y/S/D) system
│   └── Manual review of flagged filings
│
└── Gaps:
    ├── No real-time analytics
    ├── No automated cross-filing comparison
    ├── No XBRL data API for internal analysis
    └── No market surveillance integration
```

### OJ K (Indonesia) — Supervisory Role

```
OJ K XBRL USAGE (CURRENT):
│
├── Data Sources:
│   ├── BEI XBRL filings (forwarded, not real-time)
│   ├── Manual submission for non-BEI filers
│   └── Third-party data providers
│
├── Supervision:
│   ├── Financial ratio analysis (quarterly)
│   ├── Cross-company comparison (manual)
│   ├── Risk flagging (rule-based)
│   └── On-site examination preparation
│
└── Gaps:
    ├── No direct XBRL access from BEI in real-time
    ├── Duplicate reporting burden (BEI + OJK)
    ├── No automated stress testing
    └── No cross-border supervision tools
```

### Singapore MAS — Best Practice Reference

```
MAS REG/TECH FRAMEWORK (Reference):
│
├── Automated Filing:
│   ├── XBRL-native submission portal
│   ├── Real-time validation (formula + business rules)
│   └── Immediate feedback to filers
│
├── Supervisory Analytics:
│   ├── XBRL data → real-time dashboard
│   ├── Cross-company financial ratio comparison
│   ├── Sector-level stress testing
│   ├── Automated anomaly detection
│   └── Machine learning for fraud detection
│
├── Data Sharing:
│   ├── MAS ↔ IRAS (tax authority) automated sharing
│   ├── MAS ↔ ACRA (companies registry) link
│   └── Cross-border (ASEAN) data sharing framework
│
└── Public Data:
    ├── Open API for XBRL filings (approved)
    ├── Aggregate statistics portal
    └── Fintech sandbox for RegTech tools
```

---

## XBRL RegTech Architecture

### XBRL-Powered Compliance System

```python
"""
XBRL RegTech System — Complete Architecture
For regulators wanting to build XBRL-based supervisory analytics.
"""

from dataclasses import dataclass, field
from datetime import date, datetime, timedelta
from decimal import Decimal
from typing import Optional
from enum import Enum

class RiskLevel(Enum):
    GREEN = "green"
    YELLOW = "yellow"
    ORANGE = "orange"
    RED = "red"

@dataclass
class CompanyRiskProfile:
    """Risk profile computed from XBRL facts."""
    entity_id: str
    entity_name: str
    sector: str
    as_of_date: date

    # Profitability scores
    net_margin: float
    roe: float
    roa: float

    # Liquidity scores
    current_ratio: float
    quick_ratio: float

    # Leverage scores
    debt_to_equity: float
    debt_to_assets: float

    # Size metrics
    total_assets: float
    revenue: float
    market_cap: Optional[float] = None

    # Composite risk
    composite_risk: RiskLevel = RiskLevel.GREEN
    risk_factors: list[str] = field(default_factory=list)


class XBRLRegTechEngine:
    """
    XBRL-powered regulatory technology engine.
    Processes XBRL filings for compliance monitoring and risk assessment.
    """

    def __init__(self, db_path: str):
        self.db_path = db_path

    def compute_risk_profile(self, entity_id: str, period_end: str) -> CompanyRiskProfile:
        """
        Compute company risk profile from XBRL facts.
        Used by regulators for supervisory analytics.
        """
        import sqlite3

        conn = sqlite3.connect(self.db_path)
        c = conn.cursor()

        def get_fact(concept: str, default: float = 0.0) -> float:
            c.execute(
                "SELECT value FROM facts WHERE entity_id=? AND concept=? AND period_end=?",
                (entity_id, concept, period_end)
            )
            result = c.fetchone()
            return result[0] if result else default

        # Extract key facts
        revenue = get_fact('RevenueFromContractsWithCustomers')
        cogs = get_fact('CostOfRevenue')
        net_income = get_fact('ProfitLoss')
        gross_profit = get_fact('GrossProfit', revenue - cogs)
        total_assets = get_fact('Assets')
        current_assets = get_fact('CurrentAssets', total_assets * 0.4)
        total_liabilities = get_fact('Liabilities')
        current_liabilities = get_fact('CurrentLiabilities', total_liabilities * 0.5)
        equity = get_fact('Equity', total_assets - total_liabilities)
        inventories = get_fact('Inventories', 0)

        # Compute ratios
        net_margin = net_income / revenue if revenue else 0.0
        roe = net_income / equity if equity else 0.0
        roa = net_income / total_assets if total_assets else 0.0
        current_ratio = current_assets / current_liabilities if current_liabilities else 0.0
        quick_ratio = (current_assets - inventories) / current_liabilities if current_liabilities else 0.0
        debt_to_equity = total_liabilities / equity if equity else 0.0
        debt_to_assets = total_liabilities / total_assets if total_assets else 0.0

        # Determine risk level
        risk_factors = []
        if net_margin < 0:
            risk_factors.append("Negative net margin")
        if current_ratio < 1.0:
            risk_factors.append("Current ratio below 1.0 (liquidity stress)")
        if debt_to_equity > 3.0:
            risk_factors.append("High leverage (D/E > 3.0)")
        if roe < 0:
            risk_factors.append("Negative ROE")
        if current_ratio < 0.8:
            risk_factors.append("Severe liquidity stress")

        # Composite risk
        risk_score = len(risk_factors)
        if risk_score >= 3:
            composite = RiskLevel.RED
        elif risk_score == 2:
            composite = RiskLevel.ORANGE
        elif risk_score == 1:
            composite = RiskLevel.YELLOW
        else:
            composite = RiskLevel.GREEN

        return CompanyRiskProfile(
            entity_id=entity_id,
            entity_name=entity_id,  # Would look up name
            sector="Unknown",  # Would look up sector
            as_of_date=date.fromisoformat(period_end),
            net_margin=net_margin,
            roe=roe,
            roa=roa,
            current_ratio=current_ratio,
            quick_ratio=quick_ratio,
            debt_to_equity=debt_to_equity,
            debt_to_assets=debt_to_assets,
            total_assets=total_assets,
            revenue=revenue,
            composite_risk=composite,
            risk_factors=risk_factors,
        )

    def sector_comparison(self, sector: str, period_end: str) -> list[CompanyRiskProfile]:
        """
        Compare all companies in a sector.
        For supervisory analytics and peer benchmarking.
        """
        import sqlite3

        conn = sqlite3.connect(self.db_path)
        c = conn.cursor()

        c.execute(
            "SELECT DISTINCT entity_id FROM facts WHERE period_end=?",
            (period_end,)
        )
        entities = [r[0] for r in c.fetchall()]

        profiles = []
        for entity_id in entities:
            # Get sector
            c.execute(
                "SELECT sector FROM entities WHERE entity_id=?",
                (entity_id,)
            )
            sector_row = c.fetchone()
            if sector_row and sector_row[0] == sector:
                profile = self.compute_risk_profile(entity_id, period_end)
                profiles.append(profile)

        return sorted(profiles, key=lambda p: p.roe, reverse=True)

    def automated_monitoring_report(
        self,
        period_end: str,
        min_companies: int = 10,
    ) -> dict:
        """
        Generate automated XBRL compliance monitoring report.
        For OJ K/BEI quarterly supervisory review.
        """
        import sqlite3

        conn = sqlite3.connect(self.db_path)
        c = conn.cursor()

        # Count companies
        c.execute("SELECT COUNT(DISTINCT entity_id) FROM facts WHERE period_end=?", (period_end,))
        total_companies = c.fetchone()[0]

        # Risk distribution
        red = orange = yellow = green = 0
        c.execute("SELECT DISTINCT entity_id FROM facts WHERE period_end=?", (period_end,))
        for (entity_id,) in c.fetchall():
            profile = self.compute_risk_profile(entity_id, period_end)
            if profile.composite_risk == RiskLevel.RED:
                red += 1
            elif profile.composite_risk == RiskLevel.ORANGE:
                orange += 1
            elif profile.composite_risk == RiskLevel.YELLOW:
                yellow += 1
            else:
                green += 1

        # Sector analysis
        c.execute("SELECT sector, COUNT(DISTINCT entity_id) FROM entities GROUP BY sector")
        sectors = {row[0]: row[1] for row in c.fetchall()}

        return {
            'period': period_end,
            'total_companies': total_companies,
            'risk_distribution': {
                'red': red,
                'orange': orange,
                'yellow': yellow,
                'green': green,
            },
            'compliance_rate': green / total_companies if total_companies else 0,
            'sectors': sectors,
            'generated_at': datetime.now().isoformat(),
            'action_required': red > 0,  # Flag for manual review
        }


class XBRLCrossBorderSupervision:
    """
    Cross-border XBRL supervision framework.
    For ASEAN regional financial oversight.
    """

    # ASEAN XBRL taxonomy mapping
    ASEAN_CONCEPT_MAP = {
        # [jurisdiction -> (concept, mapping_factor)]
        'IDX': {
            'Assets': ('Assets', 1.0),
            'RevenueFromContractsWithCustomers': ('Revenue', 1.0),
            'ProfitLoss': ('NetIncome', 1.0),
        },
        'SGX': {
            'Assets': ('TotalAssets', 1.0),
            'RevenueFromContractsWithCustomers': ('Revenue', 1.0),
            'ProfitLoss': ('NetProfitLoss', 1.0),
        },
        'TSE': {
            'Assets': ('Assets', 1.0),
            'RevenueFromContractsWithCustomers': ('NetSales', 1.0),
            'ProfitLoss': ('NetIncome', 1.0),
        },
    }

    def standardize_xbrl_fact(
        self,
        raw_value: float,
        source_jurisdiction: str,
        target_jurisdiction: str,
        concept: str,
    ) -> float:
        """
        Standardize XBRL facts across jurisdictions.
        For cross-border comparison and regional analysis.
        """
        # Step 1: Convert to USD
        usd_rate = self._get_usd_conversion_rate(source_jurisdiction)
        value_usd = raw_value / usd_rate

        # Step 2: Apply jurisdiction mapping
        if concept in self.ASEAN_CONCEPT_MAP:
            source_mapping = self.ASEAN_CONCEPT_MAP[source_jurisdiction].get(concept)
            target_mapping = self.ASEAN_CONCEPT_MAP[target_jurisdiction].get(concept)

            if source_mapping and target_mapping:
                # Standardization factor (e.g., different accounting definitions)
                if source_jurisdiction == 'TSE' and concept == 'Assets':
                    # J-GAAP vs IFRS asset definition differences
                    value_usd *= 0.95

        return value_usd

    def _get_usd_conversion_rate(self, jurisdiction: str) -> float:
        """Get USD exchange rate for jurisdiction."""
        rates = {
            'IDX': 16000,    # IDR/USD
            'SGX': 1.35,     # SGD/USD
            'TSE': 150,      # JPY/USD
        }
        return rates.get(jurisdiction, 1.0)
```

---

## Indonesia RegTech Opportunity

```
INDONESIA XBRL REGTECH BLUEPRINT:
│
├── Phase 1: XBRL Data Warehouse (0-12 months)
│   ├── Build centralized XBRL fact database (PostgreSQL)
│   ├── ETL pipeline from IDXnet submissions
│   ├── Automated risk scoring (XBRLRegTechEngine)
│   └── Real-time dashboard for BEI/OJK analysts
│
├── Phase 2: Automated Compliance Monitoring (1-2 years)
│   ├── Continuous formula asersi monitoring
│   ├── Automated notasi khusus trigger
│   ├── Cross-filing comparison (sector peers)
│   └── Stress test automation (macro scenarios)
│
├── Phase 3: Cross-Agency Data Sharing (2-3 years)
│   ├── BEI ↔ OJK XBRL data pipeline (real-time)
│   ├── BEI ↔ DJP tax reconciliation
│   ├── Automated suspicious transaction flagging
│   └── Unified regulatory reporting portal
│
└── Phase 4: AI-Powered Supervision (3-5 years)
    ├── ML-based anomaly detection (XBRL facts)
    ├── Predictive financial distress modeling
    ├── Natural language XBRL analyst (LLM)
    └── ASEAN cross-border supervision framework
```

---

## XBRL Compliance Automation for Companies

```python
"""
XBRL Compliance Automation — Company-side RegTech
For public companies managing XBRL compliance.
"""

class XBRLComplianceAutomation:
    """
    Automated XBRL compliance for listed companies.
    Reduces manual work and prevents filing errors.
    """

    COMPLIANCE_CHECKS = {
        # XBRL Validation
        'schema_valid': 'Valid XBRL 2.1 schema',
        'formula_pass': 'All formula asersi pass',
        'no_duplicate_facts': 'No duplicate facts',
        'context_complete': 'All contexts defined',

        # Business Logic
        'balance_sheet_balanced': 'Assets == Liabilities + Equity',
        'revenue_non_negative': 'Revenue >= 0',
        'net_income_reconciles': 'Net income matches components',
        'cash_flow_tied_to_bs': 'Cash flow tied to balance sheet changes',

        # Regulatory
        'submission_timely': 'Filed before deadline',
        'all_required_concepts': 'All mandatory concepts present',
        'proper_units': 'All numeric facts have valid units',
        'segment_reporting': 'Segment data consistent',

        # Cross-period
        'no_unusual_changes': 'Significant changes vs prior year flagged',
        'prior_period_reconciled': 'Beginning balances match prior filing',
    }

    def run_compliance_check(
        self,
        instance_path: str,
        taxonomy_path: str,
    ) -> dict:
        """
        Run full XBRL compliance check.
        Returns: { check_name -> { passed: bool, details: str } }
        """
        from arelle import ModelXbrl

        model = ModelXbrl.load(instance_path, taxonomy=taxonomy_path)
        results = {}

        # 1. Schema validity
        results['schema_valid'] = {
            'passed': len(model.errors) == 0,
            'details': f"{len(model.errors)} schema errors found" if model.errors else "Clean",
        }

        # 2. Formula asersi
        formula_errors = [e for e in model.errors if 'formula' in str(e).lower()]
        results['formula_pass'] = {
            'passed': len(formula_errors) == 0,
            'details': f"{len(formula_errors)} formula failures" if formula_errors else "All passed",
        }

        # 3. Balance sheet equation
        assets = sum(float(f.value) for f in model.facts if f.concept and 'Assets' in f.concept.name)
        liabilities = sum(float(f.value) for f in model.facts if f.concept and 'Liabilities' in f.concept.name)
        equity = sum(float(f.value) for f in model.facts if f.concept and 'Equity' in f.concept.name and 'Liabilities' not in f.concept.name)
        balanced = abs(assets - liabilities - equity) < 1.0

        results['balance_sheet_balanced'] = {
            'passed': balanced,
            'details': f"A={assets:,.0f}, L+E={liabilities+equity:,.0f}, Δ={abs(assets-liabilities-equity):,.0f}",
        }

        # 4. Revenue sign
        revenues = [float(f.value) for f in model.facts if f.concept and 'Revenue' in f.concept.name]
        all_positive = all(r >= 0 for r in revenues)

        results['revenue_non_negative'] = {
            'passed': all_positive,
            'details': f"All {len(revenues)} revenue items non-negative" if all_positive else f"Some revenue items negative",
        }

        model.close()
        return results

    def generate_compliance_report(
        self,
        instance_path: str,
        output_path: str,
    ) -> None:
        """
        Generate XBRL compliance report as PDF/HTML.
        For internal audit and management review.
        """
        results = self.run_compliance_check(instance_path, "/tmp/idx-taxonomy-2020.zip")

        import json
        with open(output_path, 'w') as f:
            json.dump(results, f, indent=2)

        # In production: generate PDF with reportlab or HTML with jinja2
```

---

## Sandbox Programs for RegTech

### Global RegTech Sandbox Programs

| Jurisdiction | Program | Focus | XBRL Integration |
|-------------|---------|-------|-----------------|
| **Singapore (MAS)** | Sandbox Express | Fast-track approval | XBRL for regulatory reporting |
| **UK (FCA)** | Sandbox | Fintech testing | XBRL for reporting |
| **Indonesia (OJK)** | Innovation Hub | Digital finance | Potential XBRL pilot |
| **Japan (FSA)** | Regulatory Sandbox | FinTech | EDINET XBRL API |
| **EU (EBA)** | Fintech Roadmap | SupTech | ESEF iXBRL |

### Indonesia RegTech Sandbox Recommendation

```
OJ K REG/TECH SANDBOX — XBRL PILOT:
│
├── Objective:
│   └── Test XBRL-powered compliance automation with 10 pilot companies
│
├── Scope:
│   ├── Automated XBRL filing (from Odoo ERP)
│   ├── Real-time formula asersi validation
│   ├── Risk scoring dashboard (BEI/OJK access)
│   └── Cross-agency data sharing (BEI→OJK)
│
├── Timeline:
│   ├── Phase 1 (months 1-3): Technical setup + 3 companies
│   ├── Phase 2 (months 4-6): Full automation + 7 more companies
│   └── Phase 3 (months 7-12): Evaluation + scale decision
│
├── Success Metrics:
│   ├── Filing error rate < 1% (from current ~5-15%)
│   ├── Compliance cost reduced by 50%
│   ├── OJ K/BEI time to review reduced by 70%
│   └── Cross-agency data reconciliation time < 1 day
│
└── Participants:
    ├── 10 listed companies (mix of sectors)
    ├── Odoo integrator (for ERP connection)
    ├── RegTech startup (for dashboard)
    └── BEI + OJ K (as regulators)
```

---

## Related

- [[Indonesia-Regulatory-Landscape]] — OJ K, DJP, PSAK/IAI multi-agency context
- [[XBRL-Indonesia-Capital-Market-Regulations]] — POJK/SEOJK filing requirements
- [[Indonesia-Stock-Exchange-IDX]] — BEI as primary regulator
- [[Formula-Asersi-XBRL]] — IDX formula asersi validation rules
- [[XBRL-Indonesia-Pipeline-Architecture]] — 8-stage pipeline with compliance automation
- [[XBRL-Error-Codes]] — Complete error reference for compliance
- [[XBRL-Data-Quality-Deep-Dive]] — Data quality checks for compliance

## Sources

- [MAS FinTech Sandbox](https://www.mas.gov.sg/)
- [OJK Innovation Hub](https://ojk.go.id/)
- [RegTech for Supervisors — BIS](https://www.bis.org)
- [XBRL International RegTech](https://www.xbrl.org/)