---
title: XBRL IDXnet Technical Deep Dive — Portal, API, ZIP Structure, Error Codes
date: 2026-04-13
tags: [xbrl, idxnet, BEI, submission, API, technical, Indonesia]
sources: [idx-xbrl-perusahaan-tercatat, idx-peraturan-bei-2026]
links: [[Indonesia-Stock-Exchange-IDX]], [[Indonesia-Regulatory-Landscape]], [[XBRL]], [[XBRL-IDXnet-Submission]], [[Arelle]]
---

# XBRL IDXnet Technical Deep Dive — Portal, API, ZIP Structure, Error Codes

**Summary:** IDXnet adalah sistem portal pelaporan elektronik BEI untuk penerimaan dan validasi XBRL submissions dari perusahaan terbuka Indonesia. Analisis mendalam mencakup: arsitektur portal, struktur package ZIP yang disyaratkan, API endpoint dan autentikasi, complete error code reference, retry strategy, dan automation patterns dengan Python/bash scripts.

---

## Arsitektur IDXnet

### Portal Components

```
IDXNET SYSTEM ARCHITECTURE:
│
├── 🖥️ IDXnet Portal (idxnet.idx.co.id)
│   ├── Web UI untuk upload manual
│   ├── Submission tracking dashboard
│   └── Error reporting interface
│
├── 🔧 Backend Processing Engine
│   ├── File format validator (ZIP structure check)
│   ├── XBRL syntax validator (Arelle-based)
│   ├── Formula Asersi engine (IDX rules)
│   └── Schema validation (XSD check)
│
├── 📊 Database Layer
│   ├── Submission registry
│   ├── Company metadata
│   ├── Filing history
│   └── Audit trail
│
└── 🔔 Notification System
    ├── Email alerts (submission status)
    ├── Error notifications
    └── Reminder system (deadline warnings)
```

### Submission Flow Detail

```
IDXNET SUBMISSION FLOW (DETAILED):
│
├── 1. Pre-Submission Preparation
│   ├── Download taxonomy package from BEI
│   ├── Prepare XBRL instance documents
│   ├── Prepare XHTML rendering file
│   └── Create package ZIP
│
├── 2. Authentication
│   ├── Login ke IDXnet portal
│   ├── Select company profile
│   ├── Choose filing type
│   └── Session token issued
│
├── 3. File Upload
│   ├── Drag-and-drop atau file picker
│   ├── Max file size: typically 50MB
│   ├── Accepted formats: .zip only
│   └── Upload progress indicator
│
├── 4. Server-Side Validation
│   ├── Step 1: ZIP structure check
│   ├── Step 2: XBRL syntax validation
│   ├── Step 3: Formula Asersi check
│   └── Step 4: Business rule validation
│
├── 5. Result
│   ├── ✅ Accepted → Confirmation number issued
│   ├── ⚠️ Warning → Accepted with warnings (resolve later)
│   └── ❌ Rejected → Error report with specifics
│
└── 6. Post-Submission
    ├── Download receipt/confirmation
    ├── Archive submission ID
    └── Monitor for follow-up requests
```

---

## Package ZIP Structure

### Required Files per Filing Type

IDXnet menerima submissions dalam format ZIP dengan struktur ketat. Setiap filing type punya requirements berbeda.

```
STANDARD XBRL PACKAGE (Annual Report):
│
├── MANDATORY FILES:
│   ├── submission.xml              # Metadata submission
│   ├── instance.xbrl              # Main XBRL instance
│   └── instance.xhtml             # Human-readable XHTML
│
├── OPTIONAL FILES:
│   ├── audit.xml                  # Audit trail (if applicable)
│   ├── supplement.zip             # Additional documents
│   └── signature.xml              # Digital signature (if used)
│
└── METADATA REQUIREMENTS:
    ├── Reporting period (YYYY-MM-DD)
    ├── Filing type code
    ├── Company ID (single SID)
    └── Preparer information
```

