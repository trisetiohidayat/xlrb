---
title: XBRL-GL — Global Ledger Format for ERP Integration
date: 2026-04-13
tags: [xbrl, xbrl-gl, ERP, global-ledger, integration, data-exchange, accounting]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-OIM-Future]], [[Odoo-XBRL-Integration]], [[XBRL-Data-Exchange-Formats]], [[XBRL-Taxonomy-Authoring]]
---

# XBRL-GL — Global Ledger Format for ERP Integration

**Summary:** XBRL-GL (Global Ledger) adalah spesifikasi XBRL yang merepresentasikan accounting ledger entries secara granular — level transaksi individual. XBRL-GL bisa menjadi jembatan antara ERP systems (seperti Odoo) dan XBRL-based regulatory reporting, memungkinkan extraction data langsung dari general ledger tanpa mapping manual ke financial statement concepts.

---

## What is XBRL-GL?

### Conceptual Overview

```
XBRL-GL vs XBRL INSTANCE:
│
├── XBRL Instance (Financial Statements)
│   ├── Aggregated facts: Total Assets, Net Revenue
│   ├── Pre-computed: Already calculated by accounting rules
│   ├── Purpose: Regulatory filing, investor analysis
│   └── Example: <idx:Assets contextRef="FY2024">852340000</idx:Assets>
│
└── XBRL-GL (Transaction-level)
    ├── Granular entries: Every journal entry, line by line
    ├── Raw data: Pre-aggregation, unprocessed
    ├── Purpose: Data exchange between accounting systems
    └── Example: <gl:Amount>500000</gl:Amount>, <gl:DebitCredit>Debit</gl:DebitCredit>

BRIDGE ROLE:
ERP (Odoo) → XBRL-GL (raw ledger) → XBRL Taxonomy Mapping → XBRL Instance (filing)
```

### XBRL-GL vs Other Formats

| Aspect | XBRL-GL | XBRL Instance | xBRL-JSON (OIM) |
|--------|----------|---------------|------------------|
| **Granularity** | Transaction-level | Aggregated facts | Fact-level |
| **Purpose** | ERP ↔ accounting system exchange | Regulatory filing | Modern consumption |
| **Accounting Rules** | None (raw data) | Implicit | None |
| **Complexity** | High (many entries) | Medium | Low |
| **Indonesia Use** | Not used (gap) | Mandatory (BEI) | Future |
| **Adoption** | Low globally | Mandatory in many jurisdictions | Growing (REC 2024) |

---

## XBRL-GL Schema Structure

### Core Elements

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- XBRL-GL: Global Ledger Schema -->
<!-- Namespace: http://www.xbrl.org/GL/schema/2014-03-25 -->

