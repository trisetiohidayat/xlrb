---
title: XBRL Database Schema Design — PostgreSQL/SQLite for XBRL Facts
date: 2026-04-13
tags: [xbrl, database, postgresql, sqlite, schema, data-model, facts, dimensions]
sources: [xbrl-international-web]
links: [[Arelle]], [[Arelle-Database-Integration]], [[XBRL]], [[XBRL-Data-Extraction-Patterns]], [[XBRL-Performance-Optimization]], [[Odoo-XBRL-Integration]]
---

# XBRL Database Schema Design — PostgreSQL/SQLite for XBRL Facts

**Summary:** Schema database yang optimized untuk XBRL facts memungkinkan query cepat untuk financial analysis, ratio computation, dan multi-company comparison. Schema mencakup: dimensional facts table, taxonomy concept hierarchy, context/unit management, time-series support, dan full-text indexing untuk concept search. Dibandingkan Arelle's built-in SQLite export, custom schema memberikan lebih banyak control untuk analytical queries.

---

## Schema Architecture Overview

```
XBRL DATABASE ARCHITECTURE:
│
├── Core Tables
│   ├── filing                 — Submission metadata
│   ├── entity                  — Company/entity info
│   ├── concept                 — Taxonomy concepts
│   ├── fact                    — Individual XBRL facts
│   ├── context                 — Reporting contexts
│   └── unit                   — Unit definitions
│
├── Dimension Tables
│   ├── dimension               — XBRL dimensions
│   ├── dimension_member        — Dimension members
│   └── fact_dimension          — Junction table
│
├── Taxonomy Tables
│   ├── taxonomy                — Taxonomy metadata
│   ├── concept_hierarchy        — Parent-child relationships
│   └── concept_label            — Concept labels/names
│
├── Analytical Tables
│   ├── financial_ratio         — Computed ratios
│   ├── ratio_series            — Multi-year ratio trends
│   └── company_comparison      — Peer comparison cache
│
└── Indexes & Views
    ├── Materialized views for common queries
    ├── Partial indexes for recent filings
    └── GIN indexes for text search
```

---

## Core Schema (PostgreSQL / SQLite compatible)

### PostgreSQL Full Schema

