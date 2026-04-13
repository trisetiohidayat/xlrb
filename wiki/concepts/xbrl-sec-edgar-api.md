---
title: SEC EDGAR XBRL API — Automated US Market Filings
date: 2026-04-12
tags: [xbrl, sec, edgar, api, rest, development, python, consumption]
sources: [sec-xbrl-web, xbrl-international-web]
links: [[SEC-XBRL]], [[XBRL-Data-Consumption]], [[Arelle]], [[Inline-XBRL]], [[ESEF]]
---

# SEC EDGAR XBRL API — Automated US Market Filings

**Summary:** SEC EDGAR menyediakan public XBRL API yang memungkinkan download automated filings — company facts, taxonomy concepts, taxonomy relationships, filed documents. EDGAR API adalah reference model paling advanced untuk XBRL API consumption, dan bisa jadi blueprint untuk Indonesia public API (saat ini tidak ada).

---

## EDGAR Architecture

```
SEC EDGAR Full-Text Search System
│
├── SEC Main Index    → sec.gov/Archives/edgar/full-index/
├── Company Filings  → sec.gov/cgi-bin/browse-edgar?action=getcompany
├── XBRL API         → data.sec.gov/api/xbrl/
│   ├── Company Facts     → /Facts/{cik}/{concept}.json
│   ├── Taxonomy Concepts → /TaxonomyConcept/{taxonomy}/{concept}.json
│   ├── Taxonomy Rels     → /TaxonomyRelationship/{from}/{to}.json
│   └── Filed Documents   → /FilingInformation/{cik}/{accession}.json
│
└── EDGAR Full-Text  → efts.sec.gov/LATEST/search-index?q=keywords
```

**Key difference from EDINET:** EDGAR API langsung exposed sebagai REST JSON — tidak perlu login, tidak perlu API key. Rate limit: 10 req/sec per IP.

---

## API Endpoints Deep Dive

### 1. Company Facts API

```
GET https://data.sec.gov/api/xbrl/{cik}/{concept}.json

Example: Apple (CIK: 0000320193), Revenue
GET https://data.sec.gov/api/xbrl/0000320193/Revenues.json
```

**Response structure:**

```json
{
  "cik": "0000320193",
  "entityName": "APPLE INC",
  "taxonomy": "us-gaap",
  "tags": [
    {
      "accn": "0000320193-24-000106",
      "fy": 2024,
      "fp": "Q1",
      "form": "10-Q",
      "filed": "2024-02-02",
      "frame": "CY2023Q4I",
      "concept": "us-gaap:Revenues",
      "unitRef": "usd",
      "period": "2024-01-03",
      "val": 119575000000,
      "accn_before": "0000320193-23-000147",
      "fy_before": 2023,
      "fp_before": "Q1"
    }
  ]
}
```

### 2. Company Submissions API

```
GET https://data.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK={cik}&type=10-K
```

Or via SEC API:

```
GET https://data.sec.gov/submissions/CIK{cik}.json
```

**Response:**

```json
{
  "cik": "0000320193",
  "name": "APPLE INC",
  "state": "CA",
  "stateOfIncorporation": "CA",
  "fiscalYearEnd": "0930",
  "filings": {
    "recent": {
      "accessionNumber": ["0000320193-24-000106", ...],
      "filingDate": ["2024-02-02", ...],
      "form": ["10-Q", ...],
      "primaryDocument": ["d8bcdefg123.htm", ...]
    }
  }
}
```

### 3. Taxonomy Concept API

```
GET https://data.sec.gov/api/xbrl/TaxonomyConcept/us-gaap/{concept}.json

Example: Assets
GET https://data.sec.gov/api/xbrl/TaxonomyConcept/us-gaap/Assets.json
```

**Response:**

```json
{
  "taxonomy": "us-gaap",
  "concept": "Assets",
  "description": "Assets",
  "authentication": "None",
  "file": "https://www.sec.gov/files/Archives/...",
  "label": "Assets",
  "documentation": "Mean amount of resources ... ",
  "balance": "debit",
  "periodType": "duration",
  "type": "xbrli:monetaryItemType"
}
```

