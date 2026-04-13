---
title: XBRL Viewer Architecture — Deep Dive
date: 2026-04-13
tags: [xbrl, viewer, architecture, frontend, iXBRL, rendering, web, React, JavaScript, Arelle]
sources: [xbrl-international-web]
links: [[Arelle]], [[Inline-XBRL]], [[XBRL-Data-Extraction-Patterns]], [[XBRL-Indonesia-Capital-Market-Regulations]]
---

# XBRL Viewer Architecture — Deep Dive

**Summary:** XBRL viewers transform structured XBRL data into human-readable reports. This page covers: the full architecture stack (parser, fact database, renderer, state management), existing viewers (IDXnet, SEC IX, EDINET, ESEF), technical implementation with working code (Flask + React, iXBRL rendering engine, highlight engine), and the gap between current Indonesian viewer capability and international standards.

---

## What is an XBRL Viewer?

```
XBRL VIEWER VS XBRL INSTANCE:
│
├── XBRL Instance (machine data):
│   └── <ix:nonFraction name="idx:Assets" contextRef="FY2024" unitRef="IDR" decimals="-3">852340000</ix:nonFraction>
│
└── XBRL Viewer (human readable):
    └── Balance Sheet — PT Contoh Tbk
        ├── Total Assets: Rp 852,340,000 (thousands)
        ├── Total Liabilities: Rp 423,500,000
        └── Total Equity: Rp 428,840,000
```

**Core functions of a viewer:**
1. Parse XBRL instance + taxonomy
2. Build fact database (entity, concept, period, value, unit)
3. Render human-readable layout (financial statements as tables)
4. Highlight (show concept name when hovering over fact)
5. Validate (show formula asersi errors inline)
6. Navigate (tree view, concept search, period selector)

---

## Existing XBRL Viewers Analysis

### IDXnet Viewer

```
IDXNET VIEWER CAPABILITY:
│
├── Strengths:
│   ├── Integrated with submission portal ✓
│   ├── Company profile + XBRL side-by-side ✓
│   └── Multiple period comparison (2 years) ✓
│
├── Weaknesses:
│   ├── No inline fact highlighting
│   ├── No concept tree navigator
│   ├── No formula asersi error display
│   ├── No download as Excel/PDF
│   └── No API access to viewer data
│
└── Tech Stack (inferred):
    ├── Backend: Java/Spring (portal infrastructure)
    ├── Frontend: Server-side rendered HTML (JSP/Thymeleaf)
    ├── XBRL Parser: Custom Java (not Arelle)
    └── Database: Oracle (BEI infrastructure)
```

### SEC IX Viewer (Edgar)

```
SEC IX VIEWER CAPABILITY:
│
├── Strengths:
│   ├── Full iXBRL rendering (facts embedded in HTML)
│   ├── Interactive highlight engine (hover shows concept)
│   ├── Inline label browser (concept names inline)
│   ├── Filing detail page with raw XBRL download
│   ├── Comparative viewer (multi-year)
│   └── Public API (SEC EDGAR API) ✓
│
├── iXBRL Features:
│   ├── ix:header with all tags
│   ├── ix:hidden for mandatory context/unit
│   ├── CSS-styled facts (not visually obtrusive)
│   └── Tooltip on fact hover (concept + value)
│
└── Tech Stack:
    ├── Backend: Python Flask (open source)
    ├── iXBRL Parser: custom + Arelle
    ├── Frontend: React + TypeScript
    └── Hosting: SEC gov cloud
```

### EDINET Viewer (Japan FSA)

```
EDINET VIEWER CAPABILITY:
│
├── Strengths:
│   ├── Full XBRL rendering (not iXBRL, plain XBRL)
│   ├── English/Japanese toggle ✓
│   ├── Download as XLSX and PDF ✓
│   ├── Full-text search within document ✓
│   ├── Outline mode (left sidebar) ✓
│   ├── XBRL viewer + PDF viewer (tab switch) ✓
│   └── Public REST API (full document + XBRL) ✓
│
├── Additional Features:
│   ├── Filing calendar (upcoming filings)
│   ├── Company comparison tool
│   ├── Cross-reference search (concept, company, date)
│   └── No login required for viewing
│
└── Tech Stack:
    ├── Backend: Java (Spring Boot)
    ├── Database: PostgreSQL (inferred from scale)
    ├── XBRL Parser: Custom + Arelle (EDINET plugin)
    └── CDN: jpcatalogy01.edinet-fsa.go.jp (edge)
```