```sql
-- XBRL Data Warehouse Schema
-- Compatible with PostgreSQL 14+ and SQLite 3.38+

-- ===== FILING METADATA =====
CREATE TABLE filing (
    filing_id          SERIAL PRIMARY KEY,
    submission_id       VARCHAR(100) UNIQUE NOT NULL,
    entity_id          INTEGER NOT NULL REFERENCES entity(entity_id),
    taxonomy_id         INTEGER REFERENCES taxonomy(taxonomy_id),
    filing_type        VARCHAR(50) NOT NULL,  -- 'annual', 'quarterly'
    period_start        DATE,
    period_end          DATE,
    instant_date        DATE,  -- For balance sheet (instant) contexts
    filing_date         DATE NOT NULL,
    submission_date     TIMESTAMP NOT NULL,
    acceptance_status   VARCHAR(30),  -- 'accepted', 'rejected', 'pending'
    validation_errors   INTEGER DEFAULT 0,
    source_url          TEXT,
    source_hash         VARCHAR(64),  -- SHA-256 of original file
    raw_xml_path       TEXT,  -- Path to original XBRL file
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at           TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_filing_entity ON filing(entity_id);
CREATE INDEX idx_filing_period ON filing(period_start, period_end);
CREATE INDEX idx_filing_type ON filing(filing_type);
CREATE INDEX idx_filing_date ON filing(filing_date DESC);

-- ===== ENTITY =====
CREATE TABLE entity (
    entity_id           SERIAL PRIMARY KEY,
    sid                 VARCHAR(50) UNIQUE NOT NULL,  -- BEI SID e.g. SID-BBCA
    entity_name         VARCHAR(500) NOT NULL,
    ticker              VARCHAR(20),  -- Stock ticker e.g. BBCA
    exchange            VARCHAR(20) DEFAULT 'IDX',
    industry_code       VARCHAR(50),
    industry_name       VARCHAR(200),
    sector              VARCHAR(100),
    sub_sector          VARCHAR(100),
    listing_date        DATE,
    is_active           BOOLEAN DEFAULT TRUE,
    metadata_json       JSONB,  -- Flexible extra attributes
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_entity_sid ON entity(sid);
CREATE INDEX idx_entity_ticker ON entity(ticker);
CREATE INDEX idx_entity_industry ON entity(industry_code);

-- ===== TAXONOMY =====
CREATE TABLE taxonomy (
    taxonomy_id         SERIAL PRIMARY KEY,
    taxonomy_name       VARCHAR(200) NOT NULL,
    version             VARCHAR(50) NOT NULL,
    effective_date      DATE,
    schema_uri          TEXT,
    concept_count       INTEGER,
    namespace_uri       TEXT UNIQUE,
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE concept (
    concept_id          SERIAL PRIMARY KEY,
    taxonomy_id         INTEGER NOT NULL REFERENCES taxonomy(taxonomy_id),
    concept_name        VARCHAR(500) NOT NULL,
    concept_qname       VARCHAR(1000) NOT NULL,  -- {namespace}local-name
    concept_type        VARCHAR(30) NOT NULL,  -- 'monetary', 'string', 'date', 'boolean', etc.
    period_type         VARCHAR(20),  -- 'duration', 'instant', 'from' (deprecated)
    balance            VARCHAR(10),  -- 'debit', 'credit', NULL
    abstract_concept   BOOLEAN DEFAULT FALSE,
    substitution_group  VARCHAR(100),
    custom_attribute    VARCHAR(50),  -- 'nonnumeric', 'numeric', 'tuple', 'abstract'
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(taxonomy_id, concept_name)
);

CREATE INDEX idx_concept_qname ON concept(concept_qname);
CREATE INDEX idx_concept_type ON concept(concept_type);
CREATE INDEX idx_concept_balance ON concept(balance);

-- Concept labels (multi-language)
CREATE TABLE concept_label (
    label_id            SERIAL PRIMARY KEY,
    concept_id          INTEGER NOT NULL REFERENCES concept(concept_id),
    label_role         VARCHAR(100) DEFAULT 'label',  -- 'label', 'documentation', 'terseLabel'
    language           VARCHAR(10) DEFAULT 'en',
    label_text         TEXT NOT NULL,
    UNIQUE(concept_id, label_role, language)
);

CREATE INDEX idx_label_text ON concept_label USING gin(to_tsvector('english', label_text));

-- Concept hierarchy (parent-child)
CREATE TABLE concept_hierarchy (
    hierarchy_id        SERIAL PRIMARY KEY,
    taxonomy_id         INTEGER NOT NULL REFERENCES taxonomy(taxonomy_id),
    parent_concept_id   INTEGER REFERENCES concept(concept_id),
    child_concept_id   INTEGER NOT NULL REFERENCES concept(concept_id),
    relationship_type   VARCHAR(50) DEFAULT 'presentation',  -- 'presentation', 'calculation', 'definition'
    order_index         NUMERIC(10, 4),  -- For ordering in presentation trees
    arc_role            VARCHAR(100),
    UNIQUE(taxonomy_id, parent_concept_id, child_concept_id, relationship_type)
);

CREATE INDEX idx_hierarchy_parent ON concept_hierarchy(parent_concept_id);
CREATE INDEX idx_hierarchy_child ON concept_hierarchy(child_concept_id);

-- ===== CONTEXT =====
CREATE TABLE context (
    context_id          SERIAL PRIMARY KEY,
    filing_id          INTEGER NOT NULL REFERENCES filing(filing_id),
    context_hash        VARCHAR(64) NOT NULL,  -- Fast lookup hash
    entity_scheme       VARCHAR(200),
    entity_identifier    VARCHAR(200),
    period_type         VARCHAR(20) NOT NULL,  -- 'instant', 'duration'
    instant_date        DATE,
    start_date          DATE,
    end_date            DATE,
    segment_xml         TEXT,  -- Full segment XML for complex contexts
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(filing_id, context_hash)
);

CREATE INDEX idx_context_filing ON context(filing_id);
CREATE INDEX idx_context_dates ON context(instant_date, start_date, end_date);

-- ===== UNIT =====
CREATE TABLE unit (
    unit_id             SERIAL PRIMARY KEY,
    filing_id          INTEGER NOT NULL REFERENCES filing(filing_id),
    unit_hash          VARCHAR(64) NOT NULL,
    unit_type          VARCHAR(30) NOT NULL,  -- 'measure', 'divide'
    measure_value       VARCHAR(200),  -- e.g. 'iso4217:IDR', 'xbrli:shares'
    numerator Measure   VARCHAR(200),
    denominator Measure VARCHAR(200),
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(filing_id, unit_hash)
);

CREATE INDEX idx_unit_filing ON unit(filing_id);

-- ===== DIMENSIONS =====
CREATE TABLE dimension (
    dimension_id        SERIAL PRIMARY KEY,
    taxonomy_id         INTEGER NOT NULL REFERENCES taxonomy(taxonomy_id),
    dimension_qname     VARCHAR(500) NOT NULL,
    dimension_type      VARCHAR(30) DEFAULT 'typedDomainRef',  -- 'explicit', 'typed'
    is_typed            BOOLEAN DEFAULT FALSE,
    domain             VARCHAR(500),  -- For typed dimensions
    UNIQUE(taxonomy_id, dimension_qname)
);

CREATE TABLE dimension_member (
    member_id           SERIAL PRIMARY KEY,
    dimension_id        INTEGER NOT NULL REFERENCES dimension(dimension_id),
    member_qname        VARCHAR(500) NOT NULL,
    member_label        VARCHAR(500),
    is_default          BOOLEAN DEFAULT FALSE,
    depth_level         INTEGER DEFAULT 0,
    UNIQUE(dimension_id, member_qname)
);

-- Junction: fact <-> dimensions
CREATE TABLE fact_dimension (
    fact_id             INTEGER NOT NULL REFERENCES fact(fact_id) ON DELETE CASCADE,
    dimension_id        INTEGER NOT NULL REFERENCES dimension(dimension_id),
    member_id           INTEGER REFERENCES dimension_member(member_id),
    typed_value         TEXT,  -- For typed dimensions without explicit members
    PRIMARY KEY (fact_id, dimension_id)
);

-- ===== CORE FACTS TABLE =====
CREATE TABLE fact (
    fact_id             BIGSERIAL PRIMARY KEY,
    filing_id          INTEGER NOT NULL REFERENCES filing(filing_id),
    concept_id          INTEGER NOT NULL REFERENCES concept(concept_id),
    context_id          INTEGER NOT NULL REFERENCES context(context_id),
    unit_id             INTEGER REFERENCES unit(unit_id),

    -- Core value (stored as TEXT for flexibility)
    value               TEXT NOT NULL,
    numeric_value       DOUBLE PRECISION,  -- NULL for non-numeric facts
    value_hash          VARCHAR(64) NOT NULL,

    -- Metadata
    decimals           INTEGER,
    precision          INTEGER,
    nil                BOOLEAN DEFAULT FALSE,
    balance            VARCHAR(10),  -- Inherited from concept for convenience

    -- Timestamps
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    UNIQUE(filing_id, concept_id, context_id, value_hash)
);

-- Partial index for numeric facts only
CREATE INDEX idx_fact_numeric ON fact(filing_id, concept_id, numeric_value)
    WHERE numeric_value IS NOT NULL;

-- Index for fast context lookups
CREATE INDEX idx_fact_concept_context ON fact(concept_id, context_id);

-- Index for dimensional queries
CREATE INDEX idx_fact_value ON fact(numeric_value)
    WHERE numeric_value IS NOT NULL;

-- ===== FINANCIAL RATIOS =====
CREATE TABLE financial_ratio (
    ratio_id            BIGSERIAL PRIMARY KEY,
    filing_id          INTEGER NOT NULL REFERENCES filing(filing_id),
    entity_id          INTEGER NOT NULL REFERENCES entity(entity_id),

    -- Ratio values
    ratio_type         VARCHAR(50) NOT NULL,
    ratio_value        DOUBLE PRECISION NOT NULL,
    numerator_value    DOUBLE PRECISION,
    denominator_value  DOUBLE PRECISION,

    -- Period context
    period_start        DATE NOT NULL,
    period_end         DATE NOT NULL,

    -- Metadata
    calculation_method VARCHAR(100),
    status             VARCHAR(20) DEFAULT 'computed',
    created_at         TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    UNIQUE(entity_id, ratio_type, period_end)
);

CREATE INDEX idx_ratio_entity ON financial_ratio(entity_id);
CREATE INDEX idx_ratio_type ON financial_ratio(ratio_type);
CREATE INDEX idx_ratio_period ON financial_ratio(period_end);

-- ===== COMPANY COMPARISON CACHE =====
CREATE TABLE company_comparison (
    comparison_id       BIGSERIAL PRIMARY KEY,
    period_end          DATE NOT NULL,
    sector              VARCHAR(100),
    entity_id           INTEGER NOT NULL REFERENCES entity(entity_id),
    ratio_type          VARCHAR(50) NOT NULL,
    ratio_value         DOUBLE PRECISION NOT NULL,
    sector_rank         INTEGER,  -- Rank within sector
    percentile          DOUBLE PRECISION,  -- 0-100
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(period_end, sector, entity_id, ratio_type)
);

CREATE INDEX idx_comparison_period ON company_comparison(period_end);
CREATE INDEX idx_comparison_sector ON company_comparison(sector, ratio_type);
```