<!-- Entry Point Document -->
<xbrlGL:accountingEntries xmlns:xbrlGL="http://www.xbrl.org/GL/schema/2014-03-25">
  <xbrlGL:header>
    <xbrlGL:creationDate>2024-12-31T23:59:59</xbrlGL:creationDate>
    <xbrlGL:reportingEntity>PT Contoh Tbk</xbrlGL:reportingEntity>
    <xbrlGL:sourceSystem>Odoo 17</xbrlGL:sourceSystem>
    <xbrlGL:sourceSystemDescription>Enterprise ERP</xbrlGL:sourceSystemDescription>
  </xbrlGL:header>

  <!-- Journal Entry -->
  <xbrlGL:journalEntry>
    <xbrlGL:entryDate>2024-12-31</xbrlGL:entryDate>
    <xbrlGL:entryNumber>JE-2024-001234</xbrlGL:entryNumber>
    <xbrlGL:entryType>Adjustment</xbrlGL:entryType>
    <xbrlGL:description>Year-end accruals</xbrlGL:description>
    <xbrlGL:creator>system</xbrlGL:creator>

    <!-- Line Items -->
    <xbrlGL:accountingLines>
      <xbrlGL:accountingLine>
        <!-- Account Reference -->
        <xbrlGL:account>
          <xbrlGL:id>ACCT-6100</xbrlGL:id>
          <xbrlGL:address>6100</xbrlGL:address>  <!-- Odoo account code -->
          <xbrlGL:name>Cost of Goods Sold</xbrlGL:name>
        </xbrlGL:account>

        <!-- Amount -->
        <xbrlGL:amount debitCredit="Debit" currency="IDR">
          <xbrlGL:value>15000000</xbrlGL:value>
        </xbrlGL:amount>

        <!-- Dimensions (optional) -->
        <xbrlGL:dimensions>
          <xbrlGL:dimension>
            <xbrlGL:dimensionId>IndustrySegment</xbrlGL:dimensionId>
            <xbrlGL:dimensionValue>Manufacturing</xbrlGL:dimensionValue>
          </xbrlGL:dimension>
          <xbrlGL:dimension>
            <xbrlGL:dimensionId>Geography</xbrlGL:dimensionId>
            <xbrlGL:dimensionValue>Indonesia</xbrlGL:dimensionValue>
          </xbrlGL:dimension>
        </xbrlGL:dimensions>

        <!-- Counterparty (optional) -->
        <xbrlGL:counterparty>
          <xbrlGL:entityName>PT SupplierABC</xbrlGL:entityName>
          <xbrlGL:entityIdentifier scheme="TIN">01.234.567.8-012.000</xbrlGL:entityIdentifier>
        </xbrlGL:counterparty>

        <!-- Additional info -->
        <xbrlGL:memo>Accrual for Q4 2024 COGS</xbrlGL:memo>
        <xbrlGL:postedDate>2024-12-31</xbrlGL:postedDate>
        <xbrlGL:postingStatus>Posted</xbrlGL:postingStatus>
      </xbrlGL:accountingLine>

      <xbrlGL:accountingLine>
        <xbrlGL:account>
          <xbrlGL:id>ACCT-2100</xbrlGL:id>
          <xbrlGL:address>2100</xbrlGL:address>  <!-- Accounts Payable -->
          <xbrlGL:name>Accounts Payable</xbrlGL:name>
        </xbrlGL:account>
        <xbrlGL:amount debitCredit="Credit" currency="IDR">
          <xbrlGL:value>15000000</xbrlGL:value>
        </xbrlGL:amount>
      </xbrlGL:accountingLine>
    </xbrlGL:accountingLines>
  </xbrlGL:journalEntry>
</xbrlGL:accountingEntries>
```

---

## XBRL-GL to XBRL Instance Pipeline

### Odoo → XBRL-GL → XBRL Instance Flow

```python
"""
XBRL-GL Generation and Transformation Pipeline
Converts Odoo general ledger entries to XBRL-GL,
then maps to XBRL Instance for BEI filing.
"""
from dataclasses import dataclass
from datetime import date, datetime
from decimal import Decimal
from typing import Optional
from lxml import etree

@dataclass
class JournalEntryLine:
    """Represents a single journal entry line."""
    account_id: str
    account_code: str
    account_name: str
    debit: Decimal
    credit: Decimal
    currency: str
    partner_id: Optional[str] = None
    partner_name: Optional[str] = None
    move_id: int
    move_name: str
    date: date
    description: Optional[str] = None
    product_id: Optional[str] = None
    product_name: Optional[str] = None
    tax_id: Optional[str] = None
    analytic_account_id: Optional[str] = None