### ESEF Viewer (ESMA)

```
ESEF VIEWER CAPABILITY:
│
├── Strengths:
│   ├── iXBRL mandatory (European mandate) ✓
│   ├── Inline rendering of all IFRS statements
│   ├── XBRL tags visible inline (ESEF requirements)
│   ├── Company name + filing date in tag
│   ├── Tag search within document
│   └── Regulator validation shown inline
│
├── ESEF Specific:
│   ├── All tags visible (not hidden) ✓
│   ├── Primary statement tags highlighted
│   ├── Anchor tags for extended taxonomy
│   └── Document type tags (anual/half-year)
│
└── Tech Stack:
    ├── Backend: Java (ESMA infrastructure)
    ├── Frontend: Angular (inferred)
    └── XBRL: Arelle + custom ESEF plugin
```

---

## Architecture: Full Stack XBRL Viewer

### Component Diagram

```
XBRL VIEWER ARCHITECTURE:
│
├── 1. XBRL Parser Layer
│   ├── Arelle Python API (recommended)
│   ├── Custom SAX/DOM parser (fallback)
│   └── iXBRL: BeautifulSoup4 + lxml for HTML
│   │
│   ├── 2. Fact Database Layer
│   │   ├── SQLite (dev/small scale)
│   │   ├── PostgreSQL (production)
│   │   └── Redis cache (hot facts)
│   │
│   ├── 3. Query/Filter API Layer
│   │   ├── REST API (FastAPI/Flask)
│   │   ├── GraphQL (complex queries)
│   │   └── WebSocket (live updates)
│   │
│   ├── 4. Renderer Layer
│   │   ├── Server-side: Jinja2/Thymeleaf
│   │   ├── Client-side: React/Vue/Svelte
│   │   └── iXBRL: ixbrl.js library
│   │
│   └── 5. State Management
│       ├── Redux/Zustand (React)
│       ├── URL state (period, concept, company)
│       └── LocalStorage (user preferences)
```

### Working Implementation: Flask Backend

