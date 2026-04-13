---
title: XBRL Audit and Assurance — Auditor's Role in XBRL Filings
date: 2026-04-13
tags: [xbrl, audit, assurance, auditor, Big-4, XBRL-editing, audit-opinion, audit-firm, CPA, financial-reporting]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-Security-Digital-Signatures]], [[XBRL-Data-Quality-Deep-Dive]], [[Indonesia-Regulatory-Landscape]]
---

# XBRL Audit and Assurance — Auditor's Role in XBRL Filings

**Summary:** XBRL fundamentally changes the auditor's workflow — from reviewing PDF financials to validating structured data. This page covers: how auditors interact with XBRL filings, XBRL-specific audit procedures, the auditor's opinion in XBRL context, Big 4 XBRL approaches, Indonesia's audit standards for XBRL filings, and how auditors can use Arelle for XBRL audit work.

---

## The Auditor's Challenge with XBRL

```
AUDITOR TRADITIONAL vs XBRL WORKFLOW:
│
├── Traditional (PDF/HTML):
│   ├── Receive printed annual report
│   ├── Read financial statements (human readable)
│   ├── Trace numbers to working papers
│   └── Issue audit opinion on "the financial statements"
│
├── XBRL Era:
│   ├── Receive XBRL instance (machine-readable)
│   ├── Validate XBRL structure + formula asersi
│   ├── Extract facts for analytical procedures
│   ├── Trace XBRL facts back to source (ERP/ledge)
│   └── Issue opinion on XBRL instance = financial statements
│
└── Key Difference:
    └── Auditor must understand both human and machine representations
```

### What the Audit Opinion Covers

```
AUDIT OPINION IN XBRL CONTEXT:
│
├── Scope of Opinion:
│   ├── "The financial statements present fairly..."
│   ├── In XBRL: means the XBRL facts match the audited FS
│   └── Not: "the XBRL is technically correct"
│
├── What Auditors DON'T do:
│   ├── Validate XBRL schema (that's the regulator's job)
│   ├── Verify formula asersi (usually passes by default)
│   ├── Check taxonomy mapping (company's responsibility)
│   └── Certify XBRL technical validity
│
├── What Auditors DO:
│   ├── Verify facts are correct amounts from FS
│   ├── Confirm accounting policies are properly applied
│   ├── Validate context (period, entity, segments)
│   ├── Check unit consistency (IDR, USD, etc.)
│   └── Ensure no material misstatement in XBRL representation
│
└── Indonesia Specific:
    ├── KAP (Kapitalisasi Public Accountants) must be listed
    ├── Audit opinion included in annual report XBRL
    ├── BEI requires auditor signature on XBRL submission
    └── POJK 30/2023 mandates audit for annual FS
```

---

## XBRL-Specific Audit Procedures

### Standard XBRL Audit Program