@dataclass
class XBRLGLGenerator:
    """Generates XBRL-GL documents from Odoo journal entries."""

    GL_NAMESPACE = "http://www.xbrl.org/GL/schema/2014-03-25"
    XSI_NAMESPACE = "http://www.w3.org/2001/XMLSchema-instance"

    def __init__(self, company_name: str, source_system: str):
        self.company_name = company_name
        self.source_system = source_system
        self.entries: list[etree._Element] = []

    def add_journal_entry(self, lines: list[JournalEntryLine]) -> None:
        """Add a journal entry to the XBRL-GL document."""
        ns = self.GL_NAMESPACE

        entry_el = etree.Element(f"{{{ns}}}journalEntry")

        if not lines:
            return

        first_line = lines[0]

        # Entry metadata
        entry_number = etree.SubElement(entry_el, f"{{{ns}}}entryNumber")
        entry_number.text = first_line.move_name

        entry_date = etree.SubElement(entry_el, f"{{{ns}}}entryDate")
        entry_date.text = first_line.date.strftime('%Y-%m-%d')

        entry_type = etree.SubElement(entry_el, f"{{{ns}}}entryType")
        entry_type.text = "Standard"  # Regular journal entry

        desc = etree.SubElement(entry_el, f"{{{ns}}}description")
        desc.text = first_line.description or f"Journal Entry {first_line.move_name}"

        # Accounting lines
        lines_el = etree.SubElement(entry_el, f"{{{ns}}}accountingLines")

        for line in lines:
            line_el = etree.SubElement(lines_el, f"{{{ns}}}accountingLine")

            # Account
            acct_el = etree.SubElement(line_el, f"{{{ns}}}account")
            addr_el = etree.SubElement(acct_el, f"{{{ns}}}address")
            addr_el.text = line.account_code
            name_el = etree.SubElement(acct_el, f"{{{ns}}}name")
            name_el.text = line.account_name
            id_el = etree.SubElement(acct_el, f"{{{ns}}}id")
            id_el.text = line.account_id

            # Amount (debit or credit)
            amt_el = etree.SubElement(line_el, f"{{{ns}}}amount")
            dc_el = etree.SubElement(amt_el, f"{{{ns}}}debitCredit")

            if line.debit > 0:
                dc_el.text = "Debit"
                val_el = etree.SubElement(amt_el, f"{{{ns}}}value")
                val_el.text = str(line.debit)
            else:
                dc_el.text = "Credit"
                val_el = etree.SubElement(amt_el, f"{{{ns}}}value")
                val_el.text = str(line.credit)

            curr_el = etree.SubElement(amt_el, f"{{{ns}}}currency")
            curr_el.text = line.currency

            # Counterparty
            if line.partner_id:
                cp_el = etree.SubElement(line_el, f"{{{ns}}}counterparty")
                cp_name = etree.SubElement(cp_el, f"{{{ns}}}entityName")
                cp_name.text = line.partner_name or "Unknown"

            # Memo
            if line.description:
                memo_el = etree.SubElement(line_el, f"{{{ns}}}memo")
                memo_el.text = line.description

        self.entries.append(entry_el)

    def build(self) -> etree._Element:
        """Build the complete XBRL-GL document."""
        ns = self.GL_NAMESPACE

        root = etree.Element(
            f"{{{ns}}}accountingEntries",
            nsmap={'xbrlGL': ns, 'xsi': self.XSI_NAMESPACE},
        )

        # Header
        header_el = etree.SubElement(root, f"{{{ns}}}header")
        creation_date = etree.SubElement(header_el, f"{{{ns}}}creationDate")
        creation_date.text = datetime.now().strftime('%Y-%m-%dT%H:%M:%S')
        entity_el = etree.SubElement(header_el, f"{{{ns}}}reportingEntity")
        entity_el.text = self.company_name
        src_el = etree.SubElement(header_el, f"{{{ns}}}sourceSystem")
        src_el.text = self.source_system
        src_desc = etree.SubElement(header_el, f"{{{ns}}}sourceSystemDescription")
        src_desc.text = "Odoo ERP"

        # Entries
        for entry in self.entries:
            root.append(entry)

        return root

    def save(self, path: str) -> None:
        tree = etree.ElementTree(self.build())
        tree.write(
            path,
            xml_declaration=True,
            encoding='UTF-8',
            pretty_print=True,
        )