```
SUPPLEMENTARY FILING (Quarterly):
│
├── MANDATORY FILES:
│   ├── submission.xml
│   ├── instance.xbrl              # Quarterly instance
│   └── instance.xhtml
│
└── NOTE:
    └── Quarterly filings may skip some
        CALK notes (less comprehensive)
```

### submission.xml Format

```xml
<?xml version="1.0" encoding="UTF-8"?>
<submission xmlns="http://www.idx.co.id/xbrl/submission/2020">
  <metadata>
    <entityId>SID-Corporate</entityId>
    <entityName>PT Contoh Tbk</entityName>
    <submissionType>annual</submissionType>
    <reportingPeriod>2024-01-01/2024-12-31</reportingPeriod>
    <submissionDate>2025-02-28</submissionDate>
    <taxonomyVersion>idx-2020-v1</taxonomyVersion>
  </metadata>

  <preparer>
    <name>John Doe</name>
    <email>john.doe@ptcontoh.co.id</email>
    <phone>+62-21-555-1234</phone>
    <approvalName>Jane Smith (Director)</approvalName>
  </preparer>

  <documents>
    <document type="xbrl-instance">instance.xbrl</document>
    <document type="xhtml">instance.xhtml</document>
  </documents>

  <validation>
    <validateFormula>true</validateFormula>
    <validateDimensions>true</validateDimensions>
  </validation>
</submission>
```

### ZIP Creation Code

```python
"""
IDXnet Package ZIP Builder
Creates properly structured ZIP for IDXnet submission
"""
import zipfile
import os
from pathlib import Path
from datetime import datetime

class IDXnetPackageBuilder:
    """Builds IDXnet-compliant XBRL submission package."""

    REQUIRED_FILES = [
        'submission.xml',
        'instance.xbrl',
        'instance.xhtml',
    ]

    def __init__(self, company_code: str, filing_type: str, period: str):
        self.company_code = company_code
        self.filing_type = filing_type
        self.period = period
        self.files: dict[str, bytes] = {}

    def add_file(self, filename: str, content: bytes) -> None:
        """Add a file to the package."""
        self.files[filename] = content

    def add_xbrl_instance(self, instance_path: str) -> None:
        """Load and add XBRL instance document."""
        with open(instance_path, 'rb') as f:
            self.files['instance.xbrl'] = f.read()

    def add_xhtml(self, xhtml_path: str) -> None:
        """Load and add XHTML rendering."""
        with open(xhtml_path, 'rb') as f:
            self.files['instance.xhtml'] = f.read()

    def generate_submission_xml(
        self,
        entity_name: str,
        preparer_name: str,
        preparer_email: str,
        taxonomy_version: str = "idx-2020-v1",
    ) -> bytes:
        """Generate submission.xml metadata file."""
        submission_date = datetime.now().strftime('%Y-%m-%d')

        xml_content = f"""<?xml version="1.0" encoding="UTF-8"?>
<submission xmlns="http://www.idx.co.id/xbrl/submission/2020">
  <metadata>
    <entityId>SID-{self.company_code}</entityId>
    <entityName>{entity_name}</entityName>
    <submissionType>{self.filing_type}</submissionType>
    <reportingPeriod>{self.period}</reportingPeriod>
    <submissionDate>{submission_date}</submissionDate>
    <taxonomyVersion>{taxonomy_version}</taxonomyVersion>
  </metadata>
  <preparer>
    <name>{preparer_name}</name>
    <email>{preparer_email}</email>
  </preparer>
  <documents>
    <document type="xbrl-instance">instance.xbrl</document>
    <document type="xhtml">instance.xhtml</document>
  </documents>
  <validation>
    <validateFormula>true</validateFormula>
    <validateDimensions>true</validateDimensions>
  </validation>
</submission>"""
        return xml_content.encode('utf-8')

    def build(
        self,
        output_dir: str,
        entity_name: str,
        preparer_name: str,
        preparer_email: str,
    ) -> str:
        """Build and save the ZIP package."""
        # Generate submission.xml
        self.files['submission.xml'] = self.generate_submission_xml(
            entity_name, preparer_name, preparer_email
        )

        # Validate required files
        missing = [f for f in self.REQUIRED_FILES if f not in self.files]
        if missing:
            raise ValueError(f"Missing required files: {missing}")

        # Create ZIP
        timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
        zip_name = f"XBRL_{self.company_code}_{self.filing_type}_{timestamp}.zip"
        zip_path = os.path.join(output_dir, zip_name)

        with zipfile.ZipFile(zip_path, 'w', zipfile.ZIP_DEFLATED) as zf:
            for filename, content in self.files.items():
                zf.writestr(filename, content)

        return zip_path


# ---- Usage ----
builder = IDXnetPackageBuilder(
    company_code="BBCA",
    filing_type="annual",
    period="2024-01-01/2024-12-31",
)

builder.add_xbrl_instance("output/bbca_2024_instance.xbrl")
builder.add_xhtml("output/bbca_2024_instance.xhtml")

zip_path = builder.build(
    output_dir="/tmp/xbrl_submissions",
    entity_name="PT Bank Central Asia Tbk",
    preparer_name="Financial Reporting Team",
    preparer_email="xbrl@bbca.co.id",
)
print(f"Package created: {zip_path}")
```