```python
"""
XBRL Audit Procedures
Standard audit procedures for XBRL financial statements.
"""

class XBRLAuditProcedures:
    """
    Auditor's XBRL audit working tools.
    Used by KAP auditors for Indonesia XBRL filings.
    """

    # Standard XBRL audit procedures
    AUDIT_PROCEDURES = {
        # 1. Acceptance / Continuance
        'entity_xbrl_setup': {
            'objective': 'Understand company's XBRL setup',
            'procedures': [
                'Interview preparer about XBRL generation process',
                'Review Odoo/ERP → XBRL mapping documentation',
                'Check account-to-concept mapping (IDX Taxonomy 2020)',
                'Verify formula asersi were run before submission',
            ],
            'evidence': 'XBRL mapping working papers',
        },

        # 2. File Integrity
        'xbrl_file_integrity': {
            'objective': 'Verify XBRL file hasn't been modified post-audit',
            'procedures': [
                'Check file hash (SHA-256) matches submission',
                'Verify digital signature if present (ESEF XAdES)',
                'Confirm submission timestamp from IDXnet',
                'Compare ZIP package contents (instance.xbrl + xhtml)',
            ],
            'evidence': 'File hash certificate, IDXnet receipt',
        },

        # 3. Fact Verification
        'fact_verification': {
            'objective': 'Verify XBRL facts match audited financial statements',
            'procedures': [
                'Extract key facts from XBRL (Assets, Revenue, Net Income)',
                'Trace to audited financial statements',
                'Trace to general ledger (Odoo)',
                'Trace to audit working papers',
                'Check for rounding/differences (decimals vs actual)',
            ],
            'evidence': 'Fact-to-FS reconciliation workpaper',
        },

        # 4. Context Verification
        'context_verification': {
            'objective': 'Verify XBRL contexts match audit scope',
            'procedures': [
                'Check entity identifier matches company SID',
                'Verify period end matches audit date',
                'Confirm segment contexts match operating segments',
                'Check scenario dimensions (base vs restated)',
            ],
            'evidence': 'Context verification checklist',
        },

        # 5. Accounting Policy Consistency
        'accounting_policy_xbrl': {
            'objective': 'Verify XBRL reflects accounting policies',
            'procedures': [
                'Review accounting policy notes in CALK',
                'Check concept selection matches policy (e.g., fair value vs cost)',
                'Verify PSAK/IFRS convergence in XBRL representation',
                'Sample non-routine transactions for concept mapping',
            ],
            'evidence': 'Accounting policy mapping review',
        },

        # 6. XBRL Formula Check
        'formula_asersi_review': {
            'objective': 'Review formula asersi results (not validate)',
            'procedures': [
                'Obtain formula asersi output from company',
                'Review any failed assertions',
                'Determine if failed assertions indicate errors',
                'Verify corrections were made before filing',
            ],
            'evidence': 'Formula asersi output with auditor comments',
        },

        # 7. Subsequent Events
        'subsequent_events_check': {
            'objective': 'Check subsequent events in XBRL period',
            'procedures': [
                'Identify events after period end but in XBRL context',
                'Check if subsequent events are properly reflected',
                'Verify material events disclosed in CALK',
                'Confirm BEI notification if material post-filing',
            ],
            'evidence': 'Subsequent events workpaper',
        },
    }

    def run_audit_procedure(
        self,
        instance_path: str,
        procedure_name: str,
        audit_file_path: str,
    ) -> dict:
        """
        Run a specific XBRL audit procedure.
        Returns: { procedure: str, result: str, findings: list }
        """
        from arelle import ModelXbrl

        findings = []
        result = "PASS"

        if procedure_name == 'fact_verification':
            model = ModelXbrl.load(instance_path)

            # Extract key facts
            key_concepts = [
                'Assets', 'Liabilities', 'Equity',
                'RevenueFromContractsWithCustomers', 'ProfitLoss',
            ]

            for concept_name in key_concepts:
                facts = [f for f in model.facts if f.concept and concept_name in f.concept.name]
                if not facts:
                    findings.append(f"WARNING: No facts for {concept_name}")
                    result = "FINDING"
                else:
                    for fact in facts:
                        # In real audit, compare to working paper value
                        findings.append(f"OK: {concept_name} = {fact.value}")

            model.close()

        return {
            'procedure': procedure_name,
            'result': result,
            'findings': findings,
            'auditor_file': audit_file_path,
        }

    def generate_audit_checklist(self, instance_path: str) -> str:
        """
        Generate XBRL audit checklist (Word/PDF format).
        For KAP workpaper system.
        """
        from arelle import ModelXbrl

        model = ModelXbrl.load(instance_path)

        # Count facts
        total_facts = len(list(model.facts))
        concepts = [c.name for c in model.concepts.values()]

        # Key metrics
        key_concepts = {
            'Assets': ['Assets', 'CurrentAssets', 'NoncurrentAssets'],
            'Revenue': ['RevenueFromContractsWithCustomers'],
            'Net Income': ['ProfitLoss'],
        }

        checklist = f"""
XBRL AUDIT CHECKLIST — Generated {__import__('datetime').date.today()}
{'='*60}

FILE: {instance_path}
TOTAL FACTS: {total_facts}
TOTAL CONCEPTS: {len(concepts)}

KEY FINANCIAL FIGURES:
"""
        for section, concepts_list in key_concepts.items():
            checklist += f"\n{section}:\n"
            for concept in concepts_list:
                matching = [f for f in model.facts if f.concept and concept in f.concept.name]
                if matching:
                    for fact in matching:
                        checklist += f"  - {concept}: {fact.value}\n"
                else:
                    checklist += f"  - {concept}: (not found)\n"

        checklist += f"""
AUDIT PROCEDURES:
1. File Integrity Check: [ ]
2. Fact Verification: [ ]
3. Context Verification: [ ]
4. Formula Asersi Review: [ ]
5. Subsequent Events: [ ]

NOTES:
_____________________________________________________________________
_____________________________________________________________________

Auditor: ___________________ Date: ___________________
"""

        model.close()
        return checklist
```

