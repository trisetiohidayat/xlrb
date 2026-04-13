---
title: XBRL IDXnet Submission — Technical Workflow
date: 2026-04-12
tags: [xbrl, idxnet, submission, workflow, technical, bagaimana, step-by-step]
sources: [idx-xbrl-perusahaan-tercatat, idx-taxonomy-2020]
links: [[IDXnet]], [[Indonesia-Stock-Exchange-IDX]], [[XBRL]], [[XBRL-Pipeline-End-to-End]], [[Formula-Asersi-XBRL], [Arelle-CLI-Workflow]]
---

# XBRL IDXnet Submission — Technical Workflow

**Summary:** Technical step-by-step process submitting XBRL instance document ke IDXnet — dari validasi lokal dengan Arelle, packaging, login IDXnet, upload, tracking receipt, hingga handling error/rejection. Semua tahapan kritis yang harus dipahami developer dan accounting staff.

---

## Submission Overview

```
XBRL Instance (XML)
       │
       ▼  Pre-flight Validation
   Arelle Validate
       │
       ├─ FAIL → Fix errors → Re-validate
       │
       ▼  Pass
   Package Files (ZIP)
       │
       ▼  XHTML Display File
   Generate XHTML
       │
       ▼  Complete Package
   ZIP: instance + taxonomy + xhtml
       │
       ▼  IDXnet Upload
   IDXnet Portal Login
       │
       ▼  Submit Package
   Upload ZIP
       │
       ├─ System validation PASS → Receipt number
       ├─ System validation FAIL → Error report
       └─ Manual review required → Contact BEI
```

---

## Step 1: Pre-flight Validation (Local)

**Before touching IDXnet, always validate locally.**

```bash
# Full IDX validation with Arelle
arelleCmdLine \
  --file instance.xml \
  --taxonomy idx-taxonomy-2020.zip \
  --validate \
  --formula \
  --formulaAsserTable \
  --output local-validation-report.xml
```

### Python Validation Script

```python
from arelle import ModelXbrl
from pathlib import Path

def preflight_validate(instance_path, taxonomy_path):
    """Validate XBRL instance before IDXnet submission."""
    model = ModelXbrl.load(
        instance_path,
        taxonomy=taxonomy_path,
        validate=True,
        arcroleFilters=[
            "http://www.xbrl.org/2003/arcrole/concept-label",
            "http://www.xbrl.org/2003/arcrole/concept-reference",
        ]
    )

    errors = {
        "fatal": [],
        "warning": [],
        "info": [],
    }

    for msgCode, msgLevel, msgText, **kwargs in model.validation_messages:
        entry = {
            "code": msgCode,
            "text": msgText,
            "element": kwargs.get("element"),
        }
        if msgLevel in ("ERROR", "SEVERE"):
            errors["fatal"].append(entry)
        elif msgLevel == "WARNING":
            errors["warning"].append(entry)
        else:
            errors["info"].append(entry)

    model.close()
    return errors
```

### Common Validation Errors

| Error Code | Cause | Fix |
|-----------|-------|-----|
| `xbrl.2.1:requiredContextMissing` | No context defined | Add `<xbrli:context>` elements |
| `xbrl.2.1:requiredUnitMissing` | Numeric fact without unit | Add `unitRef` attribute |
| `xbrl.2.1:duplicateContext` | Duplicate context IDs | Deduplicate contexts |
| `formula:varMissing` | Variable not bound | Check context/dimension |
| `idx:asr-balance-sheet-fail` | Assets ≠ Liabilities + Equity | Fix accounting entries |
| `idx:asr-calculation-inconsistency` | Subtotal mismatch | Fix calculation chain |

---

## Step 2: Package Creation

### Required Files

```
SUBMISSION-PACKAGE.zip
├── instance.xml                  # Main XBRL instance (REQUIRED)
├── idx-2020-04-01.xsd           # Entry point schema (REQUIRED)
├── idx-calculation-GI-2020.xml   # Calculation linkbase (REQUIRED)
├── idx-definition-GI-2020.xml    # Definition/dimension linkbase
├── idx-label-GI-2020.xml         # Label linkbase (Indonesian)
├── idx-presentation-GI-2020.xml  # Presentation linkbase
├── idx-reference-GI-2020.xml     # Reference linkbase
├── formula-asersi-2020.xml       # Formula assertions
└── report.xhtml                  # XHTML display (REQUIRED)
```

**Note:** If all linkbases are embedded in the taxonomy ZIP, only `instance.xml` + `report.xhtml` + taxonomy ref may be sufficient. Always reference the current taxonomy ZIP.

### Python Packaging Script

