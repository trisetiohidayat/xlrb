---
title: XBRL Open Data and Public Data Ecosystem — Democratizing Financial Information
date: 2026-04-13
tags: [xbrl, open-data, public-data, fintech, data-journalism, API, EDGAR, EDINET, developer, ecosystem]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-SEC-EDGAR-API]], [[XBRL-Data-Consumption]], [[XBRL-AI-ML-Pipeline]]
---

# XBRL Open Data and Public Data Ecosystem — Democratizing Financial Information

**Summary:** Beyond regulatory filing, XBRL is increasingly used as an open data format by investors, fintechs, data journalists, and researchers. This page covers: the open data movement for XBRL, SEC EDGAR as the gold standard, Indonesia's data gap, fintech XBRL products, data journalism use cases, developer tools, and how to build XBRL data pipelines for public consumption.

---

## The Open XBRL Movement

```
XBRL ECOSYSTEM EVOLUTION:
│
├── Phase 1: Regulatory Compliance (2008-present)
│   └── XBRL for mandatory filing — BEI, SEC, EDINET
│
├── Phase 2: Analytical Tools (2012-present)
│   └── Investors use XBRL for fundamental analysis
│
├── Phase 3: Open Data (2016-present)
│   └── XBRL as public infrastructure, no login required
│
└── Phase 4: AI/ML Consumption (2020-present)
    └── Training data, NLP on XBRL, automated analysis

CURRENT OPEN XBRL LEADERS:
├── SEC (USA) — data.sec.gov, full API access, 20K+ companies
├── EDINET (Japan) — Full REST API, bulk download, English
└── ESEF (EU) — Public access, iXBRL viewer, ENAME portal

INDONESIA GAP:
└── BEI IDXnet — Portal login required, no API, limited access
```

---

## Gold Standard: SEC EDGAR Open Data

The SEC provides the world's best open XBRL data infrastructure:

```python
"""
SEC EDGAR XBRL Open Data Pipeline
Fully public, no authentication required.
Download and process any US public company's XBRL filings.
"""
from dataclasses import dataclass
from datetime import datetime, date
from typing import Optional
import urllib.request
import json
import gzip

@dataclass
class SECCompanyFacts:
    """Company financial facts from SEC API."""
    cik: str
    entity_name: str
    facts: dict  # { concept -> [value, period, unit] }


class SECEdgarOpenData:
    """
    SEC EDGAR open data access — no API key required.
    All endpoints are public and free.
    """

    BASE_URL = "https://data.sec.gov"

    def __init__(self, user_agent: str):
        """
        user_agent: Your identifier for SEC (required)
        Format: "CompanyName ContactEmail"
        """
        self.user_agent = user_agent
        self.headers = {
            'User-Agent': user_agent,
            'Accept-Encoding': 'gzip',
        }

    def get_company_facts(self, cik: str) -> dict:
        """
        Get all XBRL facts for a company.
        Endpoint: https://data.sec.gov/submissions/CIK{cik}.json
        Returns company submissions metadata.
        """
        cik_padded = cik.zfill(10)
        url = f"{self.BASE_URL}/submissions/CIK{cik_padded}.json"

        with self._open(url) as response:
            data = self._parse_json(response)

        # Get filing details
        recent = data.get('recentSubmissions', {})
        return {
            'cik': cik_padded,
            'name': data.get('name'),
            'filings': recent[:10],  # Last 10 filings
        }

    def get_xbrl_facts(self, cik: str, accession_number: str) -> dict:
        """
        Get XBRL facts for a specific filing.
        Endpoint: https://data.sec.gov/submissions/CIK{cik}_calnnnn.json
        """
        cik_padded = cik.zfill(10)
        url = f"{self.BASE_URL}/submissions/CIK{cik_padded}_{accession_number}.json"

        with self._open(url) as response:
            return self._parse_json(response)

    def search_companies(self, query: str) -> list[dict]:
        """
        Search for companies by name.
        Endpoint: https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany
        """
        import urllib.parse
        encoded = urllib.parse.quote(query)
        url = f"https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&company={encoded}&owner=include&start=0&count=10"

        with self._open(url) as response:
            # Parse HTML (simplified)
            html = response.read().decode('utf-8')
            return self._parse_company_list(html)

    def get_sector_facts(
        self,
        sector: str,
        concepts: list[str],
        year: int,
    ) -> list[dict]:
        """
        Get facts for all companies in a sector (S&P 500, etc.)
        Batch API for open data research.
        """
        import time

        results = []
        # Get S&P 500 list (or use predefined list)
        sp500_ciks = self._get_sp500_ciks()

        for cik in sp500_ciks[:50]:  # Limit for demo
            try:
                facts = self.get_company_facts(cik)
                # Filter by sector, concepts, year
                results.append(facts)
                time.sleep(0.1)  # Respect SEC rate limits
            except Exception as e:
                print(f"Failed {cik}: {e}")

        return results

    def _open(self, url: str):
        """Open URL with proper headers."""
        req = urllib.request.Request(url, headers=self.headers)
        return urllib.request.urlopen(req)

    def _parse_json(self, response):
        """Parse JSON response, handle gzip."""
        import gzip
        import io

        if response.info().get('Content-Encoding') == 'gzip':
            return json.loads(gzip.decompress(response.read()))
        return json.loads(response.read())

    def _get_sp500_ciks(self) -> list[str]:
        """Get S&P 500 CIK list (from Wikipedia or local file)."""
        # Predefined for demo
        return [
            "0000320193",  # Apple
            "0001018724",  # Amazon
            "0001318605",  # Microsoft
            # ... more
        ]

    def get_all_facts_for_concept(
        self,
        concept: str,
        start_year: int,
        end_year: int,
    ) -> list[dict]:
        """
        Universe-wide query for a single concept.
        Useful for building comparison datasets.
        """
        # This requires the SEC's full-text search or XBRL DB
        # In practice, use the SEC's XBRL viewer API or Edgar API
        pass
```