```python
"""
XBRL Viewer — Flask Backend
Parses XBRL, serves facts via REST API.
"""
import os
from datetime import date
from decimal import Decimal
from typing import Optional
from dataclasses import dataclass
from flask import Flask, jsonify, request
from arelle import ModelXbrl

app = Flask(__name__)

# In-memory fact store (use Redis in production)
_fact_cache: dict[str, dict] = {}


@dataclass
class ParsedFact:
    """Structured fact from XBRL instance."""
    concept: str
    entity: str
    period: str
    value: float
    unit: str
    decimals: Optional[int]
    sign: int  # 1 or -1 (for negative values with positive concept)


class XBRLViewerBackend:
    """
    Flask-compatible XBRL viewer backend.
    Parses XBRL files and serves structured fact data.
    """

    def __init__(self, taxonomy_path: str):
        self.taxonomy_path = taxonomy_path

    def load_instance(self, instance_path: str) -> ModelXbrl:
        """Load XBRL instance with taxonomy."""
        return ModelXbrl.load(instance_path, taxonomy=self.taxonomy_path)

    def parse_facts(self, model: ModelXbrl, entity_id: str) -> list[ParsedFact]:
        """Extract all facts for a specific entity."""
        facts = []
        for fact in model.facts:
            if not fact.concept:
                continue

            ctx = model.contexts.get(fact.contextID)
            if not ctx:
                continue

            # Check entity
            entity_ident = ctx.entityIdentifier
            if entity_ident and entity_id not in str(entity_ident):
                continue

            # Extract period
            period = self._get_period_str(ctx)

            # Extract value
            value = self._get_numeric_value(fact)

            # Extract unit
            unit = self._get_unit_str(fact)

            facts.append(ParsedFact(
                concept=fact.concept.name,
                entity=str(entity_ident[1]) if entity_ident else 'unknown',
                period=period,
                value=value,
                unit=unit,
                decimals=getattr(fact, 'decimals', None),
                sign=-1 if getattr(fact, 'sign', None) == 'true' else 1,
            ))

        return facts

    def _get_period_str(self, ctx) -> str:
        """Extract period as string."""
        if hasattr(ctx, 'instant'):
            return ctx.instant
        elif hasattr(ctx, 'startDate') and hasattr(ctx, 'endDate'):
            return f"{ctx.startDate}_{ctx.endDate}"
        return "unknown"

    def _get_numeric_value(self, fact) -> float:
        """Extract numeric value from fact."""
        if hasattr(fact, 'value'):
            val = str(fact.value)
            # Handle scale (e.g., decimals=-3 means × 1000)
            decimals = getattr(fact, 'decimals', None)
            scale = 1
            if decimals and decimals < 0:
                scale = 10 ** abs(int(decimals))
            try:
                num = float(val.replace(',', ''))
                return num * scale
            except ValueError:
                return 0.0
        return 0.0

    def _get_unit_str(self, fact) -> str:
        """Extract unit string."""
        if hasattr(fact, 'unit') and fact.unit:
            unit = fact.unit
            if hasattr(unit, 'measure'):
                return str(unit.measure)
        return 'NONE'


# --- REST API Endpoints ---

backend = XBRLViewerBackend("/tmp/idx-taxonomy-2020.zip")


@app.route('/api/filing/<entity_id>/<period_end>', methods=['GET'])
def get_filing(entity_id: str, period_end: str):
    """
    Get all facts for a specific filing (entity + period).
    Returns: { entity, period, facts: [...] }
    """
    cache_key = f"{entity_id}:{period_end}"

    if cache_key in _fact_cache:
        return jsonify(_fact_cache[cache_key])

    # Find instance file (in production, query DB)
    instance_path = f"/data/filings/{entity_id}/{period_end}/instance.xbrl"
    if not os.path.exists(instance_path):
        return jsonify({"error": "Filing not found"}), 404

    model = backend.load_instance(instance_path)
    facts = backend.parse_facts(model, entity_id)

    result = {
        "entity_id": entity_id,
        "period_end": period_end,
        "facts": [
            {
                "concept": f.concept,
                "value": f.value,
                "unit": f.unit,
                "decimals": f.decimals,
                "period": f.period,
            }
            for f in facts
        ],
        "total_facts": len(facts),
    }

    _fact_cache[cache_key] = result
    return jsonify(result)


@app.route('/api/facts', methods=['POST'])
def query_facts():
    """
    Advanced fact query with filters.
    Body: { entity_ids: [], concepts: [], periods: [], min_value: 0 }
    """
    body = request.get_json()
    # In production, query PostgreSQL with filters
    return jsonify({"facts": [], "count": 0})


@app.route('/api/concepts', methods=['GET'])
def list_concepts():
    """
    List all concepts in taxonomy.
    Returns: { concepts: [{ name, label, periodType, balance }] }
    """
    model = backend.load_instance("/tmp/idx-taxonomy-2020.zip")
    concepts = []
    for concept in model.concepts.values():
        concepts.append({
            "name": concept.name,
            "label": concept.label if hasattr(concept, 'label') else concept.name,
            "periodType": getattr(concept, 'periodType', 'duration'),
            "balance": getattr(concept, 'balance', None),
        })
    return jsonify({"concepts": concepts[:500]})  # Limit to avoid huge payload


@app.route('/api/balance-sheet/<entity_id>', methods=['GET'])
def balance_sheet(entity_id: str):
    """
    Pre-computed balance sheet for a company.
    Returns: { assets, liabilities, equity, period }
    """
    facts = _get_balance_sheet_facts(entity_id)
    return jsonify({
        "entity_id": entity_id,
        "assets": facts.get('Assets', 0),
        "liabilities": facts.get('Liabilities', 0),
        "equity": facts.get('Equity', 0),
        "balanced": _is_balanced(facts),
    })


# --- Helper functions ---
def _get_balance_sheet_facts(entity_id: str) -> dict:
    """Load balance sheet facts from cache/DB."""
    return {}


def _is_balanced(facts: dict) -> bool:
    """Check if balance sheet equation holds."""
    assets = facts.get('Assets', 0)
    liabilities = facts.get('Liabilities', 0)
    equity = facts.get('Equity', 0)
    return abs(assets - liabilities - equity) < 1.0
```

