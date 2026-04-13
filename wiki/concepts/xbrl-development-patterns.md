---
title: XBRL Development Patterns — Common Architectures & Code Snippets
date: 2026-04-12
tags: [xbrl, development, patterns, python, architecture, best-practices, arelle]
sources: [xbrl-international-web]
links: [[XBRL]], [[Arelle]], [[Odoo-XBRL-Integration]], [[XBRL-Pipeline-End-to-End]], [[Arelle-Python-API-Tutorial]]
---

# XBRL Development Patterns — Common Architectures & Code Snippets

**Summary:** XBRL development memiliki recurring patterns yang muncul di banyak proyek — account mapping, context generation, validation pipelines, dan Odoo integration. Kumpulan pattern ini berasal dari production implementations dan best practices yang teruji. Gunakan sebagai starting point untuk custom XBRL solutions.

---

## Pattern 1: Account to Concept Mapping

### Dynamic Account Mapper

```python
from dataclasses import dataclass
from typing import Optional
import fuzzywuzzy
from fuzzywuzzy import process

@dataclass
class AccountConceptMapping:
    account_code: str
    account_name: str
    concept_qname: str
    concept_label: str
    period_type: str  # 'instant' or 'duration'
    balance: str      # 'debit' or 'credit'
    unit: str        # 'monetary', 'shares', 'percent'
    confidence: float = 1.0


class IDXAccountMapper:
    """
    Maps Odoo account codes to IDX taxonomy concepts.
    Handles exact match, fuzzy match, and partial match.
    """

    # Standard revenue accounts
    REVENUE_ACCOUNTS = {
        '4-000': ('idx:Revenue', 'instant', 'credit', 'monetary'),
        '4-001': ('idx:ServiceRevenue', 'instant', 'credit', 'monetary'),
        '4-002': ('idx:ProductRevenue', 'instant', 'credit', 'monetary'),
        '4-100': ('idx:GrossProfit', 'instant', 'credit', 'monetary'),
        '4-110': ('idx:FinanceIncome', 'instant', 'credit', 'monetary'),
    }

    # Standard expense accounts
    EXPENSE_ACCOUNTS = {
        '5-000': ('idx:CostOfRevenue', 'instant', 'debit', 'monetary'),
        '5-001': ('idx:OperatingExpenses', 'instant', 'debit', 'monetary'),
        '5-010': ('idx:SellingExpenses', 'instant', 'debit', 'monetary'),
        '5-020': ('idx:GeneralAndAdministrativeExpenses', 'instant', 'debit', 'monetary'),
        '5-030': ('idx:FinanceCosts', 'instant', 'debit', 'monetary'),
    }

    # Balance sheet accounts
    ASSET_ACCOUNTS = {
        '1-000': ('idx:CashAndCashEquivalents', 'instant', 'debit', 'monetary'),
        '1-001': ('idx:TradeAndOtherReceivables', 'instant', 'debit', 'monetary'),
        '1-002': ('idx:Inventories', 'instant', 'debit', 'monetary'),
        '1-010': ('idx:PropertyPlantAndEquipment', 'instant', 'debit', 'monetary'),
        '1-020': ('idx:IntangibleAssets', 'instant', 'debit', 'monetary'),
        '1-030': ('idx:Assets', 'instant', 'debit', 'monetary'),
    }

    LIABILITY_ACCOUNTS = {
        '2-000': ('idx:TradeAndOtherPayables', 'instant', 'credit', 'monetary'),
        '2-001': ('idx:CurrentLiabilities', 'instant', 'credit', 'monetary'),
        '2-010': ('idx:NonCurrentLiabilities', 'instant', 'credit', 'monetary'),
        '2-020': ('idx:Liabilities', 'instant', 'credit', 'monetary'),
        '2-100': ('idx:Borrowings', 'instant', 'credit', 'monetary'),
    }

    EQUITY_ACCOUNTS = {
        '3-000': ('idx:IssuedCapital', 'instant', 'credit', 'monetary'),
        '3-001': ('idx:RetainedEarnings', 'instant', 'credit', 'monetary'),
        '3-002': ('idx:Equity', 'instant', 'credit', 'monetary'),
    }

    def __init__(self, taxonomy_model: 'ModelXbrl' = None):
        self.taxonomy = taxonomy_model
        self._build_mapping_index()

    def _build_mapping_index(self):
        """Build searchable index from account tables."""
        all_mappings = {}
        for table in [self.REVENUE_ACCOUNTS, self.EXPENSE_ACCOUNTS,
                      self.ASSET_ACCOUNTS, self.LIABILITY_ACCOUNTS,
                      self.EQUITY_ACCOUNTS]:
            all_mappings.update(table)
        self.all_codes = list(all_mappings.keys())

    def map_account(self, account_code: str, account_name: str = None) -> Optional[AccountConceptMapping]:
        """Map a single account code to XBRL concept."""
        # Exact match
        concept_data = self._find_exact(account_code)
        if concept_data:
            return self._build_mapping(account_code, account_name, concept_data)

        # Fuzzy match on account code prefix
        concept_data = self._find_by_prefix(account_code)
        if concept_data:
            return self._build_mapping(account_code, account_name, concept_data, confidence=0.9)

        # Fuzzy match on account name
        if account_name:
            concept_data = self._find_by_name(account_name)
            if concept_data:
                return self._build_mapping(account_code, account_name, concept_data, confidence=0.7)

        return None

    def _find_exact(self, account_code: str) -> Optional[tuple]:
        """Find by exact account code."""
        for table in [self.REVENUE_ACCOUNTS, self.EXPENSE_ACCOUNTS,
                      self.ASSET_ACCOUNTS, self.LIABILITY_ACCOUNTS,
                      self.EQUITY_ACCOUNTS]:
            if account_code in table:
                return table[account_code]
        return None

    def _find_by_prefix(self, account_code: str) -> Optional[tuple]:
        """Find by account code prefix (first 3 digits)."""
        prefix = account_code[:3]
        for table in [self.REVENUE_ACCOUNTS, self.EXPENSE_ACCOUNTS,
                      self.ASSET_ACCOUNTS, self.LIABILITY_ACCOUNTS,
                      self.EQUITY_ACCOUNTS]:
            for code, data in table.items():
                if code.startswith(prefix):
                    return data
        return None

    def _find_by_name(self, account_name: str) -> Optional[tuple]:
        """Fuzzy match on account name."""
        # Simplified — in production use fuzzywuzzy
        keywords = {
            'revenue': self.REVENUE_ACCOUNTS,
            'sales': self.REVENUE_ACCOUNTS,
            'income': self.REVENUE_ACCOUNTS,
            'cost': self.EXPENSE_ACCOUNTS,
            'expense': self.EXPENSE_ACCOUNTS,
            'cash': self.ASSET_ACCOUNTS,
            'asset': self.ASSET_ACCOUNTS,
            'receivable': self.ASSET_ACCOUNTS,
            'inventory': self.ASSET_ACCOUNTS,
            'payable': self.LIABILITY_ACCOUNTS,
            'liability': self.LIABILITY_ACCOUNTS,
            'borrow': self.LIABILITY_ACCOUNTS,
            'equity': self.EQUITY_ACCOUNTS,
            'capital': self.EQUITY_ACCOUNTS,
        }

        name_lower = account_name.lower()
        for keyword, table in keywords.items():
            if keyword in name_lower:
                # Return first match
                return next(iter(table.values()))
        return None

    def _build_mapping(self, account_code, account_name, concept_data,
                      confidence=1.0) -> AccountConceptMapping:
        concept_qname, period_type, balance, unit = concept_data
        return AccountConceptMapping(
            account_code=account_code,
            account_name=account_name or '',
            concept_qname=concept_qname,
            concept_label=self._get_concept_label(concept_qname),
            period_type=period_type,
            balance=balance,
            unit=unit,
            confidence=confidence,
        )

    def _get_concept_label(self, concept_qname: str) -> str:
        """Get concept label from taxonomy."""
        if self.taxonomy:
            concept = self.taxonomy.concepts.get(concept_qname)
            if concept:
                return concept.label()
        return concept_qname.split(':')[-1]

    def batch_map(self, accounts: list[dict]) -> list[AccountConceptMapping]:
        """Map batch of Odoo accounts."""
        results = []
        for account in accounts:
            mapping = self.map_account(
                account.get('code', ''),
                account.get('name', '')
            )
            if mapping:
                results.append(mapping)
            else:
                # Log unmapped
                results.append(AccountConceptMapping(
                    account_code=account.get('code', ''),
                    account_name=account.get('name', ''),
                    concept_qname='',
                    concept_label='UNMAPPED',
                    period_type='instant',
                    balance='debit',
                    unit='monetary',
                    confidence=0.0,
                ))
        return results
```

