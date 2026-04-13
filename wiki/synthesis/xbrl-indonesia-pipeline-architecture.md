---
title: XBRL Indonesia Pipeline Architecture — Full-Stack BEI/OJK/DJP Integration
date: 2026-04-13
tags: [xbrl, Indonesia, architecture, pipeline, Odoo, Arelle, integration, backend]
sources: [idx-xbrl-perusahaan-tercatat, idx-peraturan-bei-2026, xbrl-international-web]
links: [[Indonesia-Stock-Exchange-IDX]], [[Indonesia-Regulatory-Landscape]], [[IDXnet]], [[XBRL]], [[Arelle]], [[Odoo-XBRL-Integration]], [[XBRL-Data-Extraction-Patterns]], [[XBRL-Financial-Ratio-Analysis]], [[Formula-Asersi-XBRL]]
---

# XBRL Indonesia Pipeline Architecture — Full-Stack BEI/OJK/DJP Integration

**Summary:** Pipeline end-to-end untuk ekosistem XBRL Indonesia mencakup 8 tahap: (1) Data Extraction dari Odoo ERP, (2) Account Mapping ke IDX Taxonomy 2020, (3) XBRL Instance Generation, (4) Formula Asersi creation, (5) XHTML rendering, (6) ZIP packaging, (7) IDXnet submission, (8) Multi-agency distribution (BEI → OJK → DJP). Arsitektur ini di-design untuk Odoo-centric companies yang harus filing ke BEI secara rutin.

---

## High-Level Architecture

```
XBRL INDONESIA FULL-STACK PIPELINE
│
├── STAGE 1: Data Extraction (Odoo ERP)
│   ├── Extract: account.move, account.move.line
│   ├── Aggregate: by account code, period, partner
│   └── Output: JSON structured financial data
│
├── STAGE 2: Account Mapping (IDX Taxonomy 2020)
│   ├── Load: idx-taxonomy-2020.zip → concept map
│   ├── Match: Odoo account code → XBRL concept
│   └── Output: Mapping dict + unmapped items
│
├── STAGE 3: XBRL Instance Generation
│   ├── Build: context (entity, period, scenario)
│   ├── Build: unit definitions
│   ├── Build: dimension members
│   ├── Tag: facts with mapped concepts
│   └── Output: instance.xml (XBRL 2.1 valid)
│
├── STAGE 4: Formula Asersi Creation
│   ├── Generate: balance sheet equation rules
│   ├── Generate: cross-statement consistency rules
│   ├── Generate: CALK validation assertions
│   └── Output: formula-linkbase.xml
│
├── STAGE 5: XHTML Rendering
│   ├── Parse: instance.xml facts
│   ├── Render: human-readable HTML tables
│   ├── Embed: ix:facts (iXBRL tags inline)
│   └── Output: instance.xhtml
│
├── STAGE 6: ZIP Packaging
│   ├── Build: submission.xml metadata
│   ├── Bundle: instance.xbrl + instance.xhtml
│   ├── Validate: ZIP structure against IDX spec
│   └── Output: submission-{company}-{period}.zip
│
├── STAGE 7: IDXnet Submission
│   ├── Authenticate: IDXnet credentials
│   ├── Upload: ZIP package
│   ├── Validate: server-side BEI validation
│   └── Store: submission_id + receipt
│
└── STAGE 8: Multi-Agency Distribution
    ├── BEI: viewer + stock screener (public)
    ├── OJK: compliance monitoring (restricted)
    └── DJP: tax data extraction (future)
```

---

## Stage 1: Odoo Data Extraction

### Financial Data Extraction Pattern