```python
import zipfile
from pathlib import Path
from datetime import datetime

def create_submission_package(
    instance_xml: str,
    taxonomy_zip: str,
    xhtml_file: str,
    output_path: str,
    entity_id: str,
    period: str
):
    """Create ZIP package for IDXnet submission."""

    with zipfile.ZipFile(output_path, 'w', zipfile.ZIP_DEFLATED) as zf:
        # Main instance document
        zf.write(instance_xml, arcname='instance.xml')

        # Extract taxonomy files if needed
        # (some submissions inline taxonomy, some reference externally)
        with zipfile.ZipFile(taxonomy_zip, 'r') as tax_zip:
            for name in tax_zip.namelist():
                if name.endswith(('.xsd', '-cal.xml', '-def.xml',
                                  '-lab.xml', '-pre.xml', '-ref.xml')):
                    zf.writestr(f'taxonomy/{name}', tax_zip.read(name))

        # XHTML display file
        zf.write(xhtml_file, arcname='report.xhtml')

    print(f"Package created: {output_path}")
    print(f"  Entity: {entity_id}")
    print(f"  Period: {period}")
    print(f"  Size: {Path(output_path).stat().st_size:,} bytes")

    return output_path
```

---

## Step 3: XHTML Display Generation

The XHTML display file renders XBRL facts in human-readable HTML format.

### Using Arelle to Generate XHTML

```bash
# Generate XHTML from instance
arelleCmdLine \
  --file instance.xml \
  --plugin "inlineXbrlDocumentSet" \
  --saveOutput report.xhtml \
  --outputFormat xhtml
```

### Manual XHTML Template

```html
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:xbrli="http://www.xbrl.org/2003/instance"
      xmlns:idx="http://www.idx.co.id/taxonomy/2020-04-01"
      xmlns:link="http://www.w3.org/1999/xlink">

<head>
  <meta charset="UTF-8"/>
  <title>Laporan Keuangan PT Test Tbk - 2024</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 40px; }
    table { border-collapse: collapse; width: 100%; }
    th, td { border: 1px solid #ccc; padding: 8px; text-align: right; }
    th { background-color: #f5f5f5; text-align: left; }
    .label { text-align: left; }
    .positive { color: green; }
    .negative { color: red; }
  </style>
</head>

<body>
  <h1>PT Test Tbk</h1>
  <h2>Laporan Posisi Keuangan (Balance Sheet)</h2>
  <h3>Per 31 Desember 2024 (dalam jutaan Rupiah)</h3>

  <table>
    <thead>
      <tr>
        <th>Deskripsi</th>
        <th>2024</th>
        <th>2023</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="label">ASET</td>
        <td></td>
        <td></td>
      </tr>
      <tr>
        <td class="label">Aset Lancar</td>
        <td></td>
        <td></td>
      </tr>
      <tr>
        <td class="label">Kas dan Setara Kas</td>
        <td>
          <xbrli:nonFraction
            contextRef="ctx-2024-current"
            unitRef="u-IDR-millions"
            decimals="-3"
            name="idx:CashAndCashEquivalents">
            2,500,000
          </xbrli:nonFraction>
        </td>
        <td>
          <xbrli:nonFraction
            contextRef="ctx-2023-current"
            unitRef="u-IDR-millions"
            decimals="-3"
            name="idx:CashAndCashEquivalents">
            2,100,000
          </xbrli:nonFraction>
        </td>
      </tr>
      <!-- More rows -->
    </tbody>
  </table>
</body>
</html>
```

---

## Step 4: IDXnet Upload

### Manual Upload via Web Portal

```
1. Buka https://idxnet.idx.co.id
2. Login dengan kredensial emiten
3. Pilih menu: Laporan Keuangan → Submit XBRL
4. Pilih jenis laporan: Tahunan / Triwulan
5. Pilih periode pelaporan
6. Upload file ZIP submission package
7. Klik "Kirim"
8. Simpan nomor receipt
```

### Post-Upload: System Validation

IDXnet performs automated validation on upload:

```
Upload received
    │
    ▼
Automated System Checks
├── XBRL 2.1 schema validation
├── IDX Taxonomy conformance
├── Formula Asersi checks
├── DEI completeness check
└── Context/Unit validity
    │
    ├─ ALL PASS → Receipt number issued, filing confirmed
    ├─ FAIL → Error report returned, must fix & resubmit
    └─ MANUAL REVIEW → BEI staff contacts emiten
```

### Receipt Confirmation

```json
{
  "receipt_number": "XBRL-2024-00123-BBCA",
  "submission_date": "2024-03-28T14:30:00+07:00",
  "entity_id": "BBCA",
  "period": "2024-12-31",
  "filing_type": "AnnualReport",
  "status": "RECEIVED",
  "validation_status": "PASS",
  "checks": {
    "xbrl_schema": "PASS",
    "formula_asersi": "PASS",
    "dei_complete": "PASS"
  },
  "next_deadline": "2024-04-30"
}
```