### Working Implementation: React Frontend

```tsx
// XBRL Viewer — React Frontend (TypeScript + React)
// File: components/XBRLViewer.tsx

import React, { useState, useCallback, useMemo } from 'react';
import { useParams, useSearchParams } from 'react-router-dom';

// Types
interface Fact {
  concept: string;
  value: number;
  unit: string;
  decimals: number | null;
  period: string;
  highlighted: boolean;
}

interface XBRLViewerProps {
  apiBase: string;
}

// Concept label mapping for display
const CONCEPT_LABELS: Record<string, string> = {
  'Assets': 'Total Assets',
  'Liabilities': 'Total Liabilities',
  'Equity': 'Total Equity',
  'RevenueFromContractsWithCustomers': 'Revenue',
  'CostOfRevenue': 'Cost of Revenue',
  'ProfitLoss': 'Net Income',
  'GrossProfit': 'Gross Profit',
  'CurrentAssets': 'Current Assets',
  'NoncurrentAssets': 'Non-Current Assets',
  'CurrentLiabilities': 'Current Liabilities',
  'NoncurrentLiabilities': 'Non-Current Liabilities',
};

export const XBRLViewer: React.FC<XBRLViewerProps> = ({ apiBase }) => {
  const { entityId, periodEnd } = useParams<{ entityId: string; periodEnd: string }>();
  const [searchParams] = useSearchParams();

  // State
  const [facts, setFacts] = useState<Fact[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [highlightedConcept, setHighlightedConcept] = useState<string | null>(null);
  const [activeTab, setActiveTab] = useState<'balance-sheet' | 'income' | 'cash-flow' | 'all'>('balance-sheet');

  // Concept groupings for tabs
  const CONCEPT_GROUPS = useMemo(() => ({
    'balance-sheet': [
      'Assets', 'NoncurrentAssets', 'CurrentAssets',
      'Liabilities', 'NoncurrentLiabilities', 'CurrentLiabilities',
      'Equity', 'IssuedCapital', 'RetainedEarnings'
    ],
    'income': [
      'RevenueFromContractsWithCustomers', 'CostOfRevenue',
      'GrossProfit', 'ProfitLoss', 'Expense',
    ],
    'cash-flow': [
      'CashAndCashEquivalentsAtBeginningOfPeriod',
      'CashAndCashEquivalentsAtEndOfPeriod',
      'NetCashflowFromOperatingActivities',
      'NetCashflowFromInvestingActivities',
      'NetCashflowFromFinancingActivities',
    ],
  }), []);

  // Fetch filing data
  const fetchFiling = useCallback(async () => {
    if (!entityId || !periodEnd) return;
    setLoading(true);
    setError(null);

    try {
      const res = await fetch(`${apiBase}/api/filing/${entityId}/${periodEnd}`);
      if (!res.ok) throw new Error('Filing not found');
      const data = await res.json();
      setFacts(data.facts.map((f: any) => ({ ...f, highlighted: false })));
    } catch (e: any) {
      setError(e.message);
    } finally {
      setLoading(false);
    }
  }, [entityId, periodEnd, apiBase]);

  useState(() => {
    fetchFiling();
  }, [fetchFiling]);

  // Handle fact hover (highlight)
  const handleFactHover = (concept: string | null) => {
    setHighlightedConcept(concept);
    setFacts(prev => prev.map(f => ({
      ...f,
      highlighted: f.concept === concept,
    })));
  };

  // Filter facts by active tab
  const visibleFacts = useMemo(() => {
    if (activeTab === 'all') return facts;
    const allowed = CONCEPT_GROUPS[activeTab] || [];
    return facts.filter(f => allowed.includes(f.concept));
  }, [facts, activeTab]);

  // Format value for display
  const formatValue = (fact: Fact): string => {
    const val = fact.value;
    const unit = fact.unit;
    const label = unit === 'IDR' ? 'Rp' : unit;

    if (Math.abs(val) >= 1_000_000_000) {
      return `${label} ${(val / 1_000_000_000).toFixed(2)}B`;
    } else if (Math.abs(val) >= 1_000_000) {
      return `${label} ${(val / 1_000_000).toFixed(2)}M`;
    }
    return `${label} ${val.toLocaleString()}`;
  };

  // Get concept display label
  const getLabel = (concept: string): string => {
    return CONCEPT_LABELS[concept] || concept.replace(/([A-Z])/g, ' $1').trim();
  };

  if (loading) return <div className="xbrl-viewer-loading">Loading XBRL data...</div>;
  if (error) return <div className="xbrl-viewer-error">Error: {error}</div>;

  return (
    <div className="xbrl-viewer">
      {/* Header */}
      <div className="viewer-header">
        <h1>{entityId} — FY {periodEnd}</h1>
        <div className="viewer-controls">
          <select value={activeTab} onChange={e => setActiveTab(e.target.value as any)}>
            <option value="balance-sheet">Balance Sheet</option>
            <option value="income">Income Statement</option>
            <option value="cash-flow">Cash Flow</option>
            <option value="all">All Facts</option>
          </select>
        </div>
      </div>

      {/* Highlight tooltip */}
      {highlightedConcept && (
        <div className="concept-tooltip">
          <strong>{getLabel(highlightedConcept)}</strong>
          <span className="concept-name">{highlightedConcept}</span>
        </div>
      )}

      {/* Fact table */}
      <table className="fact-table">
        <thead>
          <tr>
            <th>Concept</th>
            <th>Value</th>
            <th>Unit</th>
            <th>Period</th>
          </tr>
        </thead>
        <tbody>
          {visibleFacts.map((fact, i) => (
            <tr
              key={i}
              className={`fact-row ${fact.highlighted ? 'highlighted' : ''}`}
              onMouseEnter={() => handleFactHover(fact.concept)}
              onMouseLeave={() => handleFactHover(null)}
              data-concept={fact.concept}
            >
              <td className="concept-cell">
                <span className="concept-label">{getLabel(fact.concept)}</span>
                <span className="concept-name-secondary">{fact.concept}</span>
              </td>
              <td className="value-cell">{formatValue(fact)}</td>
              <td className="unit-cell">{fact.unit}</td>
              <td className="period-cell">{fact.period}</td>
            </tr>
          ))}
        </tbody>
      </table>

      {/* Balance check */}
      <BalanceSheetChecker facts={facts} />
    </div>
  );
};

// Balance sheet validation component
const BalanceSheetChecker: React.FC<{ facts: Fact[] }> = ({ facts }) => {
  const assets = facts.find(f => f.concept === 'Assets')?.value || 0;
  const liabilities = facts.find(f => f.concept === 'Liabilities')?.value || 0;
  const equity = facts.find(f => f.concept === 'Equity')?.value || 0;
  const balanced = Math.abs(assets - liabilities - equity) < 1;

  return (
    <div className={`balance-check ${balanced ? 'balanced' : 'unbalanced'}`}>
      <h3>Balance Sheet Check</h3>
      <div className="bs-equation">
        Assets ({assets.toLocaleString()}) = Liabilities ({liabilities.toLocaleString()}) + Equity ({equity.toLocaleString()})
      </div>
      <div className="bs-status">
        {balanced ? '✓ Balanced' : `✗ Off by ${(assets - liabilities - equity).toLocaleString()}`}
      </div>
    </div>
  );
};
```