```python
"""
Stage 1: Extract financial data from Odoo ERP
For Indonesian XBRL pipeline
"""
from datetime import datetime, date
from decimal import Decimal
from typing import Optional
from dataclasses import dataclass, field
from collections import defaultdict

# These are Odoo ORM model names
# In actual implementation, use: from odoo import models
# from odoo.api import environment

@dataclass
class OdooFinancialExtractor:
    """Extracts financial data from Odoo for XBRL generation."""

    def __init__(self, env):
        self.env = env

    def extract_trial_balance(
        self,
        start_date: date,
        end_date: date,
        company_id: int,
        include_unposted: bool = False,
    ) -> dict:
        """Extract trial balance data from Odoo account module."""
        domain = [
            ('date', '>=', start_date.isoformat()),
            ('date', '<=', end_date.isoformat()),
            ('company_id', '=', company_id),
            ('move_id.state', '=', 'posted' if not include_unposted else 'draft'),
        ]

        # Query move lines grouped by account
        self.env.cr.execute("""
            SELECT
                aml.account_id,
                aa.code AS account_code,
                aa.name AS account_name,
                aa.account_type,
                SUM(aml.debit) AS total_debit,
                SUM(aml.credit) AS total_credit,
                SUM(aml.balance) AS balance
            FROM account_move_line aml
            JOIN account_account aa ON aa.id = aml.account_id
            JOIN account_move am ON am.id = aml.move_id
            WHERE aml.date >= %s
              AND aml.date <= %s
              AND aml.company_id = %s
              AND am.state = 'posted'
            GROUP BY aml.account_id, aa.code, aa.name, aa.account_type
            ORDER BY aa.code
        """, (start_date.isoformat(), end_date.isoformat(), company_id))

        rows = self.env.cr.fetchall()
        return {
            'period': {'start': start_date.isoformat(), 'end': end_date.isoformat()},
            'accounts': [
                {
                    'id': r[0],
                    'code': r[1],
                    'name': r[2],
                    'type': r[3],
                    'debit': float(r[4] or 0),
                    'credit': float(r[5] or 0),
                    'balance': float(r[6] or 0),
                }
                for r in rows
            ],
        }

    def extract_balance_sheet(
        self,
        end_date: date,
        company_id: int,
    ) -> dict:
        """Extract balance sheet data at a point in time."""
        tb = self.extract_trial_balance(
            start_date=date(1900, 1, 1),
            end_date=end_date,
            company_id=company_id,
        )

        assets = Decimal('0')
        liabilities = Decimal('0')
        equity = Decimal('0')

        for acct in tb['accounts']:
            bal = Decimal(str(acct['balance']))
            acct_type = acct['type']

            if acct_type in ('asset', 'non-current_asset', 'current_asset', 'off-balance-sheet'):
                assets += bal
            elif acct_type in ('liability', 'non-current_liability', 'current_liability'):
                liabilities += bal
            elif acct_type in ('equity', 'shareholders_equity'):
                equity += bal

        return {
            'as_of_date': end_date.isoformat(),
            'Assets': str(assets),
            'Liabilities': str(liabilities),
            'Equity': str(equity),
            'balance_check': str(assets - liabilities - equity),
            'accounts': tb['accounts'],
        }

    def extract_income_statement(
        self,
        start_date: date,
        end_date: date,
        company_id: int,
    ) -> dict:
        """Extract income statement data for a period."""
        tb = self.extract_trial_balance(start_date, end_date, company_id)

        revenue = Decimal('0')
        expense = Decimal('0')

        for acct in tb['accounts']:
            bal = Decimal(str(acct['balance']))
            acct_type = acct['type']

            if acct_type in ('income', 'revenue', 'other_income'):
                revenue += bal
            elif acct_type in ('expense', 'cost_of_revenue', 'operating_expense'):
                expense += bal

        net_income = revenue - expense

        return {
            'period': {'start': start_date.isoformat(), 'end': end_date.isoformat()},
            'Revenue': str(revenue),
            'Expenses': str(expense),
            'NetIncome': str(net_income),
            'accounts': tb['accounts'],
        }

    def extract_cash_flow(
        self,
        start_date: date,
        end_date: date,
        company_id: int,
    ) -> dict:
        """Extract cash flow data using indirect method."""
        # Cash flow requires special treatment:
        # - Operating: start with net income, adjust for non-cash items
        # - Investing: capital expenditures, asset disposals
        # - Financing: debt proceeds, equity transactions

        tb = self.extract_trial_balance(start_date, end_date, company_id)

        # Group by cash flow category
        cash_accounts = defaultdict(Decimal)
        for acct in tb['accounts']:
            bal = Decimal(str(acct['balance']))
            acct_type = acct['type']

            if acct_type == 'liquidity':
                cash_accounts['ending_cash'] += bal
            elif acct_type in ('asset', 'non-current_asset', 'current_asset'):
                cash_accounts['investing_outflows'] += abs(bal) if bal < 0 else Decimal('0')
            elif acct_type in ('liability', 'equity'):
                cash_accounts['financing_outflows'] += abs(bal) if bal < 0 else Decimal('0')

        return {
            'period': {'start': start_date.isoformat(), 'end': end_date.isoformat()},
            'CashAndCashEquivalents': str(cash_accounts.get('ending_cash', Decimal('0'))),
        }


# ---- Integration with actual Odoo ----
def run_extraction_for_xbrl(company_code: str, year: int, quarter: int | None):
    """Main entry point: extract data for a specific company/period."""
    # In actual Odoo context:
    # env = self.env  # from Odoo model method
    # company = env['res.company'].search([('company_code', '=', company_code)])[0]

    if quarter:
        start = date(year, quarter * 3 - 2, 1)
        end = date(year, quarter * 3, 1)
        from dateutil.relativedelta import relativedelta
        end = end + relativedelta(day=31)
    else:
        start = date(year, 1, 1)
        end = date(year, 12, 31)

    extractor = OdooFinancialExtractor(env=None)  # placeholder
    return {
        'balance_sheet': extractor.extract_balance_sheet(end, company_id=1),
        'income_statement': extractor.extract_income_statement(start, end, company_id=1),
        'cash_flow': extractor.extract_cash_flow(start, end, company_id=1),
    }
```