---

## IDXnet API Reference

### Available Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/auth/login` | POST | Authenticate, get session token |
| `/api/submissions/new` | POST | Create new submission record |
| `/api/submissions/{id}/upload` | POST | Upload ZIP package |
| `/api/submissions/{id}/status` | GET | Check validation status |
| `/api/submissions/{id}/errors` | GET | Get detailed error list |
| `/api/submissions/{id}/receipt` | GET | Download confirmation receipt |
| `/api/companies/{code}/info` | GET | Get company metadata |
| `/api/taxonomy/latest` | GET | Get latest taxonomy info |

### Authentication

```python
"""
IDXnet API Python Client
Handles authentication, submission, and status checking
"""
import requests
import time
import base64
from dataclasses import dataclass
from typing import Optional
from enum import Enum

class SubmissionStatus(Enum):
    PENDING = "PENDING"
    VALIDATING = "VALIDATING"
    ACCEPTED = "ACCEPTED"
    ACCEPTED_WITH_WARNINGS = "ACCEPTED_WITH_WARNINGS"
    REJECTED = "REJECTED"
    CANCELLED = "CANCELLED"

@dataclass
class SubmissionResult:
    submission_id: str
    status: SubmissionStatus
    errors: list[dict]
    warnings: list[dict]
    receipt_url: Optional[str]
    timestamp: str

class IDXnetClient:
    """IDXnet API client for automated XBRL submissions."""

    BASE_URL = "https://idxnet.idx.co.id/api"

    def __init__(self, username: str, password: str, api_key: str):
        self.username = username
        self.password = password
        self.api_key = api_key
        self.session_token: Optional[str] = None
        self.session = requests.Session()
        self.session.headers.update({
            'User-Agent': 'XBRL-Submission-Client/2.0',
            'Accept': 'application/json',
            'X-API-Key': self.api_key,
        })

    def authenticate(self) -> bool:
        """Login and get session token."""
        response = self.session.post(
            f"{self.BASE_URL}/auth/login",
            json={
                'username': self.username,
                'password': self.password,
            },
            timeout=30,
        )
        response.raise_for_status()
        data = response.json()
        self.session_token = data.get('sessionToken')
        if self.session_token:
            self.session.headers['Authorization'] = f'Bearer {self.session_token}'
            return True
        return False

    def create_submission(
        self,
        company_code: str,
        filing_type: str,
        reporting_period: str,
    ) -> str:
        """Create a new submission record. Returns submission ID."""
        if not self.session_token:
            raise RuntimeError("Not authenticated. Call authenticate() first.")

        response = self.session.post(
            f"{self.BASE_URL}/submissions/new",
            json={
                'companyCode': company_code,
                'submissionType': filing_type,
                'reportingPeriod': reporting_period,
            },
            timeout=30,
        )
        response.raise_for_status()
        return response.json()['submissionId']

    def upload_package(self, submission_id: str, zip_path: str) -> dict:
        """Upload ZIP package for a submission."""
        with open(zip_path, 'rb') as f:
            files = {'file': (os.path.basename(zip_path), f, 'application/zip')}
            response = self.session.post(
                f"{self.BASE_URL}/submissions/{submission_id}/upload",
                files=files,
                timeout=300,  # 5 min timeout for large files
            )
        response.raise_for_status()
        return response.json()

    def check_status(self, submission_id: str) -> SubmissionResult:
        """Poll submission status until complete."""
        response = self.session.get(
            f"{self.BASE_URL}/submissions/{submission_id}/status",
            timeout=30,
        )
        response.raise_for_status()
        data = response.json()

        errors = data.get('errors', [])
        warnings = data.get('warnings', [])

        return SubmissionResult(
            submission_id=submission_id,
            status=SubmissionStatus(data['status']),
            errors=errors,
            warnings=warnings,
            receipt_url=data.get('receiptUrl'),
            timestamp=data.get('timestamp', ''),
        )

    def get_errors(self, submission_id: str) -> list[dict]:
        """Get detailed error report."""
        response = self.session.get(
            f"{self.BASE_URL}/submissions/{submission_id}/errors",
            timeout=30,
        )
        response.raise_for_status()
        return response.json()['errors']

    def download_receipt(self, submission_id: str, output_path: str) -> None:
        """Download submission confirmation receipt."""
        response = self.session.get(
            f"{self.BASE_URL}/submissions/{submission_id}/receipt",
            timeout=30,
        )
        response.raise_for_status()
        with open(output_path, 'wb') as f:
            f.write(response.content)

    def submit_and_wait(
        self,
        company_code: str,
        filing_type: str,
        reporting_period: str,
        zip_path: str,
        poll_interval: int = 10,
        max_wait: int = 600,
    ) -> SubmissionResult:
        """Full submission flow: create → upload → poll status."""
        print(f"Authenticating...")
        self.authenticate()

        print(f"Creating submission record...")
        sub_id = self.create_submission(company_code, filing_type, reporting_period)
        print(f"Submission ID: {sub_id}")

        print(f"Uploading package ({os.path.getsize(zip_path):,} bytes)...")
        self.upload_package(sub_id, zip_path)

        print(f"Polling for validation result (max {max_wait}s)...")
        start_time = time.time()
        while time.time() - start_time < max_wait:
            result = self.check_status(sub_id)
            print(f"  Status: {result.status.value}")

            if result.status in (
                SubmissionStatus.ACCEPTED,
                SubmissionStatus.ACCEPTED_WITH_WARNINGS,
                SubmissionStatus.REJECTED,
            ):
                if result.status == SubmissionStatus.REJECTED:
                    print(f"  ERRORS ({len(result.errors)}):")
                    for err in result.errors[:5]:
                        print(f"    - [{err['code']}] {err['message']}")
                return result

            time.sleep(poll_interval)

        raise TimeoutError(f"Submission {sub_id} did not complete within {max_wait}s")

import os  # for file size check
```