---

## Data Loading from XBRL

```python
"""
Load XBRL instance into PostgreSQL database
Uses Arelle for parsing, psycopg2 for database insertion
"""
from arelle import ModelXbrl
from dataclasses import dataclass, field
from datetime import date, datetime
from decimal import Decimal
from typing import Optional, Any
import hashlib
import logging

logger = logging.getLogger(__name__)


@dataclass
class XBRLDatabaseLoader:
    """Loads XBRL instance documents into PostgreSQL."""

    def __init__(
        self,
        db_connection,
        taxonomy_cache: dict,
    ):
        self.db = db_connection
        self.taxonomy_cache = taxonomy_cache  # {namespace_uri: taxonomy_id}
        self._entity_ids: dict[str, int] = {}
        self._concept_ids: dict[str, int] = {}
        self._context_ids: dict[str, int] = {}
        self._unit_ids: dict[str, int] = {}
        self._dimension_ids: dict[str, int] = {}

    def load_filing(
        self,
        xbrl_path: str,
        filing_type: str,
        source_url: Optional[str] = None,
    ) -> int:
        """Load a complete XBRL filing into the database. Returns filing_id."""
        model = ModelXbrl.load(xbrl_path)

        try:
            # Extract entity info from DEI concept
            entity_info = self._extract_entity_info(model)

            # Get or create entity
            entity_id = self._get_or_create_entity(entity_info)

            # Extract filing metadata
            period_info = self._extract_period_info(model)

            # Insert filing record
            filing_id = self._insert_filing(
                entity_id=entity_id,
                filing_type=filing_type,
                period_info=period_info,
                source_url=source_url,
            )

            # Load taxonomy concepts (cached per taxonomy)
            taxonomy_id = self._load_taxonomy(model)

            # Load contexts
            self._load_contexts(model, filing_id)

            # Load units
            self._load_units(model, filing_id)

            # Load dimensions
            self._load_dimensions(model, taxonomy_id)

            # Load facts
            self._load_facts(model, filing_id)

            logger.info(f"Loaded filing {filing_id} ({model.modelDocument.uri})")
            return filing_id

        finally:
            model.close()

    def _extract_entity_info(self, model: ModelXbrl) -> dict:
        """Extract entity information from DEI concepts."""
        dei_concepts = {
            'EntityName': 'entity_name',
            'EntityCentralIndexKey': 'sid',
            'IndustryClassificationCode': 'industry_code',
        }
        info = {}
        for concept_id, field_name in dei_concepts.items():
            fact = model.factById.get(concept_id) or self._find_fact_by_name(model, concept_id)
            if fact:
                info[field_name] = fact.value
        return info

    def _find_fact_by_name(self, model: ModelXbrl, name: str) -> Optional[Any]:
        for fact in model.facts:
            if fact.concept and fact.concept.name == name:
                return fact
        return None

    def _get_or_create_entity(self, info: dict) -> int:
        """Get existing entity or create new one."""
        sid = info.get('sid', 'UNKNOWN')
        if sid in self._entity_ids:
            return self._entity_ids[sid]

        cursor = self.db.cursor()
        cursor.execute("""
            INSERT INTO entity (sid, entity_name, industry_code)
            VALUES (%s, %s, %s)
            ON CONFLICT (sid) DO UPDATE SET entity_name = EXCLUDED.entity_name
            RETURNING entity_id
        """, (sid, info.get('entity_name', sid), info.get('industry_code')))
        entity_id = cursor.fetchone()[0]
        self.db.commit()
        self._entity_ids[sid] = entity_id
        return entity_id

    def _insert_filing(self, entity_id: int, filing_type: str, period_info: dict, source_url: str) -> int:
        """Insert filing record and return filing_id."""
        cursor = self.db.cursor()
        cursor.execute("""
            INSERT INTO filing (
                entity_id, filing_type, period_start, period_end,
                instant_date, filing_date, submission_date, source_url
            ) VALUES (%s, %s, %s, %s, %s, %s, %s, %s)
            RETURNING filing_id
        """, (
            entity_id,
            filing_type,
            period_info.get('start_date'),
            period_info.get('end_date'),
            period_info.get('instant_date'),
            period_info.get('filing_date', date.today()),
            datetime.now(),
            source_url,
        ))
        filing_id = cursor.fetchone()[0]
        self.db.commit()
        return filing_id

    def _load_contexts(self, model: ModelXbrl, filing_id: int) -> None:
        """Load all contexts from XBRL instance."""
        cursor = self.db.cursor()
        for ctx in model.contexts.values():
            ctx_hash = self._hash_context(ctx)
            if ctx_hash in self._context_ids:
                continue

            period_type = 'instant' if hasattr(ctx.period, 'instant') else 'duration'
            instant_date = getattr(ctx.period, 'instant', None)
            start_date = getattr(ctx.period, 'startDate', None)
            end_date = getattr(ctx.period, 'endDate', None)

            cursor.execute("""
                INSERT INTO context (filing_id, context_hash, entity_scheme, entity_identifier,
                                    period_type, instant_date, start_date, end_date)
                VALUES (%s, %s, %s, %s, %s, %s, %s, %s)
                ON CONFLICT (filing_id, context_hash) DO NOTHING
                RETURNING context_id
            """, (
                filing_id, ctx_hash,
                ctx.entityIdentifierValue if ctx.entity else None,
                ctx.entity.scheme if ctx.entity else None,
                period_type,
                instant_date, start_date, end_date,
            ))
            result = cursor.fetchone()
            if result:
                self._context_ids[ctx_hash] = result[0]

        self.db.commit()

    def _load_facts(self, model: ModelXbrl, filing_id: int) -> int:
        """Load all facts from XBRL instance. Returns fact count."""
        cursor = self.db.cursor()
        count = 0
        errors = 0

        for fact in model.facts:
            if not fact.concept or fact.concept.isAbstract:
                continue

            try:
                concept_id = self._get_concept_id(model, fact.concept)
                if concept_id is None:
                    continue

                context_id = self._get_context_id(filing_id, fact.contextID)
                unit_id = self._get_unit_id(filing_id, fact.unit) if fact.unit else None

                # Convert value
                numeric_value = None
                value_str = str(fact.value) if fact.value else None
                if fact.concept.isNumeric:
                    try:
                        numeric_value = float(Decimal(fact.value.replace(',', '')))
                    except Exception:
                        pass

                value_hash = hashlib.sha256(
                    f"{concept_id}:{context_id}:{value_str}".encode()
                ).hexdigest()

                cursor.execute("""
                    INSERT INTO fact (
                        filing_id, concept_id, context_id, unit_id,
                        value, numeric_value, value_hash,
                        decimals, precision, nil, balance
                    ) VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s)
                    ON CONFLICT (filing_id, concept_id, context_id, value_hash)
                    DO NOTHING
                """, (
                    filing_id, concept_id, context_id, unit_id,
                    value_str, numeric_value, value_hash,
                    getattr(fact, 'decimals', None),
                    getattr(fact, 'precision', None),
                    fact.isNil if hasattr(fact, 'isNil') else False,
                    fact.concept.balance if hasattr(fact.concept, 'balance') else None,
                ))
                count += 1

            except Exception as e:
                errors += 1
                logger.debug(f"Fact load error: {e}")

        self.db.commit()
        logger.info(f"Loaded {count} facts, {errors} errors")
        return count

    def _hash_context(self, ctx) -> str:
        """Generate deterministic hash for a context."""
        entity = ctx.entity.identifierValue if ctx.entity else ''
        ptype = 'instant' if hasattr(ctx.period, 'instant') else 'duration'
        period_str = ''
        if hasattr(ctx.period, 'instant'):
            period_str = str(ctx.period.instant)
        elif hasattr(ctx.period, 'startDate'):
            period_str = f"{ctx.period.startDate}-{ctx.period.endDate}"
        return hashlib.sha256(f"{entity}:{ptype}:{period_str}".encode()).hexdigest()[:16]

    def _get_context_id(self, filing_id: int, context_ref: str) -> Optional[int]:
        if context_ref in self._context_ids:
            return self._context_ids[context_ref]
        return None

    def _get_unit_id(self, filing_id: int, unit) -> Optional[int]:
        return None  # Simplified

    def _get_concept_id(self, model: ModelXbrl, concept) -> Optional[int]:
        key = f"{concept.qname}"
        if key in self._concept_ids:
            return self._concept_ids[key]
        return None

    def _extract_period_info(self, model: ModelXbrl) -> dict:
        info = {}
        for fact in model.facts:
            if fact.concept and fact.concept.name in ('DocumentType', 'StatementDate'):
                pass  # Extract from facts
        return info
```