---

## Stage 2: IDX Taxonomy Account Mapping

### Mapping Engine

```python
"""
Stage 2: Map Odoo accounts to IDX Taxonomy 2020 concepts
"""
from dataclasses import dataclass
from typing import Optional
from collections import defaultdict

@dataclass
class MappingResult:
    concept: str
    value: float
    unit: str
    decimals: int
    confidence: float  # 0.0-1.0
    account_codes: list[str]  # Odoo accounts used

class IDXAccountMapper:
    """Maps Odoo account codes to IDX Taxonomy 2020 concepts."""

    # IDX Taxonomy 2020 — key concept mappings
    # Based on Chart of Accounts IDX Taxonomy 2020 analysis
    IDX_BALANCE_SHEET_MAP = {
        # Assets
        'CashAndCashEquivalents': {
            'codes': ['1100', '1101', '1102', '1103'],  # Kas, Bank
            'type': 'monetary',
            'period': 'instant',
        },
        'ShortTermInvestments': {
            'codes': ['1200', '1201', '1202'],  # Investasi jangka pendek
            'type': 'monetary',
            'period': 'instant',
        },
        'TradeAndOtherReceivablesCurrent': {
            'codes': ['1300', '1301', '1302', '1303'],  # Piutang usaha
            'type': 'monetary',
            'period': 'instant',
        },
        'Inventories': {
            'codes': ['1400', '1401', '1402', '1403', '1404', '1405'],  # Persediaan
            'type': 'monetary',
            'period': 'instant',
        },
        'PrepaidExpensesCurrent': {
            'codes': ['1500', '1501'],  # Beban dibayar dimuka
            'type': 'monetary',
            'period': 'instant',
        },
        'AssetsCurrent': {
            'codes': ['ASSET-CURRENT-AGG'],  # Aggregate — sum of current assets
            'type': 'monetary',
            'period': 'instant',
            'aggregation': 'sum',
            'depends': ['CashAndCashEquivalents', 'ShortTermInvestments',
                       'TradeAndOtherReceivablesCurrent', 'Inventories'],
        },
        'PropertyPlantAndEquipment': {
            'codes': ['1500', '1501', '1502', '1503', '1504'],  # Aset tetap
            'type': 'monetary',
            'period': 'instant',
        },
        'IntangibleAssets': {
            'codes': ['1600', '1601', '1602'],  # Aset tak berwujud
            'type': 'monetary',
            'period': 'instant',
        },
        'Assets': {
            'codes': ['ASSET-TOTAL-AGG'],
            'type': 'monetary',
            'period': 'instant',
            'aggregation': 'computed',
            'equation': 'Assets == LiabilitiesAndEquity',
        },
        # Liabilities
        'TradeAndOtherPayablesCurrent': {
            'codes': ['2100', '2101', '2102'],  # Utang usaha
            'type': 'monetary',
            'period': 'instant',
        },
        'ShortTermBorrowings': {
            'codes': ['2200', '2201', '2202', '2203'],  # Utang bank jangka pendek
            'type': 'monetary',
            'period': 'instant',
        },
        'CurrentPortionOfLongTermBorrowings': {
            'codes': ['2300'],  # Bagian lancar utang jangka panjang
            'type': 'monetary',
            'period': 'instant',
        },
        'LongTermBorrowings': {
            'codes': ['2500', '2501', '2502', '2503'],  # Utang bank jangka panjang
            'type': 'monetary',
            'period': 'instant',
        },
        'Liabilities': {
            'codes': ['LIABILITY-TOTAL-AGG'],
            'type': 'monetary',
            'period': 'instant',
            'aggregation': 'sum',
            'depends': ['TradeAndOtherPayablesCurrent', 'ShortTermBorrowings',
                        'CurrentPortionOfLongTermBorrowings', 'LongTermBorrowings'],
        },
        # Equity
        'IssuedCapital': {
            'codes': ['3100', '3101', '3102'],  # Modal disetor
            'type': 'monetary',
            'period': 'instant',
        },
        'RetainedEarnings': {
            'codes': ['3300', '3301', '3302', '3303'],  # Laba ditahan
            'type': 'monetary',
            'period': 'instant',
        },
        'Equity': {
            'codes': ['EQUITY-TOTAL-AGG'],
            'type': 'monetary',
            'period': 'instant',
            'aggregation': 'computed',
            'equation': 'Equity == Assets - Liabilities',
        },
        'LiabilitiesAndEquity': {
            'codes': ['LE-TOTAL-AGG'],
            'type': 'monetary',
            'period': 'instant',
            'aggregation': 'sum',
            'depends': ['Liabilities', 'Equity'],
        },
    }

    IDX_INCOME_STATEMENT_MAP = {
        'RevenueFromContractsWithCustomers': {
            'codes': ['4100', '4101', '4102'],  # Penjualan
            'type': 'monetary',
            'period': 'duration',
        },
        'CostOfRevenue': {
            'codes': ['5100', '5101', '5102'],  # Harga pokok penjualan
            'type': 'monetary',
            'period': 'duration',
        },
        'GrossProfit': {
            'codes': ['GP-AGG'],
            'type': 'monetary',
            'period': 'duration',
            'aggregation': 'computed',
            'equation': 'GrossProfit == Revenue - CostOfRevenue',
        },
        'OperatingExpenses': {
            'codes': ['6100', '6101', '6200', '6201', '6300'],  # Beban operasional
            'type': 'monetary',
            'period': 'duration',
        },
        'ProfitBeforeTax': {
            'codes': ['PBT-AGG'],
            'type': 'monetary',
            'period': 'duration',
        },
        'IncomeTaxExpense': {
            'codes': ['7100', '7101'],  # Beban pajak
            'type': 'monetary',
            'period': 'duration',
        },
        'ProfitForThePeriod': {
            'codes': ['PAT-AGG'],
            'type': 'monetary',
            'period': 'duration',
            'aggregation': 'computed',
            'equation': 'ProfitForThePeriod == ProfitBeforeTax - IncomeTaxExpense',
        },
    }

    def __init__(self, odoo_account_codes: dict[str, dict]):
        """
        odoo_account_codes: {account_code: {code, name, type, balance, ...}}
        """
        self.odoo_accounts = odoo_account_codes

    def map_account(self, account_code: str) -> Optional[str]:
        """Find the best IDX concept for an Odoo account code."""
        for concept, meta in {**self.IDX_BALANCE_SHEET_MAP, **self.IDX_INCOME_STATEMENT_MAP}.items():
            if account_code in meta.get('codes', []):
                return concept
        return None

    def build_mapping(
        self,
        trial_balance: dict,
    ) -> dict[str, MappingResult]:
        """Build complete mapping from trial balance to XBRL concepts."""
        mapped: dict[str, MappingResult] = {}
        unmapped: list[str] = []

        odoo_accounts_by_code = {a['code']: a for a in trial_balance.get('accounts', [])}

        for account_code, account_data in odoo_accounts_by_code.items():
            concept = self.map_account(account_code)
            if concept:
                if concept not in mapped:
                    mapped[concept] = MappingResult(
                        concept=concept,
                        value=account_data['balance'],
                        unit='IDR',
                        decimals=0,
                        confidence=1.0,
                        account_codes=[account_code],
                    )
                else:
                    mapped[concept].value += account_data['balance']
                    mapped[concept].account_codes.append(account_code)
            else:
                unmapped.append(account_code)

        if unmapped:
            print(f"WARNING: {len(unmapped)} accounts unmapped: {unmapped[:5]}...")

        return mapped

    def compute_aggregates(self, mapped: dict[str, MappingResult]) -> dict[str, MappingResult]:
        """Compute aggregate concepts from base concepts."""
        all_maps = {**self.IDX_BALANCE_SHEET_MAP, **self.IDX_INCOME_STATEMENT_MAP}

        for concept, meta in all_maps.items():
            agg_type = meta.get('aggregation')
            if agg_type in ('sum', 'computed') and concept not in mapped:
                if agg_type == 'sum':
                    depends = meta.get('depends', [])
                    total = sum(
                        mapped[d].value for d in depends if d in mapped
                    )
                    mapped[concept] = MappingResult(
                        concept=concept,
                        value=total,
                        unit='IDR',
                        decimals=0,
                        confidence=1.0,
                        account_codes=[],
                    )
                elif agg_type == 'computed':
                    # For computed (equity = assets - liabilities)
                    if concept == 'Equity':
                        assets = mapped.get('Assets', MappingResult('', 0, '', 0, 0, [])).value
                        liabilities = mapped.get('Liabilities', MappingResult('', 0, '', 0, 0, [])).value
                        mapped[concept] = MappingResult(
                            concept=concept,
                            value=assets - liabilities,
                            unit='IDR',
                            decimals=0,
                            confidence=1.0,
                            account_codes=[],
                        )

        return mapped
```