class XBRLGLToInstanceTransformer:
    """Transform XBRL-GL into XBRL instance for regulatory filing."""

    def __init__(self, xbrl_gl_path: str):
        self.xbrl_gl_path = xbrl_gl_path
        self.tree = etree.parse(xbrl_gl_path)
        self.ns = {'gl': 'http://www.xbrl.org/GL/schema/2014-03-25'}

    def aggregate_by_account(
        self,
        start_date: date,
        end_date: date,
        account_codes: list[str],
    ) -> dict[str, Decimal]:
        """Aggregate XBRL-GL entries by account code."""
        totals: dict[str, Decimal] = {}

        entries = self.tree.findall('.//gl:journalEntry', self.ns)
        for entry in entries:
            entry_date_str = entry.findtext('gl:entryDate', '', self.ns)
            if entry_date_str:
                entry_date = datetime.strptime(entry_date_str, '%Y-%m-%d').date()
                if start_date <= entry_date <= end_date:
                    for line in entry.findall('.//gl:accountingLine', self.ns):
                        acct_addr = line.findtext('.//gl:address', '', self.ns)
                        if acct_addr in account_codes:
                            amt_el = line.find('.//gl:amount', self.ns)
                            if amt_el is not None:
                                dc = amt_el.findtext('gl:debitCredit', '', self.ns)
                                val_str = amt_el.findtext('gl:value', '0', self.ns)
                                val = Decimal(val_str or '0')
                                if acct_addr not in totals:
                                    totals[acct_addr] = Decimal('0')
                                if dc == 'Debit':
                                    totals[acct_addr] += val
                                else:
                                    totals[acct_addr] -= val

        return totals

    def generate_trial_balance(
        self,
        end_date: date,
        account_map: dict[str, str],
    ) -> dict:
        """
        Generate trial balance from XBRL-GL.
        account_map: {odoo_code: xbrl_concept} e.g. {'1100': 'CashAndCashEquivalents'}
        """
        # Account codes we care about
        all_codes = list(account_map.keys())

        # Aggregate from XBRL-GL
        totals = self.aggregate_by_account(
            start_date=date(1900, 1, 1),
            end_date=end_date,
            account_codes=all_codes,
        )

        # Map to XBRL concepts
        xbrl_facts = {}
        for code, concept in account_map.items():
            if code in totals:
                xbrl_facts[concept] = float(totals[code])

        return xbrl_facts


# ---- Usage Example ----
def odoo_to_xbrl_gl_pipeline(env, company_id: int, start_date: date, end_date: date):
    """Full pipeline: Odoo → XBRL-GL → XBRL Instance."""
    from odoo import models

    # Step 1: Extract journal entries from Odoo
    entries = env['account.move'].search([
        ('date', '>=', start_date),
        ('date', '<=', end_date),
        ('company_id', '=', company_id),
        ('state', '=', 'posted'),
    ])

    generator = XBRLGLGenerator(
        company_name="PT Contoh Tbk",
        source_system="Odoo 17",
    )

    for entry in entries:
        lines = []
        for line in entry.line_ids:
            lines.append(JournalEntryLine(
                account_id=str(line.account_id.id),
                account_code=line.account_id.code,
                account_name=line.account_id.name,
                debit=Decimal(str(line.debit)),
                credit=Decimal(str(line.credit)),
                currency='IDR',
                partner_id=str(line.partner_id.id) if line.partner_id else None,
                partner_name=line.partner_id.name if line.partner_id else None,
                move_id=entry.id,
                move_name=entry.name,
                date=entry.date,
                description=entry.ref,
            ))
        generator.add_journal_entry(lines)

    xbrl_gl_path = "/tmp/output.xbrl-gl.xml"
    generator.save(xbrl_gl_path)

    # Step 2: Transform to XBRL instance
    transformer = XBRLGLToInstanceTransformer(xbrl_gl_path)
    account_map = {
        '1100': 'CashAndCashEquivalents',
        '1200': 'ShortTermInvestments',
        '2100': 'TradeAndOtherPayablesCurrent',
        '3100': 'IssuedCapital',
        '4100': 'RevenueFromContractsWithCustomers',
        '5100': 'CostOfRevenue',
    }
    xbrl_facts = transformer.generate_trial_balance(end_date, account_map)

    # Step 3: Generate XBRL instance
    from xbrl_instance_generator import generate_instance_for_company
    instance_path = "/tmp/output.xbrl"
    generate_instance_for_company(
        company_name="PT Contoh Tbk",
        company_sid="SID-CONTOH",
        period_start=start_date,
        period_end=end_date,
        mapped_data=xbrl_facts,
        output_path=instance_path,
    )

    return instance_path
```

---

## Related

- [[XBRL-Data-Exchange-Formats]] — XBRL XML vs JSON vs CSV
- [[XBRL-OIM-Future]] — OIM standard (xBRL-JSON, xBRL-CSV)
- [[Odoo-XBRL-Integration]] — Odoo ERP integration patterns
- [[XBRL-Taxonomy-Authoring]] — Taxonomy creation
- [[XBRL-Pipeline-End-to-End]] — End-to-end pipeline overview

## Sources

- [XBRL-GL Specification](https://www.xbrl.org/specifications/gl/2014-03-25/)
- [XBRL International GL Page](https://www.xbrl.org/use-cases/global-ledger/)