### SEC EDGAR Data Products

| Product | URL | Description |
|---------|-----|-------------|
| **Company Submissions** | data.sec.gov/submissions | All filings per company |
| **Company Facts** | data.sec.gov/api/xbrl/companyfacts | All XBRL facts per company |
| **Company Assertions** | data.sec.gov/api/xbrl/companyAssertions | Formula assertions |
| **Institutional Holdings** | data.sec.gov/ownership | 13F filings |
| **XBRL Database** | ega.net/v2 | Third-party processed XBRL DB |
| **SEC EDGAR Search** | ecmd.sec.gov | Full-text search of filings |

### Developer SDKs for SEC Data

```python
# Python library: sec-edgar-api
# pip install sec-edgar-api

from sec_edgar_api import EdgarClient

edgar = EdgarClient(user_agent="ResearchBot research@example.com")

# Get Apple (CIK: 0000320193) facts
apple_facts = edgar.get_company_facts("0000320193")

# Get all 10-K filings
filings = edgar.get_filings(
    cik="0000320193",
    form="10-K",
    start_date="2020-01-01",
)

# Download XBRL instance
xbrl_url = edgar.get_xbrl_url(filings[0])
# → Download and parse with Arelle
```

---

## Indonesia Open XBRL Gap

```
INDONESIA XBRL DATA ACCESS:
│
├── Current State:
│   ├── IDXnet Portal — login required
│   ├── No public API
│   ├── No bulk download
│   └── No programmatic access
│
├── What Should Exist:
│   ├── api.idx.co.id/xbrl — public REST API
│   ├── data.idx.co.id — open data portal
│   ├── Bulk XBRL download (zip per quarter)
│   └── Company facts API (like SEC)
│
└── Gap Impact:
    ├── Indonesian fintech cannot build XBRL products
    ├── Academic research limited
    ├── Investor analysis manual
    └── No competitive pressure on IDXnet
```

### Building a Shadow Indonesia XBRL API

While waiting for BEI to build a proper API, build one yourself:

```python
"""
Indonesia XBRL Open Data Aggregator
Scrapes IDXnet (with permission) to build public XBRL data API.
WARNING: Check robots.txt, terms of service before scraping.
"""

import hashlib
import time
from dataclasses import dataclass
from datetime import date
from typing import Optional
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.options import Options

@dataclass
class IndonesiaXBRLFiling:
    """Reconstructed Indonesia XBRL filing."""
    entity_id: str
    entity_name: str
    sector: str
    period_end: date
    submission_date: date
    facts: dict
    xbrl_hash: str


class IndonesiaXBRLScraper:
    """
    Scrape IDXnet for XBRL filings (with proper authorization).
    For academic/non-commercial research use.
    """

    def __init__(self, headless: bool = True):
        options = Options()
        if headless:
            options.add_argument('--headless')
        options.add_argument('--no-sandbox')
        self.driver = webdriver.Chrome(options=options)

    def get_company_filings(self, ticker: str) -> list[dict]:
        """
        Get all XBRL filing links for a company.
        """
        url = f"https://www.idx.co.id/perusahaan-tercatat/laporan-keuangan/{ticker}"
        self.driver.get(url)
        time.sleep(2)

        filings = []
        rows = self.driver.find_elements(By.CSS_SELECTOR, '.filing-row')
        for row in rows:
            filings.append({
                'type': row.find_element(By.CLASS_NAME, 'filing-type').text,
                'period': row.find_element(By.CLASS_NAME, 'filing-period').text,
                'xbrl_link': row.find_element(By.CLASS_NAME, 'xbrl-link').get_attribute('href'),
                'xhtml_link': row.find_element(By.CLASS_NAME, 'xhtml-link').get_attribute('href'),
            })

        return filings

    def download_and_parse_xbrl(self, xbrl_url: str) -> dict:
        """
        Download XBRL from IDXnet and parse with Arelle.
        """
        # Download first (respect robots.txt)
        import requests
        resp = requests.get(xbrl_url, headers={'User-Agent': 'ResearchBot/1.0'})
        with open('/tmp/filing.xbrl', 'wb') as f:
            f.write(resp.content)

        # Parse with Arelle
        from arelle import ModelXbrl
        model = ModelXbrl.load('/tmp/filing.xbrl')

        facts = {}
        for fact in model.facts:
            if fact.concept:
                facts[fact.concept.name] = {
                    'value': fact.value,
                    'context': fact.contextID,
                    'unit': str(fact.unit) if fact.unit else None,
                }

        model.close()
        return facts

    def build_open_data_api(self, output_path: str) -> None:
        """
        Build open data API from scraped XBRL filings.
        Output: SQLite database + REST API
        """
        import sqlite3

        conn = sqlite3.connect(f"{output_path}/idx_xbrl_open.db")
        c = conn.cursor()

        c.execute("""
            CREATE TABLE IF NOT EXISTS filings (
                entity_id TEXT,
                entity_name TEXT,
                sector TEXT,
                period_end TEXT,
                submission_date TEXT,
                xbrl_hash TEXT,
                PRIMARY KEY (entity_id, period_end)
            )
        """)

        c.execute("""
            CREATE TABLE IF NOT EXISTS facts (
                entity_id TEXT,
                concept TEXT,
                value REAL,
                unit TEXT,
                context TEXT,
                period_end TEXT
            )
        """)

        conn.commit()

        # Now serve via Flask
        from flask import Flask, jsonify
        app = Flask(__name__)

        @app.route('/api/filing/<entity_id>')
        def get_filing(entity_id):
            c.execute("SELECT * FROM filings WHERE entity_id = ?", (entity_id,))
            return jsonify(c.fetchall())

        @app.route('/api/facts/<entity_id>/<period>')
        def get_facts(entity_id, period):
            c.execute(
                "SELECT * FROM facts WHERE entity_id=? AND period_end=?",
                (entity_id, period)
            )
            return jsonify([dict(r) for r in c.fetchall()])

        app.run(port=5000)


class IndonesiaXBRLBulkDownload:
    """
    Bulk download XBRL filings for research.
    For Indonesian regulators considering open data policy.
    """

    # Companies by sector (pre-scraped list)
    SECTOR_COMPANIES = {
        'Finance': [
            'BBCA', 'BMRI', 'BBNI', 'BBRI', 'BDMN',
        ],
        'Mining': [
            'ANTM', 'FREE', 'PTBA', 'ITMG', 'ADRO',
        ],
        'Manufacturing': [
            'ASII', 'GGRM', 'UNTR', 'TLKM', 'INDF',
        ],
    }

    def bulk_download(self, output_dir: str) -> None:
        """
        Download all XBRL filings for S&P-like index companies.
        For academic research, regulatory analysis.
        """
        import os
        from concurrent.futures import ThreadPoolExecutor, as_completed

        os.makedirs(output_dir, exist_ok=True)

        def download_company(ticker: str) -> dict:
            scraper = IndonesiaXBRLScraper(headless=True)
            filings = scraper.get_company_filings(ticker)

            saved = []
            for filing in filings:
                try:
                    xbrl_url = filing['xbrl_link']
                    # Download to output_dir/{ticker}/
                    save_path = f"{output_dir}/{ticker}/{filing['period']}.xbrl"
                    os.makedirs(os.path.dirname(save_path), exist_ok=True)

                    import requests
                    resp = requests.get(xbrl_url)
                    with open(save_path, 'wb') as f:
                        f.write(resp.content)

                    saved.append(save_path)
                except Exception as e:
                    print(f"Failed {ticker}/{filing['period']}: {e}")

            return {'ticker': ticker, 'saved': len(saved)}

        with ThreadPoolExecutor(max_workers=5) as executor:
            futures = {
                executor.submit(download_company, ticker): ticker
                for companies in self.SECTOR_COMPANIES.values()
                for ticker in companies
            }

            for future in as_completed(futures):
                result = future.result()
                print(f"Completed: {result['ticker']} ({result['saved']} files)")
```