---

## Big 4 XBRL Approaches

### How Major Audit Firms Handle XBRL

| Firm | XBRL Approach | Tools |
|------|--------------|-------|
| **PwC** | Proprietary XBRL software, global templates | Internal: PwC Tax, PwC Clara |
| **Deloitte** | D&A AS (Deloitte Analytics) for XBRL analysis | Custom platform |
| **EY** | EY Analytics, XBRL Data Integration | Custom platform |
| **KPMG** | KPMG Clara, XBRL audit modules | KPMG Clara |
| **BDO** | BDO Digital Audit Suite | Standard XBRL tools |

### Common Audit Firm XBRL Practices

```
BIG 4 XBRL WORKFLOW:
│
├── Phase 1: Planning
│   ├── Identify XBRL as key deliverable
│   ├── Assess preparer's XBRL capability
│   ├── Plan XBRL audit procedures
│   └── Determine XBRL tools to use
│
├── Phase 2: Execution
│   ├── Use firm software to extract XBRL facts
│   ├── Map facts to audit working papers
│   ├── Run data analytics on XBRL facts
│   └── Identify anomalies for investigation
│
├── Phase 3: Reporting
│   ├── Confirm XBRL filing to BEI/IDXnet
│   ├── Note XBRL-related findings in management letter
│   ├── Update audit opinion (XBRL filing represents FS)
│   └── Archive XBRL files in workpapers
│
└── Technology:
    ├── AI-powered anomaly detection in XBRL facts
    ├── Automated trace from XBRL to ERP
    ├── XBRL data lake for continuous auditing
    └── Client XBRL portal (firm-specific)
```

---

## Indonesia Audit Standards for XBRL

### PSAK/SAK and XBRL Interaction

```python
"""
Indonesia XBRL Audit Reference
Maps PSAK standards to IDX Taxonomy 2020 concepts.
For KAP auditors working on XBRL filings.
"""

# PSAK to IDX Taxonomy 2020 Mapping (key standards)
PSAK_IDX_MAP = {
    'PSAK 1': {
        'name': 'Presentation of Financial Statements',
        'idx_concepts': ['StatementOfFinancialPosition', 'StatementOfProfitLossAndOtherComprehensiveIncome', 'NotesToFinancialStatements'],
        'audit_point': 'Verify XBRL representation matches PSAK 1 presentation',
    },
    'PSAK 2': {
        'name': 'Statements of Cash Flows',
        'idx_concepts': ['CashAndCashEquivalents', 'NetCashflowFromOperatingActivities', 'NetCashflowFromInvestingActivities', 'NetCashflowFromFinancingActivities'],
        'audit_point': 'Cash flow classification matches PSAK 2 (direct/indirect method)',
    },
    'PSAK 16': {
        'name': 'Property, Plant and Equipment',
        'idx_concepts': ['PropertyPlantAndEquipment', 'AccumulatedDepreciation', 'Depreciation'],
        'audit_point': 'Fixed asset revaluation vs cost model per PSAK 16',
    },
    'PSAK 71': {
        'name': 'Financial Instruments',
        'idx_concepts': ['FinancialAssets', 'FinancialLiabilities', 'ImpairmentOfFinancialAssets'],
        'audit_point': 'ECL impairment for financial assets per PSAK 71',
    },
    'PSAK 73': {
        'name': 'Leases',
        'idx_concepts': ['RightOfUseAssets', 'LeaseLiabilities'],
        'audit_point': 'Right-of-use asset and lease liability recognition per PSAK 73',
    },
}


def audit_psak_xbrl_compliance(
    instance_path: str,
    psak_standard: str,
) -> dict:
    """
    Audit XBRL filing for specific PSAK compliance.
    """
    from arelle import ModelXbrl

    if psak_standard not in PSAK_IDX_MAP:
        return {'error': f'PSAK {psak_standard} not in mapping'}

    mapping = PSAK_IDX_MAP[psak_standard]
    model = ModelXbrl.load(instance_path)

    findings = []
    for concept in mapping['idx_concepts']:
        facts = [f for f in model.facts if f.concept and concept in f.concept.name]
        if not facts:
            findings.append({
                'concept': concept,
                'status': 'MISSING',
                'impact': 'PSAK 1 presentation incomplete',
            })
        else:
            findings.append({
                'concept': concept,
                'status': 'PRESENT',
                'value': facts[0].value if facts else None,
            })

    model.close()

    return {
        'psak': psak_standard,
        'psak_name': mapping['name'],
        'audit_point': mapping['audit_point'],
        'findings': findings,
    }
```