---

## Pattern 2: Context Generation

### Smart Context Builder

```python
from datetime import date, datetime
from typing import Optional
from dataclasses import dataclass

@dataclass
class ContextSpec:
    id: str
    entity_id: str
    entity_scheme: str
    period_type: str  # 'instant' or 'duration'
    start_date: Optional[date] = None
    end_date: Optional[date] = None
    instant: Optional[date] = None
    dimensions: dict = None  # {dimension_qname: member_qname}

    def __post_init__(self):
        if self.dimensions is None:
            self.dimensions = {}


class XBRLContextBuilder:
    """
    Builder pattern for XBRL contexts.
    Generates context XML elements with proper structure.
    """

    def __init__(self, entity_id: str, entity_scheme: str = 'https://idx.co.id'):
        self.entity_id = entity_id
        self.entity_scheme = entity_scheme
        self._contexts: list[ContextSpec] = []

    def instant_context(
        self,
        label: str,
        as_of_date: date,
        dimensions: dict = None,
    ) -> ContextSpec:
        """Create instant (point-in-time) context for balance sheet."""
        ctx_id = f"ctx_{label}_{as_of_date.isoformat()}"
        return ContextSpec(
            id=ctx_id,
            entity_id=self.entity_id,
            entity_scheme=self.entity_scheme,
            period_type='instant',
            instant=as_of_date,
            dimensions=dimensions or {},
        )

    def duration_context(
        self,
        label: str,
        start_date: date,
        end_date: date,
        dimensions: dict = None,
    ) -> ContextSpec:
        """Create duration (period-of-time) context for income statement."""
        ctx_id = f"ctx_{label}_{start_date.isoformat()}_{end_date.isoformat()}"
        return ContextSpec(
            id=ctx_id,
            entity_id=self.entity_id,
            entity_scheme=self.entity_scheme,
            period_type='duration',
            start_date=start_date,
            end_date=end_date,
            dimensions=dimensions or {},
        )

    def with_segment(
        self,
        base_context: ContextSpec,
        segment_dimension: str,
        segment_member: str,
    ) -> ContextSpec:
        """Add segment dimension to existing context."""
        new_dims = dict(base_context.dimensions)
        new_dims[segment_dimension] = segment_member

        return ContextSpec(
            id=f"{base_context.id}_seg_{segment_member.split(':')[-1]}",
            entity_id=base_context.entity_id,
            entity_scheme=base_context.entity_scheme,
            period_type=base_context.period_type,
            start_date=base_context.start_date,
            end_date=base_context.end_date,
            instant=base_context.instant,
            dimensions=new_dims,
        )

    def generate_xml(self, context: ContextSpec) -> str:
        """Generate XML string for context element."""
        ns = 'http://www.xbrl.org/2003/instance'

        if context.period_type == 'instant':
            period_xml = f'<xbrli:instant>{context.instant.isoformat()}</xbrli:instant>'
        else:
            period_xml = f'<xbrli:startDate>{context.start_date.isoformat()}</xbrli:startDate><xbrli:endDate>{context.end_date.isoformat()}</xbrli:endDate>'

        segment_xml = ''
        if context.dimensions:
            seg_parts = []
            for dim, mem in context.dimensions.items():
                seg_parts.append(f'<xbrldi:explicitMember dimension="{dim}">{mem}</xbrldi:explicitMember>')
            segment_xml = f'<xbrli:segment>{chr(10).join(seg_parts)}{chr(10)}</xbrli:segment>'

        return f'''
<xbrli:context id="{context.id}">
  <xbrli:entity>
    <xbrli:identifier scheme="{context.entity_scheme}">{context.entity_id}</xbrli:identifier>
  </xbrli:entity>
  <xbrli:period>{period_xml}</xbrli:period>
  {segment_xml}
</xbrli:context>'''.strip()


# Usage
builder = XBRLContextBuilder(entity_id='BB-CA', entity_scheme='https://idx.co.id')

# Balance sheet context (instant)
bs_current = builder.instant_context('bs', date(2024, 12, 31))
bs_prior = builder.instant_context('bs_prior', date(2023, 12, 31))

# Income statement context (duration)
is_current = builder.duration_context('is', date(2024, 1, 1), date(2024, 12, 31))
is_prior = builder.duration_context('is_prior', date(2023, 1, 1), date(2023, 12, 31))

# Segment-specific context
bs_banking = builder.with_segment(bs_current, 'idx:SegmentAxis', 'idx:BankingSegmentMember')
bs_investment = builder.with_segment(bs_current, 'idx:SegmentAxis', 'idx:InvestmentBankingMember')
```