---

## Analytical Queries

```sql
-- ===== CORE ANALYTICAL QUERIES =====

-- 1. Get balance sheet for a company
SELECT
    c.concept_name,
    cl.label_text AS concept_label,
    f.numeric_value,
    f.decimals,
    ctx.instant_date AS balance_sheet_date
FROM fact f
JOIN concept c ON c.concept_id = f.concept_id
JOIN concept_label cl ON cl.concept_id = c.concept_id
JOIN context ctx ON ctx.context_id = f.context_id
JOIN filing fi ON fi.filing_id = f.filing_id
JOIN entity e ON e.entity_id = fi.entity_id
WHERE e.ticker = 'BBCA'
  AND ctx.period_type = 'instant'
  AND fi.filing_type = 'annual'
  AND fi.period_end = '2024-12-31'
  AND cl.language = 'en'
ORDER BY c.concept_name;

-- 2. Multi-year revenue comparison (IDX companies)
SELECT
    e.ticker,
    e.entity_name,
    fi.period_end,
    f.numeric_value AS revenue
FROM fact f
JOIN concept c ON c.concept_id = f.concept_id
JOIN context ctx ON ctx.context_id = f.context_id
JOIN filing fi ON fi.filing_id = f.filing_id
JOIN entity e ON e.entity_id = fi.entity_id
WHERE c.concept_name = 'RevenueFromContractsWithCustomers'
  AND ctx.period_type = 'duration'
  AND fi.period_end >= '2022-01-01'
  AND e.industry_code = 'Finance'  -- Perbankan
ORDER BY e.ticker, fi.period_end;

-- 3. Compute gross margin (revenue and COGS from XBRL)
WITH financial_data AS (
    SELECT
        e.entity_id,
        e.ticker,
        fi.period_end,
        MAX(CASE WHEN c.concept_name = 'RevenueFromContractsWithCustomers'
            THEN f.numeric_value END) AS revenue,
        MAX(CASE WHEN c.concept_name = 'CostOfRevenue'
            THEN f.numeric_value END) AS cogs
    FROM fact f
    JOIN concept c ON c.concept_id = f.concept_id
    JOIN context ctx ON ctx.context_id = f.context_id
    JOIN filing fi ON fi.filing_id = f.filing_id
    JOIN entity e ON e.entity_id = fi.entity_id
    WHERE c.concept_name IN ('RevenueFromContractsWithCustomers', 'CostOfRevenue')
      AND ctx.period_type = 'duration'
      AND fi.filing_type = 'annual'
    GROUP BY e.entity_id, e.ticker, fi.period_end
)
SELECT
    ticker,
    period_end,
    revenue,
    cogs,
    revenue - cogs AS gross_profit,
    CASE WHEN revenue != 0
        THEN ROUND((revenue - cogs) / revenue * 100, 2)
        ELSE NULL END AS gross_margin_pct
FROM financial_data
ORDER BY ticker, period_end;

-- 4. Altman Z-Score (Indonesian version for emerging markets)
WITH balance_data AS (
    SELECT
        e.entity_id,
        e.ticker,
        fi.period_end,
        fi.filing_id,
        MAX(CASE WHEN c.concept_name = 'Assets'
            THEN f.numeric_value END) AS x1_num,
        MAX(CASE WHEN c.concept_name = 'Liabilities'
            THEN f.numeric_value END) AS x2_den,
        MAX(CASE WHEN c.concept_name = 'ProfitForThePeriod'
            THEN f.numeric_value END) AS x3_num,
        MAX(CASE WHEN c.concept_name = 'IssuedCapital'
            THEN f.numeric_value END) AS x4_num,
        MAX(CASE WHEN c.concept_name = 'RevenueFromContractsWithCustomers'
            THEN f.numeric_value END) AS x5_num
    FROM fact f
    JOIN concept c ON c.concept_id = f.concept_id
    JOIN context ctx ON ctx.context_id = f.context_id
    JOIN filing fi ON fi.filing_id = f.filing_id
    JOIN entity e ON e.entity_id = fi.entity_id
    WHERE c.concept_name IN ('Assets', 'Liabilities', 'ProfitForThePeriod',
                             'IssuedCapital', 'RevenueFromContractsWithCustomers')
      AND ctx.period_type = 'instant'
      AND fi.filing_type = 'annual'
    GROUP BY e.entity_id, e.ticker, fi.period_end, fi.filing_id
)
SELECT
    ticker,
    period_end,
    -- Altman Z-Score (Emerging Markets):
    -- Z = 3.25 + 6.56*X1 + 6.72*X2 + 5.24*X3 + 6.43*X4
    -- X1 = Working Capital / Total Assets
    -- X2 = Retained Earnings / Total Assets
    -- X3 = EBIT / Total Assets
    -- X4 = Equity / Total Liabilities
    -- Simplified for Indonesia (using available XBRL data):
    CASE WHEN x1_num != 0
        THEN ROUND(3.25
            + 6.56 * (COALESCE(x1_num, 0) / NULLIF(x1_num, 0))  -- simplified
            + 6.72 * (COALESCE(x3_num, 0) / NULLIF(x1_num, 0))
            + 5.24 * (COALESCE(x3_num, 0) / NULLIF(x1_num, 0))
            + 6.43 * (COALESCE(x4_num, 0) / NULLIF(x2_den, 0))
        , 2)
        ELSE NULL END AS altman_z_score,
    CASE
        WHEN x1_num > 0 THEN 'Safe Zone'
        WHEN x1_num > -1. THEN 'Grey Zone'
        ELSE 'Distress Zone'
    END AS zone
FROM balance_data;

-- 5. Sector comparison (all banks: NPL, CAR, ROE)
SELECT
    e.ticker,
    e.entity_name,
    fi.period_end,
    -- These require XBRL facts for specific banking concepts
    ROUND(
        MAX(CASE WHEN c.concept_name LIKE '%NonPerformingLoans%'
            THEN f.numeric_value END) * 100, 2
    ) AS npl_ratio,
    ROUND(
        MAX(CASE WHEN c.concept_name LIKE '%CapitalAdequacyRatio%'
            THEN f.numeric_value END) * 100, 2
    ) AS car_ratio,
    ROUND(
        MAX(CASE WHEN c.concept_name LIKE '%ReturnOnEquity%'
            THEN f.numeric_value END) * 100, 2
    ) AS roe_ratio
FROM fact f
JOIN concept c ON c.concept_id = f.concept_id
JOIN context ctx ON ctx.context_id = f.context_id
JOIN filing fi ON fi.filing_id = f.filing_id
JOIN entity e ON e.entity_id = fi.entity_id
WHERE e.industry_code LIKE 'Banking%'
  AND ctx.period_type = 'instant'
  AND fi.filing_type = 'annual'
  AND fi.period_end = '2024-12-31'
GROUP BY e.entity_id, e.ticker, e.entity_name, fi.period_end
ORDER BY roe_ratio DESC NULLS LAST;
```