---

## Complete Error Code Reference

### IDXnet Error Categories

```
IDXNET ERROR CODES (Complete):
│
├── Category A: File Format Errors (1000-1999)
│   ├── 1001 — Invalid ZIP structure
│   ├── 1002 — Missing required file in ZIP
│   ├── 1003 — submission.xml not found
│   ├── 1004 — instance.xbrl not found
│   ├── 1005 — instance.xhtml not found
│   ├── 1006 — Duplicate filename in ZIP
│   ├── 1007 — File size exceeds limit (50MB)
│   ├── 1008 — Unsupported file type in ZIP
│   └── 1009 — Empty ZIP file
│
├── Category B: XBRL Syntax Errors (2000-2999)
│   ├── 2001 — Malformed XML in instance document
│   ├── 2002 — Invalid namespace declaration
│   ├── 2003 — Missing required XBRL attribute
│   ├── 2004 — Invalid element in XBRL context
│   ├── 2005 — Duplicate context definition
│   ├── 2006 — Invalid unit definition
│   ├── 2007 — Schema validation failure
│   ├── 2008 — Unsupported XBRL version
│   └── 2009 — Missing schemaLocation attribute
│
├── Category C: Taxonomy Errors (3000-3999)
│   ├── 3001 — Concept not found in taxonomy
│   ├── 3002 — Invalid concept type (string vs numeric)
│   ├── 3003 — Period mismatch with concept type
│   ├── 3004 — Missing dimension in taxonomy
│   ├── 3005 — Invalid dimension value
│   ├── 3006 — Deprecated concept used
│   ├── 3007 — Taxonomy version mismatch
│   └── 3008 — Unauthorized taxonomy extension
│
├── Category D: Formula / Asersi Errors (4000-4999)
│   ├── 4001 — Balance sheet equation failed (Assets ≠ Liabilities + Equity)
│   ├── 4002 — Revenue sign check failed (Revenue must be positive)
│   ├── 4003 — Expense sign check failed (Expenses must be positive)
│   ├── 4004 — Equity sign check failed (Equity must be positive)
│   ├── 4005 — Calculation linkbase inconsistency
│   ├── 4006 — Consistency assertion violation
│   ├── 4007 — Existence assertion violation
│   ├── 4008 — Value assertion violation
│   └── 4009 — Cross-statement formula failed
│
├── Category E: Business Rule Errors (5000-5999)
│   ├── 5001 — Reporting period out of range
│   ├── 5002 — Company not registered for filing type
│   ├── 5003 — Duplicate submission for same period
│   │   └── (Requires withdrawal of previous submission)
│   ├── 5004 — Late submission (past deadline)
│   ├── 5005 — Unauthorized preparer
│   ├── 5006 — Company status not active
│   ├── 5007 — Filing type not applicable to company
│   ├── 5008 — Mandatory segment missing
│   └── 5009 — Incomplete document set
│
└── Category F: System Errors (9000-9999)
    ├── 9001 — Server temporarily unavailable
    ├── 9002 — Database connection error
    ├── 9003 — Validation engine error
    ├── 9004 — Session expired
    └── 9005 — Rate limit exceeded
```