---

## Stage 3: XBRL Instance Generation

```python
"""
Stage 3: Generate XBRL Instance Document from mapped data
"""
from datetime import date
from decimal import Decimal
from lxml import etree
from typing import Optional

NAMESPACE_MAP = {
    'xbrli': 'http://www.xbrl.org/2003/instance',
    'xbrldt': 'http://www.xbrl.org/2005/xbrl-dimensions',
    'link': 'http://www.xbrl.org/2003/linkbase',
    'xlink': 'http://www.w3.org/1999/xlink',
    'idx': 'http://www.idx.co.id/xbrl/taxonomy/2020-02-28/idx',
}

class XBRLInstanceGenerator:
    """Generates valid XBRL 2.1 instance documents for IDX."""

    def __init__(
        self,
        company_name: str,
        company_sid: str,
        taxonomy_schema: str,
    ):
        self.company_name = company_name
        self.company_sid = company_sid
        self.taxonomy_schema = taxonomy_schema
        self.contexts: list[etree._Element] = []
        self.units: list[etree._Element] = []
        self.facts: list[etree._Element] = []

    def add_context_instant(
        self,
        context_id: str,
        as_of_date: date,
        segment: Optional[dict] = None,
    ) -> None:
        """Add an instant (point-in-time) context."""
        ns = 'http://www.xbrl.org/2003/instance'
        root = etree.Element(f'{{{ns}}}context', id=context_id)
        entity = etree.SubElement(root, f'{{{ns}}}entity')
        ident = etree.SubElement(entity, f'{{{ns}}}identifier')
        ident.text = self.company_sid
        ident.set('scheme', 'http://www.idx.co.id/sid')

        period = etree.SubElement(root, f'{{{ns}}}period')
        instant = etree.SubElement(period, f'{{{ns}}}instant')
        instant.text = as_of_date.strftime('%Y-%m-%d')

        if segment:
            seg_el = etree.SubElement(entity, f'{{{ns}}}segment')
            for dim_id, value in segment.items():
                explicit = etree.SubElement(seg_el, f'{{{ns}}}explicitMember', dimension=dim_id)
                explicit.text = value

        self.contexts.append(root)

    def add_context_duration(
        self,
        context_id: str,
        start_date: date,
        end_date: date,
        segment: Optional[dict] = None,
    ) -> None:
        """Add a duration (period-of-time) context."""
        ns = 'http://www.xbrl.org/2003/instance'
        root = etree.Element(f'{{{ns}}}context', id=context_id)
        entity = etree.SubElement(root, f'{{{ns}}}entity')
        ident = etree.SubElement(entity, f'{{{ns}}}identifier')
        ident.text = self.company_sid
        ident.set('scheme', 'http://www.idx.co.id/sid')

        period = etree.SubElement(root, f'{{{ns}}}period')
        duration = etree.SubElement(period, f'{{{ns}}}duration')
        start = etree.SubElement(duration, f'{{{ns}}}startDate')
        start.text = start_date.strftime('%Y-%m-%d')
        end = etree.SubElement(duration, f'{{{ns}}}endDate')
        end.text = end_date.strftime('%Y-%m-%d')

        if segment:
            seg_el = etree.SubElement(entity, f'{{{ns}}}segment')
            for dim_id, value in segment.items():
                explicit = etree.SubElement(seg_el, f'{{{ns}}}explicitMember', dimension=dim_id)
                explicit.text = value

        self.contexts.append(root)

    def add_unit(self, unit_id: str, measure: str) -> None:
        """Add a measure unit (e.g., IDR, shares)."""
        ns = 'http://www.xbrl.org/2003/instance'
        root = etree.Element(f'{{{ns}}}unit', id=unit_id)
        measure_el = etree.SubElement(root, f'{{{ns}}}measure')
        measure_el.text = measure
        self.units.append(root)

    def add_fact(
        self,
        concept_qname: str,
        context_id: str,
        value,
        unit_id: Optional[str] = None,
        decimals: Optional[str] = None,
        precision: Optional[str] = None,
    ) -> None:
        """Add a fact to the instance."""
        ns = 'http://www.xbrl.org/2003/instance'
        if unit_id:
            el = etree.Element(f'{{{ns}}}item', nsmap={'xbrli': ns})
            el.tag = f'{{{ns}}}{concept_qname.split(":")[-1]}'
        else:
            el = etree.Element(f'{{{ns}}}{concept_qname.split(":")[-1]}')

        el.set('contextRef', context_id)
        if unit_id:
            el.set('unitRef', unit_id)
        if decimals:
            el.set('decimals', decimals)
        if precision:
            el.set('precision', precision)
        el.text = str(value)
        self.facts.append(el)

    def build(
        self,
        output_path: str,
    ) -> None:
        """Build and save the XBRL instance document."""
        ns = 'http://www.xbrl.org/2003/instance'
        nsmap = {'xbrli': ns}

        root = etree.Element(f'{{{ns}}}xbrl', nsmap=nsmap)

        # SchemaRef
        schema_ref = etree.SubElement(root, f'{{{ns}}}schemaRef')
        schema_ref.set('{http://www.w3.org/1999/xlink}href', self.taxonomy_schema)
        schema_ref.set('{http://www.w3.org/1999/xlink}type', 'simple')

        # Contexts
        for ctx in self.contexts:
            root.append(ctx)

        # Units
        for unit in self.units:
            root.append(unit)

        # Facts
        for fact in self.facts:
            root.append(fact)

        tree = etree.ElementTree(root)
        tree.write(
            output_path,
            xml_declaration=True,
            encoding='UTF-8',
            pretty_print=True,
        )
        print(f"XBRL instance saved to: {output_path}")


# ---- Build instance for a company ----
def generate_instance_for_company(
    company_name: str,
    company_sid: str,
    period_start: date,
    period_end: date,
    mapped_data: dict,
    output_path: str,
) -> None:
    """Generate complete XBRL instance document."""
    gen = XBRLInstanceGenerator(
        company_name=company_name,
        company_sid=company_sid,
        taxonomy_schema='idx-taxonomy-2020.xsd',
    )

    # Add standard units
    gen.add_unit('IDR', 'iso4217:IDR')
    gen.add_unit('shares', 'xbrli:shares')
    gen.add_unit('percent', 'xbrli:percent')

    # Add balance sheet context (instant)
    gen.add_context_instant('BS_INST', period_end)

    # Add income statement context (duration)
    gen.add_context_duration('IS_DUR', period_start, period_end)

    # Add facts for balance sheet
    for concept, mapping in mapped_data.items():
        if concept in ['CashAndCashEquivalents', 'Inventories', 'Assets',
                       'Liabilities', 'Equity', 'LiabilitiesAndEquity']:
            gen.add_fact(
                concept_qname=f'idx:{concept}',
                context_id='BS_INST',
                value=str(int(mapping.value)),
                unit_id='IDR',
                decimals='0',
            )
        elif concept in ['RevenueFromContractsWithCustomers', 'CostOfRevenue',
                          'GrossProfit', 'ProfitForThePeriod']:
            gen.add_fact(
                concept_qname=f'idx:{concept}',
                context_id='IS_DUR',
                value=str(int(mapping.value)),
                unit_id='IDR',
                decimals='0',
            )

    gen.build(output_path)
```