---

## Python API Client

### SEC EDGAR API Client

```python
import requests
import time
from dataclasses import dataclass
from typing import Optional

@dataclass
class SECFiling:
    cik: str
    accession: str
    form: str
    filed: str
    primary_doc: str

class EdgarAPIClient:
    """Python client for SEC EDGAR XBRL API."""

    BASE_URL = "https://data.sec.gov/api/xbrl"
    SUBMISSIONS_URL = "https://data.sec.gov/submissions"
    RATE_LIMIT = 0.1  # 10 req/sec = 0.1s between requests

    def __init__(self, user_agent: str):
        """
        Initialize with your user agent (SEC requires it).
        Format: CompanyName | contact@email.com | OdooVersion
        """
        self.session = requests.Session()
        self.session.headers.update({
            'User-Agent': user_agent,
            'Accept-Encoding': 'gzip, deflate',
            'Host': 'data.sec.gov',
        })
        self.last_request = 0

    def _rate_limit(self):
        """Enforce SEC rate limit: 10 req/sec max."""
        elapsed = time.time() - self.last_request
        if elapsed < self.RATE_LIMIT:
            time.sleep(self.RATE_LIMIT - elapsed)
        self.last_request = time.time()

    def get_company_facts(self, cik: str, concept: Optional[str] = None) -> dict:
        """
        Get company XBRL facts.

        If concept is None, returns all facts.
        Otherwise returns specific concept facts.
        """
        # Pad CIK to 10 digits
        cik_padded = cik.zfill(10)

        if concept:
            url = f"{self.BASE_URL}/Facts/{concept}.json"
            params = {'cik': cik_padded}
        else:
            url = f"{self.SUBMISSIONS_URL}/CIK{cik_padded}.json"

        self._rate_limit()
        response = self.session.get(url, params=params)
        response.raise_for_status()

        return response.json()

    def get_company_submissions(self, cik: str) -> dict:
        """Get company filing history."""
        cik_padded = cik.zfill(10)
        url = f"{self.SUBMISSIONS_URL}/CIK{cik_padded}.json"

        self._rate_limit()
        response = self.session.get(url)
        response.raise_for_status()

        return response.json()

    def get_all_facts_dataframe(self, cik: str) -> pd.DataFrame:
        """Load all company facts into pandas DataFrame."""
        cik_padded = cik.zfill(10)
        url = f"{self.SUBMISSIONS_URL}/CIK{cik_padded}.json"

        self._rate_limit()
        response = self.session.get(url)
        response.raise_for_status()
        data = response.json()

        rows = []
        for concept, facts_data in data.get('facts', {}).items():
            for tag in facts_data.get('units', {}).get('USD', []):
                rows.append({
                    'cik': cik_padded,
                    'concept': concept,
                    'form': tag.get('form'),
                    'filed': tag.get('filed'),
                    'period': tag.get('period'),
                    'value': tag.get('val'),
                    'fy': tag.get('fy'),
                    'fp': tag.get('fp'),
                    'frame': tag.get('frame'),
                })

        return pd.DataFrame(rows)

    def search_company(self, company_name: str) -> list[dict]:
        """Search for company by name to get CIK."""
        url = "https://www.sec.gov/cgi-bin/browse-edgar"
        params = {
            'action': 'getcompany',
            'company': company_name,
            'output': 'atom',
        }
        self._rate_limit()
        response = self.session.get(url, params=params)
        response.raise_for_status()

        # Parse Atom XML response
        root = etree.fromstring(response.content)
        ns = {'edgar': 'http://www.sec.gov/Archives/edgar/thirteenffilers'}

        results = []
        for company in root.findall('.//edgar:companyInfo', ns):
            results.append({
                'cik': company.findtext('edgar:cik', '', ns),
                'name': company.findtext('edgar:name', '', ns),
                'form': company.findtext('edgar:formType', '', ns),
            })
        return results
```

### Download All Filings for a Company