### Error Response Format

```json
{
  "submissionId": "SID-BBCA-2024-001",
  "status": "REJECTED",
  "timestamp": "2025-02-28T14:32:00Z",
  "errors": [
    {
      "code": "4001",
      "severity": "ERROR",
      "message": "Balance sheet equation failed: Total Assets does not equal Total Liabilities + Equity",
      "fact": {
        "concept": "Assets",
        "value": "852340000000000",
        "context": "FY2024"
      },
      "expected": "852340000000000",
      "actual": "851200000000000",
      "difference": "1140000000000",
      "line": 42,
      "file": "instance.xbrl"
    },
    {
      "code": "3001",
      "severity": "ERROR",
      "message": "Concept 'RevenueFromConstructionContract' not found in loaded taxonomy",
      "line": 87,
      "file": "instance.xbrl"
    }
  ],
  "warnings": [
    {
      "code": "W2001",
      "message": "Precision should be specified for numeric facts",
      "fact": "NetIncome",
      "line": 115
    }
  ]
}
```

### Error Handling Code

```python
"""
IDXnet Error Parser and Resolver
Maps error codes to actionable fixes
"""
from dataclasses import dataclass
from enum import Enum

class ErrorSeverity(Enum):
    ERROR = "ERROR"
    WARNING = "WARNING"
    INFO = "INFO"

@dataclass
class XBRLError:
    code: str
    severity: ErrorSeverity
    message: str
    fact: dict | None
    line: int | None
    file: str | None

class IDXnetErrorResolver:
    """Maps IDXnet errors to actionable fix guidance."""

    ERROR_GUIDANCE = {
        "1001": {
            "title": "Invalid ZIP Structure",
            "fix": "Recreate ZIP with proper directory structure. Ensure all files are at root level, not in subdirectories.",
            "code_example": "with zipfile.ZipFile(path, 'w') as zf: zf.writestr('submission.xml', content)",
        },
        "1003": {
            "title": "Missing submission.xml",
            "fix": "Ensure submission.xml is at the root of the ZIP with exact filename 'submission.xml'.",
        },
        "2001": {
            "title": "Malformed XML",
            "fix": "Run xmllint --noout instance.xbrl to find exact line with syntax error.",
            "cli": "xmllint --noout --stream instance.xbrl 2>&1 | head -20",
        },
        "3001": {
            "title": "Concept Not in Taxonomy",
            "fix": "Verify concept name matches exactly (case-sensitive). Check if using deprecated concept name.",
            "refer": "IDX Taxonomy 2020 Concepts reference",
        },
        "4001": {
            "title": "Balance Sheet Equation Failed",
            "fix": "Total Assets MUST equal Total Liabilities + Equity. Check for: (1) rounding errors, (2) missing liability items, (3) incorrect sign on equity items.",
            "formula": "Assets == LiabilitiesAndEquity",
            "common_cause": "Precision/decimals mismatch causing 1-2 unit discrepancy",
        },
        "4002": {
            "title": "Revenue Sign Check Failed",
            "fix": "Revenue fact value must be positive. Check if negative value was tagged as revenue instead of expense.",
        },
        "4003": {
            "title": "Expense Sign Check Failed",
            "fix": "Expense fact values must be positive (not negative). Verify sign convention.",
        },
        "4004": {
            "title": "Equity Sign Check Failed",
            "fix": "Equity values should generally be positive (for solvent companies). Check for negative equity tagging.",
        },
        "5003": {
            "title": "Duplicate Submission",
            "fix": "Withdraw previous submission via IDXnet portal before submitting new version.",
            "action": "Contact BEI to withdraw SID-XXXX-OLD submission",
        },
        "5004": {
            "title": "Late Submission",
            "fix": "Submission deadline has passed. Contact BEI for late filing procedure.",
            "deadline_note": "Annual: end of February, Quarterly: 30 days after quarter end",
        },
        "9004": {
            "title": "Session Expired",
            "fix": "Re-authenticate and retry the operation.",
            "code": "client.authenticate()  # Refresh token",
        },
    }

    def resolve(self, error: XBRLError) -> str:
        """Get actionable fix guidance for an error."""
        guidance = self.ERROR_GUIDANCE.get(error.code, {
            "title": "Unknown Error",
            "fix": "Review IDXnet documentation or contact BEI support.",
        })
        return f"[{error.code}] {guidance['title']}\n  → {guidance['fix']}"

    def batch_resolve(self, errors: list[XBRLError]) -> dict[str, str]:
        """Resolve all errors in a submission result."""
        return {err.code: self.resolve(err) for err in errors}

    def categorize_errors(self, errors: list[XBRLError]) -> dict[str, list[XBRLError]]:
        """Group errors by category."""
        categories = {
            "File Format": [],
            "XBRL Syntax": [],
            "Taxonomy": [],
            "Formula/Asersi": [],
            "Business Rule": [],
            "System": [],
        }
        for err in errors:
            code = int(err.code.split('.')[0]) if err.code[0].isdigit() else 0
            if 1000 <= code < 2000:
                categories["File Format"].append(err)
            elif 2000 <= code < 3000:
                categories["XBRL Syntax"].append(err)
            elif 3000 <= code < 4000:
                categories["Taxonomy"].append(err)
            elif 4000 <= code < 5000:
                categories["Formula/Asersi"].append(err)
            elif 5000 <= code < 6000:
                categories["Business Rule"].append(err)
            else:
                categories["System"].append(err)
        return {k: v for k, v in categories.items() if v}
```