---

## Step 5: Error Handling

### Common Submission Errors

| Error | Cause | Resolution |
|-------|-------|-----------|
| **Schema validation failed** | Malformed XML | Fix XML structure |
| **Missing required context** | Context ID mismatch | Check contextRef attributes |
| **Unit not defined** | Missing `<xbrli:unit>` | Add unit elements |
| **Asersi fail: Neraca tidak imbang** | Accounting error | Correct accounting entries |
| **DEI tidak lengkap** | Missing mandatory fields | Fill all DEI fields |
| **Periode tidak valid** | Wrong date format | Use ISO 8601 format |
| **File terlalu besar** | ZIP exceeds limit | Compress or split |
| **Taxonomy mismatch** | Using wrong taxonomy version | Use IDX Taxonomy 2020 |

### Fix and Resubmit Workflow

```
Error Report Received
        │
        ▼
   Analyze Errors
        │
        ▼
   Fix Instance XML
        │
        ▼
   Re-validate (Arelle)
        │
        ├─ Still fail → Keep fixing
        │
        ▼  Pass
   Re-package ZIP
        │
        ▼
   Upload via IDXnet (same period/year)
        │
        ▼
   New receipt number issued
```

---

## Step 6: Post-Submission

### Tracking Filing Status

```python
# Check filing status via IDXnet (if API available)
def check_filing_status(receipt_number):
    """Get current status of submitted filing."""
    # Note: IDXnet may not have public API
    # Check via web portal manually

    # Manual status values:
    # RECEIVED → SUBMITTED → UNDER_REVIEW → APPROVED → PUBLISHED
    pass
```

### Amendment/Revision

```python
def submit_amendment(original_receipt, amended_instance_xml):
    """
    Submit amended XBRL filing.
    Original filing remains accessible but flagged as superseded.
    """
    # Mark as amendment in DEI
    dei_fields = {
        "DocumentType": "Amendment",  # or specific amendment type
        "AmendedBy": "XBRL-AMEND-2024-00123-BBCA",
        "AmendmentReason": "Correction of Revenue figure"
    }

    # Re-package and submit
    create_submission_package(...)
```

---

## Automation Scripts

### Complete Submission Pipeline

```python
#!/usr/bin/env python3
"""Automated XBRL submission pipeline."""
import sys, os
from arelle import ModelXbrl

def main():
    entity_id = sys.argv[1]     # e.g., "BBCA"
    period = sys.argv[2]        # e.g., "2024-12-31"
    instance_xml = sys.argv[3]  # path to instance.xml
    taxonomy_zip = "idx-taxonomy-2020.zip"

    print(f"Starting submission pipeline for {entity_id} {period}")

    # Step 1: Validate
    print("Step 1: Pre-flight validation...")
    errors = preflight_validate(instance_xml, taxonomy_zip)
    if errors["fatal"]:
        print(f"FATAL ERRORS: {len(errors['fatal'])}")
        for e in errors["fatal"]:
            print(f"  [{e['code']}] {e['text']}")
        return 1

    # Step 2: Generate XHTML
    print("Step 2: Generating XHTML...")
    xhtml = generate_xhtml(instance_xml)
    xhtml_path = f"{entity_id}-report.xhtml"
    with open(xhtml_path, 'w') as f:
        f.write(xhtml)

    # Step 3: Package
    print("Step 3: Creating submission package...")
    zip_path = f"{entity_id}-{period}.zip"
    create_submission_package(
        instance_xml, taxonomy_zip, xhtml_path, zip_path,
        entity_id, period
    )

    # Step 4: Upload (manual via IDXnet)
    print(f"\nPackage ready: {zip_path}")
    print(f"Please upload manually at: https://idxnet.idx.co.id")
    print(f"Remember: {entity_id}, Period: {period}")

    return 0

if __name__ == "__main__":
    sys.exit(main())
```

---

## Related

- [[IDXnet]] — Portal entity
- [[XBRL-Pipeline-End-to-End]] — Complete pipeline
- [[Formula-Asersi-XBRL]] — IDX validation rules
- [[Arelle-CLI-Workflow]] — CLI validation commands
- [[Indonesia-Stock-Exchange-IDX]] — BEI entity
- [[XBRL-Instance-Document-Howto]] — Instance creation

## Sources

- [IDXnet](https://idxnet2.idx.co.id/)
- [IDX Taxonomy 2020](https://idx.co.id/xbrl/taxonomy)
- [IDX XBRL Viewer](https://idx.co.id/xbrl/xbrl-viewer)