---

## XBRL Audit Tools

### Arelle for Audit Work

```bash
# Arelle CLI commands for auditors

# 1. Extract all facts for review
arelleCmdLine \
  --file instance.xbrl \
  --facts

# 2. Validate structure
arelleCmdLine \
  --file instance.xbrl \
  --validate \
  --logFile /tmp/xbrl_validation.log

# 3. Export to CSV for analysis
arelleCmdLine \
  --file instance.xbrl \
  --convertToCSV \
  --output /tmp/audit_working/

# 4. Compare with prior year
arelleCmdLine \
  --compareVersions \
  /data/2023-filing.xbrl \
  /data/2024-filing.xbrl \
  --output /tmp/change_report.html

# 5. Check formula assertions
arelleCmdLine \
  --file instance.xbrl \
  --formula True \
  --logFile /tmp/formula_audit.log
```

```python
# Python API for audit: Arelle in audit workflow

from arelle import ModelXbrl
import json

def xbrl_audit_extraction(instance_path: str) -> dict:
    """
    Extract XBRL facts for audit working papers.
    """
    model = ModelXbrl.load(instance_path)

    facts = []
    for fact in model.facts:
        if not fact.concept:
            continue

        facts.append({
            'concept': fact.concept.name,
            'value': fact.value,
            'context': fact.contextID,
            'unit': str(fact.unit) if fact.unit else 'NONE',
            'decimals': str(getattr(fact, 'decimals', 'INF')),
        })

    # Group by concept for review
    concept_groups = {}
    for f in facts:
        name = f['concept']
        if name not in concept_groups:
            concept_groups[name] = []
        concept_groups[name].append(f)

    model.close()

    return {
        'total_facts': len(facts),
        'unique_concepts': len(concept_groups),
        'by_concept': concept_groups,
    }


def audit_anomaly_detection(facts: dict, prior_facts: dict = None) -> list[dict]:
    """
    Detect anomalies in XBRL facts for audit attention.
    """
    anomalies = []

    for concept, current_facts in facts['by_concept'].items():
        if not current_facts:
            continue

        current_value = float(current_facts[0]['value'] or 0)

        # 1. Unusual value change (if prior exists)
        if prior_facts and concept in prior_facts['by_concept']:
            prior_value = float(prior_facts['by_concept'][concept][0]['value'] or 0)
            if prior_value != 0:
                pct_change = abs((current_value - prior_value) / prior_value)
                if pct_change > 0.5:  # >50% change
                    anomalies.append({
                        'concept': concept,
                        'type': 'SIGNIFICANT_CHANGE',
                        'current': current_value,
                        'prior': prior_value,
                        'pct_change': pct_change,
                        'severity': 'HIGH' if pct_change > 1.0 else 'MEDIUM',
                    })

        # 2. Unusual sign (revenue/expense should be positive)
        if concept in ['RevenueFromContractsWithCustomers', 'CostOfRevenue']:
            if current_value < 0:
                anomalies.append({
                    'concept': concept,
                    'type': 'NEGATIVE_REVENUE',
                    'value': current_value,
                    'severity': 'HIGH',
                })

        # 3. Zero values where non-zero expected
        if concept in ['Assets', 'RevenueFromContractsWithCustomers']:
            if current_value == 0:
                anomalies.append({
                    'concept': concept,
                    'type': 'ZERO_VALUE_UNEXPECTED',
                    'severity': 'MEDIUM',
                })

    return anomalies


def generate_audit_working_papers(facts: dict, output_dir: str) -> None:
    """
    Generate audit working papers from XBRL facts.
    Output: CSV files per financial statement section.
    """
    import csv, os

    os.makedirs(output_dir, exist_ok=True)

    sections = {
        'balance_sheet': ['Assets', 'Liabilities', 'Equity'],
        'income_statement': ['Revenue', 'CostOfRevenue', 'GrossProfit', 'ProfitLoss'],
        'cash_flow': ['Cash', 'Operating', 'Investing', 'Financing'],
    }

    for section, concepts in sections.items():
        filepath = os.path.join(output_dir, f'{section}_working_paper.csv')

        with open(filepath, 'w', newline='') as f:
            writer = csv.writer(f)
            writer.writerow(['Concept', 'Value', 'Context', 'Unit', 'Decimals'])

            for concept in concepts:
                matching = facts['by_concept'].get(concept, [])
                for fact in matching:
                    writer.writerow([
                        fact['concept'],
                        fact['value'],
                        fact['context'],
                        fact['unit'],
                        fact['decimals'],
                    ])

        print(f"Generated: {filepath}")
```