---

## Retry Strategy and Automation

### Robust Submission Script

```python
"""
IDXnet Robust Submission Script
Handles retries, rate limits, and error recovery
"""
import time
import logging
from datetime import datetime, timedelta
from pathlib import Path

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s [%(levelname)s] %(message)s',
)
log = logging.getLogger(__name__)

class RobustIDXnetSubmitter:
    """Submission with automatic retry and error recovery."""

    MAX_RETRIES = 3
    RETRY_DELAY = 60  # seconds
    RATE_LIMIT_DELAY = 5  # seconds between requests

    def __init__(self, client: IDXnetClient):
        self.client = client

    def submit_with_retry(
        self,
        zip_path: str,
        company_code: str,
        filing_type: str,
        period: str,
    ) -> SubmissionResult:
        """Submit with automatic retry on transient errors."""
        last_error = None

        for attempt in range(1, self.MAX_RETRIES + 1):
            try:
                result = self.client.submit_and_wait(
                    company_code=company_code,
                    filing_type=filing_type,
                    reporting_period=period,
                    zip_path=zip_path,
                    poll_interval=10,
                    max_wait=600,
                )

                if result.status == SubmissionStatus.REJECTED:
                    resolver = IDXnetErrorResolver()
                    for err_data in result.errors:
                        err = XBRLError(
                            code=err_data['code'],
                            severity=ErrorSeverity.ERROR,
                            message=err_data['message'],
                            fact=err_data.get('fact'),
                            line=err_data.get('line'),
                            file=err_data.get('file'),
                        )
                        log.error(f"REJECTED: {resolver.resolve(err)}")
                    return result

                return result

            except requests.exceptions.HTTPError as e:
                last_error = e
                if e.response.status_code == 429:  # Rate limited
                    wait = int(e.response.headers.get('Retry-After', self.RATE_LIMIT_DELAY * 2))
                    log.warning(f"Rate limited. Waiting {wait}s before retry {attempt}/{self.MAX_RETRIES}")
                    time.sleep(wait)
                elif e.response.status_code in (500, 502, 503, 504):
                    log.warning(f"Server error {e.response.status_code}. Retry {attempt}/{self.MAX_RETRIES}")
                    time.sleep(self.RETRY_DELAY * attempt)  # Exponential backoff
                else:
                    raise

            except TimeoutError as e:
                last_error = e
                log.warning(f"Timeout. Retry {attempt}/{self.MAX_RETRIES}")
                time.sleep(self.RETRY_DELAY)

            except Exception as e:
                log.error(f"Unexpected error: {e}")
                raise

        raise RuntimeError(f"Failed after {self.MAX_RETRIES} attempts: {last_error}")
```