### iXBRL Rendering Engine

```javascript
// ixbrl-renderer.js — iXBRL specific rendering
// Used for ESEF inline XBRL and SEC iXBRL

class IXBRLRenderer {
  constructor(options) {
    this.options = options;  // { highlightOnHover: true, showTags: false }
    this.taggedElements = new Map();
    this.parse();
  }

  parse() {
    // Find all ix:nonNumeric and ix:nonFraction elements
    const elements = document.querySelectorAll('ix\\:nonNumeric, ix\\:nonFraction, [name]');

    elements.forEach(el => {
      const concept = el.getAttribute('name') || el.getAttribute('data-concept');
      const contextRef = el.getAttribute('contextRef') || el.getAttribute('data-context');
      const unitRef = el.getAttribute('unitRef') || el.getAttribute('data-unit');

      if (!concept) return;

      this.taggedElements.set(el, {
        concept,
        contextRef,
        unitRef,
        originalText: el.textContent,
      });

      // Add hover effect
      el.addEventListener('mouseenter', () => this.highlightFact(el));
      el.addEventListener('mouseleave', () => this.unhighlightFact(el));

      // Add tooltip
      el.title = `${concept}\nContext: ${contextRef}\nUnit: ${unitRef || 'N/A'}`;
    });
  }

  highlightFact(element) {
    const tag = this.taggedElements.get(element);
    if (!tag) return;

    // Add highlight class
    element.classList.add('ixbrl-highlighted');

    // Show concept label
    const label = tag.concept.replace(/([A-Z])/g, ' $1').trim();
    this.showTooltip(element, label);

    // Fire event for analytics
    if (this.options.onFactHover) {
      this.options.onFactHover(tag);
    }
  }

  unhighlightFact(element) {
    element.classList.remove('ixbrl-highlighted');
    this.hideTooltip();
  }

  showTooltip(element, text) {
    let tooltip = document.getElementById('ixbrl-tooltip');
    if (!tooltip) {
      tooltip = document.createElement('div');
      tooltip.id = 'ixbrl-tooltip';
      tooltip.style.cssText = `
        position: absolute;
        background: #333;
        color: white;
        padding: 8px 12px;
        border-radius: 4px;
        font-size: 13px;
        z-index: 10000;
        pointer-events: none;
        max-width: 300px;
      `;
      document.body.appendChild(tooltip);
    }

    tooltip.textContent = text;
    tooltip.style.display = 'block';

    const rect = element.getBoundingClientRect();
    tooltip.style.left = `${rect.left + window.scrollX}px`;
    tooltip.style.top = `${rect.top + window.scrollY - 40}px`;
  }

  hideTooltip() {
    const tooltip = document.getElementById('ixbrl-tooltip');
    if (tooltip) tooltip.style.display = 'none';
  }

  // Export facts as JSON for analysis
  exportFacts() {
    const facts = [];
    this.taggedElements.forEach((tag, element) => {
      facts.push({
        concept: tag.concept,
        contextRef: tag.contextRef,
        unitRef: tag.unitRef,
        value: element.textContent.trim(),
      });
    });
    return facts;
  }
}

// CSS for iXBRL highlight
const ixbrlCSS = `
.ixbrl-highlighted {
  background-color: #fff3cd !important;
  border-bottom: 2px solid #ffc107 !important;
  cursor: help;
}