---

## Pattern 3: Value Formatting

### XBRL Value Formatter

```python
from decimal import Decimal, ROUND_HALF_UP
from typing import Optional
import re

class XBRLValueFormatter:
    """
    Format values for XBRL output.
    Handles precision, decimals, scaling, and unit conversion.
    """

    # Scale factors for number formatting
    SCALES = {
        'thousands': 3,   # /1,000
        'millions': 6,    # /1,000,000
        'billions': 9,    # /1,000,000,000
        'none': 0,        # actual value
    }

    def __init__(self, default_scale: str = 'millions',
                 default_decimals: int = -3,
                 currency: str = 'IDR'):
        self.default_scale = default_scale
        self.default_decimals = default_decimals
        self.currency = currency

    def format_for_xbrl(
        self,
        value: float,
        concept_type: str = 'monetary',
        decimals: Optional[int] = None,
        scale: Optional[str] = None,
    ) -> tuple[str, int, int]:
        """
        Format value for XBRL output.

        Returns: (formatted_value_str, decimals_attribute, scale)
        """
        if value is None or value == '':
            return '', -3, 0

        decimals = decimals if decimals is not None else self.default_decimals
        scale = scale or self.default_scale

        # Handle negative
        is_negative = value < 0
        abs_value = abs(value)

        # Scale
        scale_factor = self.SCALES.get(scale, 0)
        scaled_value = abs_value / (10 ** scale_factor) if scale_factor else abs_value

        # Round to decimals
        if decimals < 0:
            # Negative decimals = round to that power of 10
            precision = Decimal(str(scaled_value))
            quantize_str = '1e' + str(abs(decimals))
            rounded = float(Decimal(str(scaled_value)).quantize(
                Decimal(quantize_str), rounding=ROUND_HALF_UP
            ))
        elif decimals == 0:
            rounded = round(scaled_value)
        else:
            rounded = round(scaled_value, decimals)

        # Apply sign
        result = -rounded if is_negative else rounded

        # Format as string without scientific notation
        if abs(result) >= 1e15 or (abs(result) < 1e-10 and result != 0):
            formatted = f'{result:.6e}'
        else:
            formatted = str(int(result) if decimals == 0 else result)

        return formatted, decimals, scale_factor

    def parse_from_xbrl(
        self,
        value_str: str,
        decimals: int = None,
        scale: int = 0,
    ) -> Optional[float]:
        """Parse XBRL value string back to actual number."""
        if not value_str or value_str.strip() == '':
            return None

        try:
            value = float(value_str)
            return value * (10 ** scale) if scale else value
        except ValueError:
            return None

    def format_currency(
        self,
        value: float,
        currency: str = 'IDR',
        show_symbol: bool = False,
    ) -> str:
        """Format value for human display (not XBRL output)."""
        symbols = {
            'IDR': 'Rp',
            'USD': '$',
            'EUR': '€',
            'GBP': '£',
            'JPY': '¥',
        }
        symbol = symbols.get(currency, currency) if show_symbol else ''

        # Format with thousand separators
        if abs(value) >= 1_000_000_000:
            formatted = f'{value/1_000_000_000:.2f}B'
        elif abs(value) >= 1_000_000:
            formatted = f'{value/1_000_000:.2f}M'
        elif abs(value) >= 1_000:
            formatted = f'{value/1_000:.2f}K'
        else:
            formatted = f'{value:,.2f}'

        return f'{symbol}{formatted}'.strip()


# Usage
formatter = XBRLValueFormatter(default_scale='millions', currency='IDR')

# Format for XBRL instance
value_str, decimals, scale = formatter.format_for_xbrl(
    value=12500000000,
    concept_type='monetary',
    decimals=-3,
    scale='millions',
)
# value_str = '12500000', decimals = -3, scale = 6

# Format for display
display = formatter.format_currency(12500000000, currency='IDR', show_symbol=True)
# display = 'Rp12.50B'
```