### Batch Submission Scheduler

```python
"""
IDXnet Batch Submission Scheduler
Automates quarterly filing for multiple companies
"""
from dataclasses import dataclass
from datetime import date

@dataclass
class FilingTask:
    company_code: str
    filing_type: str  # "annual" | "quarterly"
    period: str       # "YYYY-Q1" | "YYYY-01-01/YYYY-12-31"
    zip_path: str
    deadline: date
    status: str = "pending"  # pending | submitted | accepted | rejected

class BatchSubmissionScheduler:
    """Schedules and tracks batch XBRL submissions."""

    def __init__(self, submitter: RobustIDXnetSubmitter):
        self.submitter = submitter
        self.tasks: list[FilingTask] = []

    def add_task(self, task: FilingTask) -> None:
        self.tasks.append(task)

    def auto_schedule(
        self,
        companies: list[str],
        filing_type: str,
        year: int,
        quarter: int | None,
        zip_builder,
    ) -> None:
        """Auto-generate tasks for multiple companies."""
        if quarter:
            period = f"{year}-Q{quarter}"
            start = date(year, quarter * 3 - 2, 1)
            if quarter == 4:
                end = date(year, 12, 31)
            else:
                end = date(year, quarter * 3 + 1, 1)
            period_dash = f"{start}/{(end - timedelta(days=1)).strftime('%Y-%m-%d')}"
            deadline = end + timedelta(days=30)
        else:
            period = f"{year}-FY"
            period_dash = f"{year}-01-01/{year}-12-31"
            deadline = date(year + 1, 2, 28)

        for code in companies:
            zip_path = zip_builder.build_for_company(code, period_dash)
            self.tasks.append(FilingTask(
                company_code=code,
                filing_type=filing_type,
                period=period_dash,
                zip_path=zip_path,
                deadline=deadline,
            ))

    def run_batch(
        self,
        dry_run: bool = False,
        priority_cutoff_days: int = 7,
    ) -> dict:
        """Execute all pending submissions, prioritizing urgent ones."""
        # Sort by deadline
        sorted_tasks = sorted(self.tasks, key=lambda t: t.deadline)

        results = {
            'total': len(sorted_tasks),
            'submitted': 0,
            'accepted': 0,
            'rejected': 0,
            'skipped': 0,
        }

        today = date.today()
        for task in sorted_tasks:
            days_to_deadline = (task.deadline - today).days

            if days_to_deadline < 0:
                log.error(f"{task.company_code}: DEADLINE PASSED ({task.deadline})")
                task.status = "deadline_passed"
                results['skipped'] += 1
                continue

            log.info(f"\n{'='*50}")
            log.info(f"{task.company_code} | {task.period} | {days_to_deadline} days to deadline")

            if dry_run:
                log.info("DRY RUN - skipping actual submission")
                task.status = "dry_run"
                results['submitted'] += 1
                continue

            try:
                result = self.submitter.submit_with_retry(
                    zip_path=task.zip_path,
                    company_code=task.company_code,
                    filing_type=task.filing_type,
                    period=task.period,
                )

                if result.status == SubmissionStatus.ACCEPTED:
                    task.status = "accepted"
                    results['accepted'] += 1
                    log.info(f"✅ ACCEPTED: {result.submission_id}")
                elif result.status == SubmissionStatus.ACCEPTED_WITH_WARNINGS:
                    task.status = "accepted_with_warnings"
                    results['accepted'] += 1
                    log.warning(f"⚠️ ACCEPTED WITH WARNINGS: {len(result.warnings)} warnings")
                else:
                    task.status = "rejected"
                    results['rejected'] += 1
                    log.error(f"❌ REJECTED: {len(result.errors)} errors")

                results['submitted'] += 1

                # Rate limit delay between submissions
                time.sleep(self.submitter.RATE_LIMIT_DELAY)

            except Exception as e:
                log.error(f"Failed: {e}")
                task.status = f"error: {e}"
                results['skipped'] += 1

        log.info(f"\nBatch Complete: {results}")
        return results

import requests as req
```