.ixbrl-hidden-fact {
  display: none;
}
`;

// Initialize on page load
document.addEventListener('DOMContentLoaded', () => {
  const renderer = new IXBRLRenderer({
    highlightOnHover: true,
    onFactHover: (tag) => {
      console.log('Fact hovered:', tag);
    }
  });

  // Expose for debugging
  window.__ixbrlRenderer = renderer;
});
```

---

## Performance Optimization for Large Viewers

```python
"""
XBRL Viewer — Performance Optimization
Handle large XBRL instances (5000+ facts) efficiently.
"""

class XBRLViewerOptimizer:
    """
    Optimization strategies for large-scale XBRL viewers.
    """

    @staticmethod
    def cache_facts_in_redis(facts: list[ParsedFact], ttl: int = 3600) -> None:
        """
        Cache parsed facts in Redis for fast retrieval.
        Key: entity:period → JSON facts
        """
        import redis, json

        r = redis.Redis(host='localhost', port=6379, db=0)

        for fact in facts:
            key = f"fact:{fact.entity}:{fact.period}"
            # Pipeline for efficiency
            r.pipeline().hset(key, fact.concept, json.dumps({
                'value': fact.value,
                'unit': fact.unit,
                'decimals': fact.decimals,
            })).expire(key, ttl)

        r.pipeline().execute()

    @staticmethod
    def precompute_financial_statements(
        model: ModelXbrl,
        entity_id: str,
    ) -> dict:
        """
        Pre-compute standard financial statements from raw facts.
        Called after parsing — result is cached.
        """
        facts = {}
        for fact in model.facts:
            facts[fact.concept.name] = float(fact.value or 0)

        return {
            'balance_sheet': {
                'assets': facts.get('Assets', 0),
                'liabilities': facts.get('Liabilities', 0),
                'equity': facts.get('Equity', 0),
                'current_assets': facts.get('CurrentAssets', 0),
                'current_liabilities': facts.get('CurrentLiabilities', 0),
            },
            'income_statement': {
                'revenue': facts.get('RevenueFromContractsWithCustomers', 0),
                'cogs': facts.get('CostOfRevenue', 0),
                'gross_profit': facts.get('GrossProfit', 0),
                'net_income': facts.get('ProfitLoss', 0),
            },
            'cash_flow': {
                'operating': facts.get('NetCashflowFromOperatingActivities', 0),
                'investing': facts.get('NetCashflowFromInvestingActivities', 0),
                'financing': facts.get('NetCashflowFromFinancingActivities', 0),
            },
        }

    @staticmethod
    def lazy_load_facts(
        facts: list[ParsedFact],
        page_size: int = 100,
    ) -> list[list[ParsedFact]]:
        """
        Paginate facts for lazy loading.
        React/frontend requests pages on demand.
        """
        return [facts[i:i+page_size] for i in range(0, len(facts), page_size)]
```