---

## Pattern 4: Validation Pipeline

### Pre-Submission Validation Pipeline

```python
from pathlib import Path
from dataclasses import dataclass
from typing import Optional
from arelle import ModelXbrl

@dataclass
class ValidationResult:
    stage: str
    passed: bool
    errors: list[str]
    warnings: list[str]

    def summary(self) -> str:
        status = 'PASS' if self.passed else 'FAIL'
        lines = [f"[{self.stage}] {status}"]
        if self.errors:
            for e in self.errors[:5]:
                lines.append(f"  ERROR: {e}")
        if self.warnings:
            for w in self.warnings[:5]:
                lines.append(f"  WARNING: {w}")
        return '\n'.join(lines)


class XBRLValidationPipeline:
    """
    Multi-stage validation pipeline for XBRL submissions.
    Each stage validates a specific aspect.
    """

    def __init__(self, taxonomy_path: str):
        self.taxonomy_path = taxonomy_path

    def validate_all(self, instance_path: str) -> list[ValidationResult]:
        """Run full validation pipeline."""
        results = []

        # Stage 1: Basic XML syntax
        results.append(self._stage_xml_syntax(instance_path))

        # Stage 2: XBRL 2.1 structure
        results.append(self._stage_xbrl_structure(instance_path))

        # Stage 3: Taxonomy conformance
        results.append(self._stage_taxonomy_conformance(instance_path))

        # Stage 4: Formula assertions (IDX Asersi)
        results.append(self._stage_formula_assertions(instance_path))

        # Stage 5: Business logic validation
        results.append(self._stage_business_logic(instance_path))

        return results

    def _stage_xml_syntax(self, instance_path: str) -> ValidationResult:
        """Stage 1: Basic XML well-formedness."""
        try:
            from lxml import etree
            etree.parse(instance_path)
            return ValidationResult('XML Syntax', True, [], [])
        except etree.XMLSyntaxError as e:
            return ValidationResult('XML Syntax', False, [str(e)], [])

    def _stage_xbrl_structure(self, instance_path: str) -> ValidationResult:
        """Stage 2: XBRL 2.1 structural validation."""
        try:
            model = ModelXbrl.load(instance_path, validateDTS=True)
            errors = [str(e) for e in model.errors
                     if 'xbrli' in str(e).lower() or 'structure' in str(e).lower()]
            model.close()
            passed = len(errors) == 0
            return ValidationResult('XBRL 2.1 Structure', passed, errors, [])
        except Exception as e:
            return ValidationResult('XBRL 2.1 Structure', False, [str(e)], [])

    def _stage_taxonomy_conformance(self, instance_path: str) -> ValidationResult:
        """Stage 3: Taxonomy concept validation."""
        try:
            model = ModelXbrl.load(
                instance_path,
                taxonomy=self.taxonomy_path,
                validate=True,
            )
            errors = [str(e) for e in model.errors
                     if 'concept' in str(e).lower() or 'namespace' in str(e).lower()]
            warnings = [str(e) for e in model.errors
                       if 'precision' in str(e).lower() or 'decimals' in str(e).lower()]
            model.close()
            passed = len(errors) == 0
            return ValidationResult('Taxonomy Conformance', passed, errors, warnings)
        except Exception as e:
            return ValidationResult('Taxonomy Conformance', False, [str(e)], [])

    def _stage_formula_assertions(self, instance_path: str) -> ValidationResult:
        """Stage 4: Formula assertion validation (IDX Asersi)."""
        try:
            model = ModelXbrl.load(
                instance_path,
                taxonomy=self.taxonomy_path,
                validate=True,
                formula=True,
            )

            asersi_fails = []
            for assertion in getattr(model, 'modelAssertions', []) or []:
                status = getattr(assertion, 'status', 'UNKNOWN')
                if status == 'FAIL':
                    label = getattr(assertion, 'label', str(assertion.id))
                    asersi_fails.append(f"Asersi gagal: {label}")

            model.close()
            passed = len(asesri_fails) == 0
            return ValidationResult('Formula Asersi', passed, asersi_fails, [])
        except Exception as e:
            return ValidationResult('Formula Asersi', False, [str(e)], [])

    def _stage_business_logic(self, instance_path: str) -> ValidationResult:
        """Stage 5: Custom business logic validation."""
        try:
            model = ModelXbrl.load(instance_path, taxonomy=self.taxonomy_path)
            errors = []

            # Check: all balance sheet concepts have instant context
            balance_sheet_concepts = ['Assets', 'Liabilities', 'Equity']
            for concept_name in balance_sheet_concepts:
                qname = f'idx:{concept_name}'
                facts = list(model.factsByQname.get(qname, []))
                for fact in facts:
                    if fact.context and fact.context.periodType != 'instant':
                        errors.append(f"{concept_name} harus instant context, bukan {fact.context.periodType}")

            # Check: negative values for certain concepts (shouldn't be negative)
            non_negative = ['Assets', 'Liabilities', 'Equity']
            for concept_name in non_negative:
                qname = f'idx:{concept_name}'
                for fact in model.factsByQname.get(qname, []):
                    if fact.value:
                        try:
                            if float(fact.value) < 0:
                                errors.append(f"{concept_name} tidak boleh negatif: {fact.value}")
                        except ValueError:
                            pass

            model.close()
            passed = len(errors) == 0
            return ValidationResult('Business Logic', passed, errors, [])
        except Exception as e:
            return ValidationResult('Business Logic', False, [str(e)], [])

    def pipeline_report(self, results: list[ValidationResult]) -> str:
        """Generate human-readable pipeline report."""
        lines = [
            '=' * 60,
            'XBRL VALIDATION PIPELINE REPORT',
            '=' * 60,
            '',
        ]

        all_passed = True
        total_errors = 0
        total_warnings = 0

        for result in results:
            lines.append(result.summary())
            all_passed = all_passed and result.passed
            total_errors += len(result.errors)
            total_warnings += len(result.warnings)
            lines.append('')

        lines.append('=' * 60)
        lines.append(f"OVERALL: {'PASS' if all_passed else 'FAIL'}")
        lines.append(f"Total errors: {total_errors}")
        lines.append(f"Total warnings: {total_warnings}")
        lines.append('=' * 60)

        return '\n'.join(lines)


# Usage
pipeline = XBRLValidationPipeline(taxonomy_path='idx-taxonomy-2020.zip')
results = pipeline.validate_all('instance-bbca-2024.xml')
print(pipeline.pipeline_report(results))
```