---

## IDXnet vs EDINET API Comparison

| Aspect | IDXnet | EDINET (Japan) |
|--------|--------|----------------|
| **API Access** | Limited/restricted | Full REST API public |
| **Bulk Download** | No | Yes (Edinet API) |
| **Real-time Validation** | Yes (on submission) | No (pre-submission) |
| **Status Tracking** | Portal only | API endpoint |
| **Authentication** | Username/password | OAuth 2.0 / API key |
| **Rate Limit** | Undisclosed | 5000 req/day |
| **Error Detail** | Detailed codes | Standard HTTP |
| **Webhook Support** | No | No |

---

## Related

- [[Indonesia-Stock-Exchange-IDX]] — BEI entity overview
- [[Indonesia-Regulatory-Landscape]] — Regulatory framework (OJK/DJP)
- [[XBRL-IDXnet-Submission]] — High-level submission workflow
- [[Arelle]] — XBRL validation engine
- [[Formula-Asersi-XBRL]] — Formula validation rules
- [[XBRL-Instance-Document-Howto]] — Instance document creation
- [[Arelle-Python-API-Tutorial]] — Python API for validation

## Sources

- [IDXnet Portal](https://idxnet.idx.co.id)
- [BEI XBRL Information](https://www.idx.co.id/xbrl)
- [IDX XBRL Company Filings](https://www.idx.co.id/perusahaan-tercatal/xbrl)