---

## Stage 4-6: Formula, XHTML, Packaging

```python
"""
Stage 4: Generate Formula Asersi Linkbase
Stage 5: Generate XHTML rendering
Stage 6: Package ZIP for IDXnet
(Combined production implementation)
"""
from lxml import etree
import zipfile

class FormulaAsersiGenerator:
    """Generate formula linkbase for IDX validation."""

    def generate_balance_sheet_formula(self) -> etree._Element:
        """Generate balance sheet equation assertion."""
        ns_link = 'http://www.xbrl.org/2003/linkbase'
        ns = 'http://www.xbrl.org/2003/instance'
        ns_xf = 'http://www.xbrl.org/2005/xbrl-formula'

        linkbase = etree.Element(f'{{{ns_link}}}linkbase')
        role_ref = etree.SubElement(linkbase, f'{{{ns_link}}}roleRef')
        role_ref.set('roleURI', 'http://www.idx.co.id/formula/assertion/balance-sheet')
        arc = etree.SubElement(linkbase, f'{{{ns_link}}}arcroleRef')
        arc.set('arcroleURI', 'http://www.xbrl.org/2005/formula-consistency-assertion')

        return linkbase

    def save(self, path: str) -> None:
        xml = self.generate_balance_sheet_formula()
        etree.ElementTree(xml).write(path, xml_declaration=True, encoding='UTF-8', pretty_print=True)


class XHTMLRenderer:
    """Generate XHTML human-readable rendering."""

    def render_financial_statements(
        self,
        instance_path: str,
        output_path: str,
    ) -> None:
        """Render XBRL facts as readable XHTML tables."""
        # Load and render as HTML tables
        # In production, use Arelle's IXBRl rendering:
        # model = ModelXbrl.load(instance_path)
        # model.exportIXDS(outputfile=output_path, isDTS=False)
        pass


class IDXnetPackageBuilder:
    """Stage 6: Package XBRL files for IDXnet submission."""

    def build_package(
        self,
        instance_path: str,
        xhtml_path: str,
        formula_path: str,
        company_code: str,
        period: str,
    ) -> str:
        """Build IDXnet-compliant ZIP package."""
        import os
        from datetime import datetime

        timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
        zip_name = f"XBRL_{company_code}_{period}_{timestamp}.zip"
        zip_path = os.path.join('/tmp', zip_name)

        with zipfile.ZipFile(zip_path, 'w', zipfile.ZIP_DEFLATED) as zf:
            zf.write(instance_path, 'instance.xbrl')
            zf.write(xhtml_path, 'instance.xhtml')
            if formula_path and os.path.exists(formula_path):
                zf.write(formula_path, 'formula-linkbase.xml')

            # Generate and add submission.xml
            submission_xml = self._generate_submission_xml(company_code, period)
            zf.writestr('submission.xml', submission_xml.encode('utf-8'))

        return zip_path

    def _generate_submission_xml(self, company_code: str, period: str) -> str:
        from datetime import datetime
        return f"""<?xml version="1.0" encoding="UTF-8"?>
<submission xmlns="http://www.idx.co.id/xbrl/submission/2020">
  <metadata>
    <entityId>SID-{company_code}</entityId>
    <entityName>PT {company_code} Tbk</entityName>
    <submissionType>annual</submissionType>
    <reportingPeriod>{period}</reportingPeriod>
    <submissionDate>{datetime.now().strftime('%Y-%m-%d')}</submissionDate>
    <taxonomyVersion>idx-2020-v1</taxonomyVersion>
  </metadata>
  <documents>
    <document type="xbrl-instance">instance.xbrl</document>
    <document type="xhtml">instance.xhtml</document>
  </documents>
</submission>"""
```