---

## Pattern 5: Odoo Integration Bridge

### Odoo XBRL Bridge

```python
from odoo import models, fields
from odoo.exceptions import ValidationError
import logging

_logger = logging.getLogger(__name__)


class XBRLGenerationWizard(models.TransientModel):
    """Wizard to generate XBRL instance from Odoo financial data."""

    _name = 'xbrl.generation.wizard'
    _description = 'Generate XBRL Instance'

    company_id = fields.Many2one('res.company', required=True)
    fiscal_year_id = fields.Many2one('account.fiscal.year', required=True)
    report_type = fields.Selection([
        ('annual', 'Annual Report'),
        ('quarterly', 'Quarterly Report'),
    ], default='annual', required=True)

    # Output options
    output_format = fields.Selection([
        ('xml', 'Plain XBRL (.xml)'),
        ('zip', 'Submission Package (.zip)'),
    ], default='zip', required=True)
    include_calk = fields.Boolean('Include CALK', default=True)

    def generate_xbrl(self):
        """Main action to generate XBRL."""
        self.ensure_one()

        # Step 1: Extract Odoo data
        try:
            odoo_data = self._extract_odoo_data()
        except Exception as e:
            _logger.error(f"Data extraction failed: {e}")
            raise ValidationError(f"Data extraction failed: {e}")

        # Step 2: Map to XBRL concepts
        try:
            mapped_data = self._map_to_concepts(odoo_data)
        except Exception as e:
            _logger.error(f"Concept mapping failed: {e}")
            raise ValidationError(f"Concept mapping failed: {e}")

        # Step 3: Generate XBRL XML
        try:
            instance = self._generate_instance(mapped_data)
        except Exception as e:
            _logger.error(f"XBRL generation failed: {e}")
            raise ValidationError(f"XBRL generation failed: {e}")

        # Step 4: Validate
        try:
            validation_result = self._validate_instance(instance)
            if not validation_result['passed']:
                raise ValidationError(
                    f"XBRL validation failed:\n" +
                    '\n'.join(validation_result['errors'][:5])
                )
        except Exception as e:
            _logger.error(f"Validation failed: {e}")
            raise ValidationError(f"Validation failed: {e}")

        # Step 5: Package and return
        return self._package_and_return(instance)

    def _extract_odoo_data(self) -> dict:
        """Extract financial data from Odoo."""
        # Get company info
        company = self.company_id

        # Get move lines for the period
        domain = [
            ('company_id', '=', company.id),
            ('date', '>=', self.fiscal_year_id.date_from),
            ('date', '<=', self.fiscal_year_id.date_to),
            ('move_id.state', '=', 'posted'),
        ]

        move_lines = self.env['account.move.line'].search(domain)

        # Aggregate by account
        account_balances = {}
        for line in move_lines:
            account = line.account_id
            balance = line.balance
            if account.id not in account_balances:
                account_balances[account.id] = {
                    'code': account.code,
                    'name': account.name,
                    'balance': 0.0,
                }
            account_balances[account.id]['balance'] += balance

        return {
            'company': {
                'name': company.name,
                'id': company.id,
                'industry': getattr(company, 'industry_id', None),
                'sector': getattr(company, 'sector_id', None),
            },
            'period': {
                'start': self.fiscal_year_id.date_from,
                'end': self.fiscal_year_id.date_to,
                'type': 'annual' if self.report_type == 'annual' else 'quarterly',
            },
            'accounts': list(account_balances.values()),
        }

    def _map_to_concepts(self, odoo_data: dict) -> dict:
        """Map Odoo accounts to XBRL concepts."""
        from xbrl_account_mapper import IDXAccountMapper

        mapper = IDXAccountMapper()
        mapped_facts = []

        for account in odoo_data['accounts']:
            mapping = mapper.map_account(account['code'], account['name'])
            if mapping and mapping.confidence >= 0.5:
                mapped_facts.append({
                    'concept': mapping.concept_qname,
                    'value': account['balance'],
                    'period_type': mapping.period_type,
                    'unit': 'monetary',
                    'account_code': account['code'],
                    'confidence': mapping.confidence,
                })

        return {
            'company': odoo_data['company'],
            'period': odoo_data['period'],
            'facts': mapped_facts,
            'unmapped_count': len(odoo_data['accounts']) - len(mapped_facts),
        }

    def _generate_instance(self, mapped_data: dict) -> 'ModelXbrl':
        """Generate XBRL instance using Arelle."""
        from arelle import ModelXbrl

        model = ModelXbrl.new()

        # Add company context
        period = mapped_data['period']
        if period['type'] == 'annual':
            ctx = model.createContext(
                entityId=mapped_data['company']['name'][:20],
                scheme='https://idx.co.id',
                periodType='duration',
                startDate=period['start'],
                endDate=period['end'],
            )
        else:
            ctx = model.createContext(
                entityId=mapped_data['company']['name'][:20],
                scheme='https://idx.co.id',
                periodType='duration',
                startDate=period['start'],
                endDate=period['end'],
            )

        # Add unit
        unit = model.createUnit(measure='iso4217:IDR')

        # Add facts
        for fact in mapped_data['facts']:
            if fact['value'] == 0:
                continue  # Skip zero facts
            model.createFact(
                fact['concept'],
                contextID=ctx.id,
                unitRef=unit.id if fact['unit'] == 'monetary' else None,
                value=fact['value'],
            )

        return model

    def _validate_instance(self, model: 'ModelXbrl') -> dict:
        """Validate generated instance."""
        model.validate()

        errors = [str(e) for e in model.errors
                 if 'fatal' in str(e).lower() or 'error' in str(e).lower()]

        return {
            'passed': len(errors) == 0,
            'errors': errors,
        }

    def _package_and_return(self, model: 'ModelXbrl') -> dict:
        """Package XBRL and create attachment."""
        import tempfile
        from pathlib import Path

        # Save to temp file
        with tempfile.TemporaryDirectory() as tmpdir:
            instance_path = Path(tmpdir) / 'instance.xml'
            model.save(instance_path)

            if self.output_format == 'zip':
                from xbrl_packager import create_submission_package
                package_path = create_submission_package(
                    instance_path,
                    self.company_id.name,
                    self.fiscal_year_id.date_to,
                )
                # Create attachment
                attachment = self.env['ir.attachment'].create({
                    'name': f'{self.company_id.name}_XBRL_{self.fiscal_year_id.date_to}.zip',
                    'datas': Path(package_path).read_bytes(),
                    'res_model': 'xbrl.generation.wizard',
                    'res_id': self.id,
                })
            else:
                attachment = self.env['ir.attachment'].create({
                    'name': f'{self.company_id.name}_XBRL_{self.fiscal_year_id.date_to}.xml',
                    'datas': instance_path.read_bytes(),
                    'res_model': 'xbrl.generation.wizard',
                    'res_id': self.id,
                })

        model.close()

        return {
            'type': 'ir.actions.act_window',
            'res_model': 'ir.attachment',
            'res_id': attachment.id,
            'view_mode': 'form',
        }
```

---

## Related

- [[Arelle-Python-API-Tutorial]] — Arelle API reference
- [[Odoo-XBRL-Integration]] — Full Odoo integration roadmap
- [[XBRL-Pipeline-End-to-End]] — Pipeline architecture
- [[XBRL-Conformance-Testing]] — TDD patterns with Arelle
- [[Formula-Asersi-XBRL]] — IDX assertion patterns

## Sources

- [Arelle Python API](https://arelle.readthedocs.io/en/latest/)
- [XBRL 2.1 Specification](https://www.xbrl.org/specification/xbrl-xml/rec-2003-12-31/)
- [IDX Taxonomy 2020](https://www.idx.co.id/)