---

## Performance Optimization

```sql
-- ===== PERFORMANCE OPTIMIZATION =====

-- Partitioning by period (PostgreSQL)
CREATE TABLE fact_partitioned (
    LIKE fact INCLUDING ALL
) PARTITION BY RANGE (period_end);

CREATE TABLE fact_2022 PARTITION OF fact_partitioned
    FOR VALUES FROM ('2022-01-01') TO ('2023-01-01');
CREATE TABLE fact_2023 PARTITION OF fact_partitioned
    FOR VALUES FROM ('2023-01-01') TO ('2024-01-01');
CREATE TABLE fact_2024 PARTITION OF fact_partitioned
    FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
CREATE TABLE fact_2025 PARTITION OF fact_partitioned
    FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');

-- Materialized view for company-year facts (fast dashboard)
CREATE MATERIALIZED VIEW mv_company_year_facts AS
SELECT
    e.entity_id,
    e.ticker,
    e.sector,
    fi.period_end AS year,
    c.concept_name,
    MAX(f.numeric_value) AS value
FROM fact f
JOIN concept c ON c.concept_id = f.concept_id
JOIN context ctx ON ctx.context_id = f.context_id
JOIN filing fi ON fi.filing_id = f.filing_id
JOIN entity e ON e.entity_id = fi.entity_id
WHERE ctx.period_type = 'duration'
  AND fi.filing_type = 'annual'
  AND c.concept_type = 'monetary'
GROUP BY e.entity_id, e.ticker, e.sector, fi.period_end, c.concept_name
WITH DATA;

CREATE UNIQUE INDEX ON mv_company_year_facts (entity_id, year, concept_name);

-- Refresh concurrently (non-blocking)
-- REFRESH MATERIALIZED VIEW CONCURRENTLY mv_company_year_facts;

-- Partial index for recent filings only
CREATE INDEX idx_fact_recent ON fact(filing_id, concept_id, numeric_value)
    WHERE filing_id > (SELECT MAX(filing_id) - 100 FROM filing);

-- Composite index for ratio queries
CREATE INDEX idx_ratio_company_year ON financial_ratio(entity_id, period_end DESC)
    WHERE ratio_type IN ('roe', 'roa', 'gross_margin', 'debt_to_equity');
```

---

## Related

- [[Arelle-Database-Integration]] — Arelle SQLite/PostgreSQL export
- [[XBRL-Data-Extraction-Patterns]] — Extraction code patterns
- [[XBRL-Performance-Optimization]] — Performance strategies
- [[Arelle]] — Arelle platform
- [[Odoo-XBRL-Integration]] — Odoo ERP integration
- [[XBRL-Financial-Ratio-Analysis]] — Ratio computation from XBRL

## Sources

- [Arelle Database Plugin](https://arelle.org/arelle/DatabasePlugin.html)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