---

## XBRL Auditor Certification and Training

### Indonesia: CPA Indonesia and XBRL

```
XBRL TRAINING FOR INDONESIA AUDITORS:
│
├── CPA Indonesia (IAI):
│   ├── XBRL module in CPA curriculum (proposed)
│   ├── Continuing professional education (CPE) on XBRL
│   └── XBRL audit methodology guidelines
│
├── PKF / KAP Training:
│   ├── Firm-specific XBRL audit training
│   ├── Odoo ERP audit procedures for XBRL
│   └── IDX Taxonomy 2020 mapping certification
│
└── BEI Requirements:
    ├── BEI requires auditor certification for XBRL filings
    ├── Auditor must attest to XBRL fact accuracy
    └── Proposed: BEI XBRL Auditor Registry
```

---

## Audit Findings in XBRL Filings

### Common XBRL Audit Findings

| Finding | Frequency | Severity | Resolution |
|---------|-----------|----------|------------|
| Incorrect concept mapping | High | Medium | Re-map account to correct IDX concept |
| Wrong context period | Medium | High | Correct context to match audit period |
| Sign convention errors | Medium | High | Check negative values for revenue/expenses |
| Unit errors (IDR vs thousands) | High | High | Verify decimals attribute and scale |
| Missing required concepts | Medium | Medium | Add missing CALK facts |
| Formula asersi failures | Low | High | Investigate and correct XBRL facts |
| Prior period mismatch | Low | Medium | Verify beginning balances |

---

## Related

- [[XBRL-Security-Digital-Signatures]] — Digital signature in audit context
- [[XBRL-Data-Quality-Deep-Dive]] — Data quality issues auditors find
- [[Indonesia-Regulatory-Landscape]] — PSAK/IAI audit standards
- [[XBRL-Indonesia-Capital-Market-Regulations]] — BEI auditor requirements
- [[Formula-Asersi-XBRL]] — Formula asersi review procedures

## Sources

- [IFAC XBRL Guide for Auditors](https://www.ifac.org/)
- [IAI (Ikatan Akuntan Indonesia)](https://iaiglobal.or.id/)
- [SEC XBRL Audit Guide](https://www.sec.gov/)
- [Arelle Documentation](https://arelle.readthedocs.io/)