---

## Fintech XBRL Products

### Commercial Products Using Open XBRL

| Product | Company | What They Do |
|---------|---------|-------------|
| **Alpha Architect** | Alpha Architect | Quant investing using XBRL fundamental data |
| **Kensho** | S&P Global | AI-powered financial analysis from XBRL |
| **Sentieo** | S&P Global | Document AI, XBRL search, financial research |
| **Finbox** | Finbox | Stock screening, DCF from XBRL data |
| **Ticker** | Ticker | Indonesian-focused fundamental analysis (manual) |
| **Esterum** | Esterum | European XBRL data marketplace |
| **XBRL Cloud** | XBRL Cloud | SEC filing analytics, data extraction |

### Building Your Own: Fundamental Analysis Pipeline

```python
"""
XBRL Fundamental Analysis Pipeline
Build a stock screener from XBRL data.
"""

import sqlite3
from dataclasses import dataclass
from datetime import date
from typing import Optional

@dataclass
class FinancialRatios:
    """Standard financial ratios from XBRL."""
    company: str
    period: date
    # Profitability
    gross_margin: float
    net_margin: float
    roe: float
    roa: float
    # Liquidity
    current_ratio: float
    quick_ratio: float
    # Leverage
    debt_to_equity: float
    debt_to_assets: float
    # Valuation
    pe_ratio: Optional[float]  # Market cap / Net income
    pb_ratio: Optional[float]  # Market cap / Book value


class FundamentalAnalysisPipeline:
    """
    Compute financial ratios from XBRL facts.
    Used by fintech for stock screening.
    """

    def __init__(self, db_path: str):
        self.conn = sqlite3.connect(db_path)

    def compute_ratios(self, entity_id: str, period_end: str) -> FinancialRatios:
        """Compute all financial ratios from XBRL facts."""
        c = self.conn.cursor()

        def get_fact(concept: str) -> float:
            c.execute(
                "SELECT value FROM facts WHERE entity_id=? AND concept=? AND period_end=?",
                (entity_id, concept, period_end)
            )
            result = c.fetchone()
            return result[0] if result else 0.0

        revenue = get_fact('RevenueFromContractsWithCustomers')
        cogs = get_fact('CostOfRevenue')
        net_income = get_fact('ProfitLoss')
        assets = get_fact('Assets')
        equity = get_fact('Equity')
        current_assets = get_fact('CurrentAssets')
        current_liabilities = get_fact('CurrentLiabilities')
        total_debt = get_fact('Liabilities')  # Approximation

        return FinancialRatios(
            company=entity_id,
            period=date.fromisoformat(period_end),
            gross_margin=(revenue - cogs) / revenue if revenue else 0.0,
            net_margin=net_income / revenue if revenue else 0.0,
            roe=net_income / equity if equity else 0.0,
            roa=net_income / assets if assets else 0.0,
            current_ratio=current_assets / current_liabilities if current_liabilities else 0.0,
            quick_ratio=(current_assets - get_fact('Inventories')) / current_liabilities if current_liabilities else 0.0,
            debt_to_equity=total_debt / equity if equity else 0.0,
            debt_to_assets=total_debt / assets if assets else 0.0,
            pe_ratio=None,  # Requires market cap data
            pb_ratio=None,  # Requires market cap data
        )

    def screen_by_criteria(
        self,
        min_roe: float = 0.15,
        max_debt_to_equity: float = 2.0,
        min_net_margin: float = 0.05,
        min_current_ratio: float = 1.0,
    ) -> list[dict]:
        """Screen companies by financial criteria."""
        c = self.conn.cursor()
        c.execute("SELECT DISTINCT entity_id FROM facts")
        companies = [r[0] for r in c.fetchall()]

        results = []
        for entity_id in companies:
            # Get most recent period
            c.execute(
                "SELECT period_end FROM facts WHERE entity_id=? ORDER BY period_end DESC LIMIT 1",
                (entity_id,)
            )
            row = c.fetchone()
            if not row:
                continue
            period_end = row[0]

            ratios = self.compute_ratios(entity_id, period_end)

            if (ratios.roe >= min_roe and
                ratios.debt_to_equity <= max_debt_to_equity and
                ratios.net_margin >= min_net_margin and
                ratios.current_ratio >= min_current_ratio):

                results.append({
                    'company': entity_id,
                    'period': period_end,
                    'roe': f"{ratios.roe:.1%}",
                    'de_ratio': f"{ratios.debt_to_equity:.2f}",
                    'net_margin': f"{ratios.net_margin:.1%}",
                    'current_ratio': f"{ratios.current_ratio:.2f}",
                    'gross_margin': f"{ratios.gross_margin:.1%}",
                })

        return sorted(results, key=lambda x: -float(x['roe'].replace('%', '')))
```