```python
import pandas as pd
from pathlib import Path

def download_company_filings(
    client: EdgarAPIClient,
    cik: str,
    forms: list[str] = ['10-K', '10-Q', '8-K', '20-F'],
    output_dir: Path = Path('sec_filings')
) -> pd.DataFrame:
    """
    Download all XBRL filings for a company.
    Includes both inline XBRL (.htm) and raw XBRL (.xml).
    """
    output_dir = Path(output_dir)
    output_dir.mkdir(parents=True, exist_ok=True)

    # Get submission history
    submissions = client.get_company_submissions(cik)

    records = []
    recent = submissions['filings']['recent']

    for i in range(len(recent['accessionNumber'])):
        accession = recent['accessionNumber'][i]
        form = recent['form'][i]
        filed = recent['filingDate'][i]
        primary_doc = recent['primaryDocument'][i]

        # Filter by form type
        if form not in forms:
            continue

        # Parse accession number for URL construction
        accession_clean = accession.replace('-', '')
        base_url = f"https://www.sec.gov/Archives/edgar/data/{int(cik)}/{accession_clean}"

        record = {
            'cik': cik,
            'accession': accession,
            'form': form,
            'filed': filed,
            'primary_doc': primary_doc,
            'htm_url': f"{base_url}/{primary_doc}",
            'xml_url': f"{base_url}/FilingSummary.xml",
            'ixbrl_url': f"{base_url}/{primary_doc}",  # inline XBRL is .htm
        }
        records.append(record)

        # Download primary document
        doc_dir = output_dir / cik.zfill(10) / form
        doc_dir.mkdir(parents=True, exist_ok=True)

        # Download inline XBRL (10-K/10-Q filings)
        if form in ['10-K', '10-Q']:
            htm_path = doc_dir / f"{accession_clean}.htm"
            if not htm_path.exists():
                time.sleep(0.15)  # extra rate limit for downloads
                r = client.session.get(record['ixbrl_url'])
                if r.status_code == 200:
                    htm_path.write_bytes(r.content)

    df = pd.DataFrame(records)
    df.to_csv(output_dir / f"{cik.zfill(10)}_filings.csv", index=False)
    return df
```

---

## Financial Analysis Pipeline

### Build Multi-Year Financial Dataset

```python
def build_sec_financial_dataset(
    client: EdgarAPIClient,
    ciks: list[str],
    concepts: list[str],
    output_db: str = "sec_financials.db"
) -> sqlite3.Connection:
    """
    Build financial dataset from SEC EDGAR API.
    For each company, pull specific concepts across years.
    """
    conn = sqlite3.connect(output_db)
    conn.execute("""
        CREATE TABLE IF NOT EXISTS sec_facts (
            fact_id INTEGER PRIMARY KEY,
            cik TEXT,
            company_name TEXT,
            concept TEXT,
            period TEXT,
            value REAL,
            unit TEXT,
            form TEXT,
            filed TEXT,
            fy INTEGER,
            fp TEXT,
            frame TEXT
        )
    """)

    for cik in ciks:
        print(f"Processing CIK: {cik}")
        submissions = client.get_company_submissions(cik)
        company_name = submissions.get('name', 'Unknown')

        # Get all facts for each concept
        for concept in concepts:
            try:
                facts = client.get_company_facts(cik, concept)
                for tag in facts.get('tags', []):
                    conn.execute("""
                        INSERT INTO sec_facts VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
                    """, (
                        None,
                        cik,
                        company_name,
                        concept,
                        tag.get('period'),
                        tag.get('val'),
                        tag.get('unitRef'),
                        tag.get('form'),
                        tag.get('filed'),
                        tag.get('fy'),
                        tag.get('fp'),
                        tag.get('frame'),
                    ))
            except Exception as e:
                print(f"  Error for {concept}: {e}")
                continue

        time.sleep(0.2)  # be polite between concepts

    conn.execute("CREATE INDEX idx_cik ON sec_facts(cik, fy)")
    conn.execute("CREATE INDEX idx_concept ON sec_facts(concept)")
    conn.commit()
    return conn

def analyze_apple_vs_samsung(client: EdgarAPIClient):
    """Compare Apple (0000320193) vs Samsung Electronics."""
    companies = {
        'AAPL': '0000320193',
        # Samsung (foreign private issuer, different CIK format)
    }

    concepts = ['us-gaap:Revenues', 'us-gaap:NetIncomeLoss',
                'us-gaap:Assets', 'us-gaap:Liabilities']

    for ticker, cik in companies.items():
        facts = client.get_all_facts_dataframe(cik)
        filtered = facts[facts['concept'].isin(concepts)]
        print(f"\n{ticker} ({cik}):")
        print(filtered[['concept', 'period', 'value', 'fy']].to_string())
```