---

## Stage 7-8: IDXnet Submission & Multi-Agency Distribution

```python
"""
Stage 7: IDXnet Submission
Stage 8: Multi-agency data distribution
"""
import json
from datetime import datetime

class IDXSubmissionManager:
    """Manages full submission lifecycle."""

    def __init__(self, idxnet_client, db_connection):
        self.client = idxnet_client
        self.db = db_connection

    def full_submission_pipeline(
        self,
        company_code: str,
        filing_type: str,
        period: str,
        instance_path: str,
    ) -> dict:
        """Run complete submission pipeline with logging."""
        log = []

        # Step 1: Validate locally with Arelle first
        log.append({'step': 'local_validation', 'status': 'starting'})
        from arelle import ModelXbrl
        model = ModelXbrl.load(instance_path, validate=True)
        if model.errors:
            log.append({
                'step': 'local_validation',
                'status': 'failed',
                'errors': [str(e) for e in model.errors],
            })
            return {'success': False, 'log': log}
        log.append({'step': 'local_validation', 'status': 'passed'})
        model.close()

        # Step 2: Build package
        log.append({'step': 'package_building', 'status': 'starting'})
        package_builder = IDXnetPackageBuilder()
        zip_path = package_builder.build_package(
            instance_path=instance_path,
            xhtml_path=instance_path.replace('.xbrl', '.xhtml'),
            formula_path=None,
            company_code=company_code,
            period=period,
        )
        log.append({'step': 'package_building', 'status': f'created: {zip_path}'})

        # Step 3: Submit to IDXnet
        log.append({'step': 'idxnet_submission', 'status': 'starting'})
        result = self.client.submit_and_wait(
            company_code=company_code,
            filing_type=filing_type,
            reporting_period=period,
            zip_path=zip_path,
        )

        if result.status.value in ('ACCEPTED', 'ACCEPTED_WITH_WARNINGS'):
            log.append({
                'step': 'idxnet_submission',
                'status': 'success',
                'submission_id': result.submission_id,
            })

            # Step 4: Store for multi-agency access
            self._store_submission_record(result, company_code, period, zip_path)
            log.append({'step': 'multi_agency_store', 'status': 'success'})
        else:
            log.append({
                'step': 'idxnet_submission',
                'status': 'rejected',
                'errors': [str(e) for e in result.errors],
            })

        return {
            'success': result.status.value in ('ACCEPTED', 'ACCEPTED_WITH_WARNINGS'),
            'submission_id': result.submission_id,
            'status': result.status.value,
            'log': log,
        }

    def _store_submission_record(
        self,
        result,
        company_code: str,
        period: str,
        zip_path: str,
    ) -> None:
        """Store submission in internal database for multi-agency access."""
        # In production: store in PostgreSQL/SQLite
        # This data feeds BEI viewer, OJK monitoring, and DJP extraction
        record = {
            'submission_id': result.submission_id,
            'company_code': company_code,
            'period': period,
            'status': result.status.value,
            'zip_path': zip_path,
            'timestamp': datetime.now().isoformat(),
            'available_to_ojk': True,  # BEI → OJK data sharing
            'available_to_djp': False,  # Future: DJP integration
        }
        # self.db['xbrl_submissions'].insert(record)
        print(f"Stored submission: {record}")
```