---

## Data Journalism with XBRL

### XBRL for Investigative Journalism

XBRL's open data nature enables financial journalism:

```python
"""
XBRL Data Journalism Pipeline
For investigating companies using public XBRL filings.
"""

class XBRLJournalismInvestigator:
    """
    Tools for financial journalists using XBRL data.
    """

    def flag_anomalies(self, entity_id: str, period_end: str) -> list[dict]:
        """
        Flag financial anomalies in a company's XBRL filing.
        For investigative reporting.
        """
        # 1. Revenue volatility check
        # 2. Related party transaction detection
        # 3. Segment reporting consistency
        # 4. Auditor change detection
        # 5. Accounting policy changes
        pass

    def compare_peers(self, entity_id: str, peers: list[str]) -> dict:
        """
        Compare a company against peers using XBRL data.
        For sector analysis stories.
        """
        pass

    def timeline_analysis(self, entity_id: str, years: int) -> dict:
        """
        Build financial timeline for a company.
        For multi-year investigative story.
        """
        pass

    def auditor_change_detector(self, entity_id: str) -> dict:
        """
        Detect auditor changes from XBRL.
        Often signals financial distress or fraud.
        """
        pass
```

### Public Data Stories Enabled by XBRL

| Story Type | Data Source | Example |
|------------|-------------|---------|
| **CEO pay vs performance** | SEC XBRL (Summary Compensation Table) | ProPublica investigations |
| **Tax avoidance** | XBRL + tax returns | ICIJ Panama Papers follow-up |
| **Sector health** | IDX XBRL (quarterly filings) | Indonesia sector analysis |
| **Climate risk** | ESEF ESG (SFDR) | European greenwashing analysis |
| **M&A target screening** | XBRL financial ratios | Quant deal sourcing |
| **Auditor quality** | Auditor change from XBRL | Audit quality ranking |

---

## Indonesia Open Data Opportunity

```
INDONESIA XBRL OPEN DATA BLUEPRINT:
│
├── Immediate (0-12 months):
│   ├── Publish XBRL filing calendar (scheduled filings)
│   ├── Export XBRL fact database (anonymized, aggregated)
│   └── Academic research data program (limited access)
│
├── Short-term (1-2 years):
│   ├── Public XBRL API (read-only, no auth for basic)
│   ├── Bulk download of historical XBRL (2012-present)
│   └── XBRL data portal (data.idx.co.id)
│
├── Medium-term (2-3 years):
│   ├── Interactive XBRL viewer (like SEC IX, EDINET)
│   ├── Company comparison tool
│   └── Sector-level analytics dashboard
│
└── Long-term (3-5 years):
    ├── Full open data with real-time updates
    ├── fintech ecosystem development
    └── XBRL as national data infrastructure
```

---

## Related

- [[XBRL-SEC-EDGAR-API]] — SEC EDGAR API deep dive
- [[XBRL-Data-Consumption]] — How investors consume XBRL
- [[XBRL-AI-ML-Pipeline]] — AI/ML using XBRL as training data
- [[IDXnet-Technical-Deep-Dive]] — IDXnet submission system (no open data)
- [[Indonesia-Regulatory-Landscape]] — Multi-agency data sharing

## Sources

- [SEC XBRL Open Data](https://www.sec.gov/developer)
- [EDINET API](https://disclosure.edinet-fsa.go.jp/)
- [XBRL US Data Standards](https://xbrl.us/data-standards/)
- [Open Data Indonesia](https://data.go.id/)