---

## EDGAR API vs EDINET API — Comparison

| Aspect | SEC EDGAR API | EDINET API (Japan) |
|--------|-------------|-------------------|
| **Access** | Public, no auth | Requires API key |
| **Rate Limit** | 10 req/sec per IP | 60 req/min |
| **Format** | JSON | JSON |
| **Endpoints** | Company facts, submissions, taxonomy | Filing documents, XBRL, PDF |
| **Taxonomy** | US GAAP (~20K concepts) | J-GAAP + IFRS |
| **Inline XBRL** | Yes (10-K/10-Q) | No (plain XBRL) |
| **Document Types** | 10-K, 10-Q, 8-K, 20-F | Annual, quarterly, half-year |
| **History Available** | Full history | Limited |
| **Python Library** | sec-edgar-lib, pandas-datareader | edinet-wrapper |
| **Indonesia Gap** | Reference model | Reference model |
| **Indonesia Has** | Nothing | Nothing |

---

## Indonesia API Gap

**Indonesia (IDX) does NOT have a public XBRL API.** This is a major regulatory maturity gap:

```
Indonesia API Gap:
├── No EDGAR-style REST API
├── No EDINET-style API
├── IDXnet: web portal only (manual upload/download)
├── IDX XBRL Viewer: web interface, no API
└── Data consumption requires: manual web scraping
```

**Reference architecture** for Indonesia public API:

```python
# What an IDX Public API would look like (reference design)

class IDXPublicAPIClient:
    """
    Reference design for IDX Public XBRL API.
    Based on SEC EDGAR API architecture.
    """
    BASE_URL = "https://api.idx.co.id/xbrl/v1"  # hypothetical

    def get_company_filings(self, company_code: str) -> list[dict]:
        """GET /companies/{code}/filings — list submission history."""
        pass

    def get_filing_xbrl(self, filing_id: str) -> bytes:
        """GET /filings/{id}/xbrl — download XBRL instance."""
        pass

    def get_filing_taxonomy(self, filing_id: str) -> bytes:
        """GET /filings/{id}/taxonomy — download taxonomy snapshot."""
        pass

    def get_facts(self, company_code: str, concept: str,
                  year: int, period_type: str) -> list[dict]:
        """GET /companies/{code}/facts/{concept} — structured facts."""
        pass

    def get_company_list(self) -> list[dict]:
        """GET /companies — list all listed companies."""
        pass
```

This is currently hypothetical — Indonesia has no public API.

---

## Related

- [[SEC-XBRL]] — SEC entity page with US GAAP taxonomy
- [[XBRL-Data-Consumption]] — How third parties access XBRL data (includes EDGAR comparison)
- [[Arelle]] — Can consume SEC EDGAR API via plugin
- [[EDINET]] — Japan reference model
- [[XBRL-Pipeline-End-to-End]] — Pipeline that could consume EDGAR API data
- [[Indonesia-Stock-Exchange-IDX]] — Indonesia entity (no API gap documented here)

## Sources

- [SEC EDGAR API Documentation](https://www.sec.gov/developer)
- [SEC XBRL API](https://data.sec.gov/api/xbrl/)
- [SEC EDGAR Full-Text Search](https://efts.sec.gov/LATEST/search-index)