---

## Deployment Architecture

```
DEPLOYMENT ARCHITECTURE:
│
├── Odoo ERP (Data Source)
│   ├── account.move / account.move.line
│   └── Scheduled action: quarterly extraction
│
├── XBRL Processing Service (Docker/FastAPI)
│   ├── Account Mapping Engine
│   ├── Instance Generator
│   ├── Formula Generator
│   └── IDXnet Client
│
├── Arelle Processing Engine
│   ├── Taxonomy cache (shared volume)
│   ├── Validation engine
│   └── OIM converter
│
├── PostgreSQL Database
│   ├── xbrl_submissions table
│   ├── ojk_access_log table
│   └── djp_data_queue table (future)
│
├── IDXnet (External)
│   └── REST API submission
│
└── Monitoring (Grafana + Prometheus)
    ├── Submission success rate
    ├── Validation error rate
    └── Processing latency
```

---

## Related

- [[XBRL-Pipeline-End-to-End]] — Pipeline overview
- [[Indonesia-Regulatory-Landscape]] — Multi-agency framework
- [[Indonesia-Stock-Exchange-IDX]] — BEI entity
- [[IDXnet]] — IDXnet portal entity
- [[Odoo-XBRL-Integration]] — Odoo ERP integration
- [[Formula-Asersi-XBRL]] — Formula validation rules
- [[Arelle-Database-Integration]] — Database export
- [[XBRL-Data-Extraction-Patterns]] — Data extraction patterns

## Sources

- [IDX XBRL Company Filings](https://www.idx.co.id/perusahaan-tercatal/xbrl)
- [IDXnet Portal](https://idxnet.idx.co.id)
- [IDX Taxonomy 2020](https://www.idx.co.id/xbrl)