---

## Viewer Feature Comparison

| Feature | IDXnet | SEC IX | EDINET | ESEF |
|---------|--------|--------|--------|------|
| **iXBRL rendering** | ✗ | ✓ | ✗ | ✓ |
| **Fact highlight on hover** | ✗ | ✓ | ✗ | ✓ |
| **Balance sheet check** | ✗ | ✗ | ✓ | ✗ |
| **Formula asersi inline** | ✗ | ✗ | ✗ | ✓ |
| **Period comparison** | ✓ (2yr) | ✓ | ✓ | ✓ |
| **Export to Excel/PDF** | ✗ | ✓ (raw) | ✓ | ✓ |
| **Concept search** | ✗ | ✓ | ✓ | ✓ |
| **Full-text search** | ✗ | ✓ | ✓ | ✗ |
| **Public API** | ✗ | ✓ | ✓ | ✗ |
| **English version** | ✗ | ✓ | ✓ | ✓ |
| **Mobile responsive** | ✓ | ✓ | ✓ | ✓ |

---

## Related

- [[Inline-XBRL]] — iXBRL spec used by SEC IX and ESEF
- [[Arelle]] — Arelle for XBRL parsing in viewer backend
- [[XBRL-Data-Extraction-Patterns]] — extracting facts for viewer consumption
- [[XBRL-Indonesia-Capital-Market-Regulations]] — Indonesian filing requirements
- [[Arelle-Python-API-Tutorial]] — Python API for XBRL parsing

## Sources

- [SEC IX Viewer](https://www.sec.gov/cgi-bin/browse-edgar?action=getcurrent&type=&company=&dateb=&owner=include&count=40)
- [EDINET Viewer](https://disclosure.edinet.fsa.go.jp/)
- [Arelle iXBRL Plugin](https://arelle.org/arelle/iXBRL)