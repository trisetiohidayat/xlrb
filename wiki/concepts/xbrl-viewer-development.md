---
title: XBRL Viewer Development — Architecture, Rendering, UX Patterns
date: 2026-04-12
tags: [xbrl, viewer, frontend, javascript, development, ui, ixbrl, rendering]
sources: [xbrl-international-web, sec-xbrl-web]
links: [[XBRL]], [[Inline-XBRL]], [[Arelle]], [[SEC-XBRL]], [[EDINET]], [[ESEF]], [XBRL-IDXnet-Submission]]
---

# XBRL Viewer Development — Architecture, Rendering, UX Patterns

**Summary:** XBRL viewer adalah frontend application yang merender XBRL instance documents menjadi human-readable view — menampilkan facts, context, hierarchy, dan metadata filing. IDX XBRL Viewer, SEC IX Viewer, dan EDINET XBRL Viewer adalah tiga reference implementations. Membuat custom viewer memerlukan understanding architecture rendering dan trade-offs antara plain XBRL vs iXBRL rendering.

---

## Viewer Architecture

### Core Components

```
XBRL Viewer Architecture
│
├── Parser Layer
│   ├── XBRL XML Parser         → Extract instance document structure
│   ├── Taxonomy Loader        → Load DTS concepts, labels, relationships
│   └── Formula Results Loader → Load assertion results if available
│
├── State Management
│   ├── Current Entity/Company     → CIK or entity identifier
│   ├── Selected Period/Year       → Instant or duration context
│   ├── Active Taxonomy           → Which taxonomy version loaded
│   ├── Hidden/Filtered Elements   → User toggles
│   └── Highlight Mode            → Differences, formulas, errors
│
├── Rendering Engine
│   ├── HTML Table Builder         → Financial statement tables
│   ├── Document Structure View    → Navigation tree
│   ├── Inline XBRL Renderer       → For ESEF/SEC filings
│   └── Chart Generator           → Optional: bar/line charts
│
└── UI Shell
    ├── Company/Ticker Selector    → Search and switch
    ├── Period Selector           → Year/quarter dropdown
    ├── Document Tree             → Hierarchy navigation
    ├── Filter Controls           → Show/hide dimensions
    └── Export Options            → PDF, Excel, XBRL download
```

### Plain XBRL vs iXBRL Rendering

```
Plain XBRL (.xml) — must convert to HTML:
  XBRL XML → Parse → Build HTML Table → Render
  Challenge: layout decisions (rows/columns) must be made by viewer

iXBRL (.htm) — already has HTML:
  iXBRL HTML → Parse ix: elements → Preserve layout → Enhance
  Advantage: human-readable layout already defined by filer
  Challenge: must extract ix: facts and link to taxonomy
```

---

## IDX XBRL Viewer — Technical Deep Dive

### Architecture

IDX XBRL Viewer (idx.co.id/xbrl) adalah reference viewer untuk Indonesia:

```
IDX XBRL Viewer
├── Input: XBRL instance (.xml) + Taxonomy (.zip)
├── Rendering: Server-side HTML generation
│   ├── Context resolution         → Map context to period labels
│   ├── Unit resolution           → Display as formatted numbers
│   ├── Concept label lookup      → Get human-readable labels
│   ├── Calculation hierarchy     → Build table rows from calc linkbase
│   └── Dimensional grouping       → Group facts by segment/dimension
└── Output: HTML table in iframe
```

### IDX Viewer URL Pattern

```
# IDX XBRL Viewer — direct access pattern
https://idx.co.id/xbrl/view/{taxonomy-version}/{entry-point}/{company-code}/{period}

Example: BBCA 2024 annual report
https://idx.co.id/xbrl/view/2020-04-01/gi/BB-CA/2024-12-31

Or via search:
https://idx.co.id/xbrl/ — main viewer page with search
```

### Key Features Implemented

| Feature | Implementation | IDX Viewer |
|---------|----------------|-----------|
| Concept labels | Label linkbase lookup (en/id) | ✅ Yes |
| Period display | Context period → readable date | ✅ Yes |
| Number formatting | Unit (IDR millions) + decimals | ✅ Yes |
| Calculation hierarchy | Calc linkbase → table rows | ✅ Yes |
| Dimensional grouping | Definition linkbase → segments | ✅ Yes |
| Document tree | Navigation sidebar | ✅ Yes |
| Print/PDF | Browser print or server PDF | ❌ No |
| Raw XML download | Original XBRL instance | ✅ Yes |
| Taxonomy info | DTS metadata display | ✅ Yes |

---

## SEC IX Viewer — Reference Implementation

SEC IX Viewer (sec.gov/ixviewer) adalah viewer paling mature untuk US filings:

### Architecture

```
SEC IX Viewer (JavaScript + Python backend)
│
├── Backend (Python/Arelle)
│   ├── XBRL to JSON Converter  → Arelle processes filing
│   ├── Calculation Builder     → Resolves calc linkbase → JSON structure
│   ├── Document Map Builder    → Creates outline/toc
│   └── Highlights Processor    → Computes diff/highlight data
│
├── Frontend (Dojo Toolkit)
│   ├── Document Outline View   → Tree navigation (Dijit Tree)
│   ├── XBRL Table Renderer     → Fact tables with dimensions
│   ├── Highlight Engine        → Inline XBRL highlight overlay
│   ├── Search Facility        → Text search within document
│   └── Tag Mapping View        → Shows HTML ↔ XBRL tag mapping
└── Data Layer (JSON)
    ├── facts.json              → All tagged facts
    ├── footnotes.json          → Footnote facts
    ├── calculations.json       → Calculation hierarchy
    ├── labels.json             → Concept labels
    └── notes.json              → Document sections
```

### IX Viewer JSON Data Format

```json
// ixviewer facts.json structure
{
  "facts": {
    "us-gaap:Revenues": {
      "description": "Revenues",
      "restated": false,
      "values": [
        {
          "end": "2024-09-28",
          "start": "2023-10-01",
          "instant": null,
          "val": 391035000000,
          "accn": "0000320193-24-000106",
          "fy": 2024,
          "fp": "FY",
          "form": "10-K",
          "filed": "2024-10-31",
          "frame": "CY2024",
          "dim": {}
        }
      ]
    }
  },
  "labels": {
    "us-gaap:Revenues": "Revenues"
  },
  "calculations": {
    "us-gaap:NetIncomeLoss": [
      {"source": "us-gaap:Revenues", "weight": 1.0},
      {"source": "us-gaap:CostOfRevenue", "weight": -1.0}
    ]
  }
}
```

### Highlight/Diff Engine

IX Viewer supports highlighting changes between filings:

```javascript
// IX Viewer highlight types
const HIGHLIGHT_TYPES = {
  NONE: 'none',
  INCREASE: 'increase',      // green: value up
  DECREASE: 'decrease',       // red: value down
  NEW: 'new',                 // blue: new fact this period
  REMOVED: 'removed',        // gray: was in prior, gone now
  ERROR: 'error',            // red background: formula error
  FOOTNOTE: 'footnote',       // yellow: footnote attached
};

// Calculate highlights between two filings
function computeHighlights(currentFacts, priorFacts) {
  const highlights = {};

  for (const concept in currentFacts) {
    const curr = currentFacts[concept]?.values?.[0]?.val;
    const prev = priorFacts[concept]?.values?.[0]?.val;

    if (curr !== undefined && prev !== undefined) {
      if (curr > prev) highlights[concept] = 'increase';
      else if (curr < prev) highlights[concept] = 'decrease';
    }
  }

  return highlights;
}
```

---

## EDINET XBRL Viewer — Japan Reference

EDINET XBRL Viewer (info.edinet.go.jp) renders J-GAAP filings:

```
EDINET XBRL Viewer Features:
├── Financial Statement Navigation
│   ├── Balance Sheet          → Assets, Liabilities, Equity
│   ├── Income Statement      → Revenue → Net Income
│   ├── Cash Flow Statement  → Operating/Investing/Financing
│   └── Changes in Equity    → Statement of changes
│
├── Period Comparison         → Compare current vs prior year
├── Document List           → All documents in filing
├── Taxonomies             → J-GAAP vs IFRS switch
└── Export                 → XBRL download, PDF option
```

---

## Building a Custom XBRL Viewer (Python/Flask)

### Architecture Design

```
Custom XBRL Viewer (Flask + Arelle)
├── Backend: Flask REST API
│   ├── POST /upload              → Receive XBRL + taxonomy
│   ├── GET /facts                → Query facts with filters
│   ├── GET /concepts             → Get taxonomy concepts
│   ├── GET /calculations         → Get calculation hierarchy
│   ├── GET /labels               → Get concept labels
│   └── GET /render/{type}        → Render as HTML/JSON
│
├── Processing: Arelle (server-side)
│   ├── ModelXbrl.load()         → Parse instance + taxonomy
│   ├── model.facts               → Access all facts
│   ├── model.concepts             → Access taxonomy concepts
│   ├── model.relationshipSet()   → Access linkbases
│   └── model.label()             → Get concept labels
│
└── Frontend: React/Vue SPA
    ├── Company selector           → Search
    ├── Period selector          → Year/quarter
    ├── Document tree            → Navigation
    ├── XBRL table view          → Main display
    └── Export panel             → Download options
```

### Flask Backend

```python
from flask import Flask, request, jsonify, send_file
from arelle import ModelXbrl
from arelle.ModelInstanceObject import ModelUnit
import tempfile
import zipfile
from pathlib import Path

app = Flask(__name__)

# Store loaded XBRL models per session
models_cache = {}

@app.route('/api/upload', methods=['POST'])
def upload_xbrl():
    """
    Upload XBRL instance + taxonomy.
    Returns session_id for subsequent queries.
    """
    instance = request.files['instance']
    taxonomy = request.files.get('taxonomy')

    session_id = request.form.get('session_id', 'default')

    # Load into Arelle
    with tempfile.TemporaryDirectory() as tmpdir:
        instance_path = Path(tmpdir) / 'instance.xml'
        instance.save(instance_path)

        taxonomy_args = [str(instance_path)]
        if taxonomy:
            taxonomy_path = Path(tmpdir) / 'taxonomy.zip'
            taxonomy.save(taxonomy_path)
            taxonomy_args.append(str(taxonomy_path))

        model = ModelXbrl.load(*taxonomy_args)

        # Cache the model
        if session_id in models_cache:
            models_cache[session_id].close()
        models_cache[session_id] = model

    return jsonify({
        'session_id': session_id,
        'facts_count': len(list(model.facts)),
        'concepts_count': len(model.concepts),
        'entity': get_entity_id(model),
        'filing_date': get_filing_date(model),
    })

@app.route('/api/facts', methods=['GET'])
def get_facts():
    """Query facts with optional filters."""
    session_id = request.args.get('session_id', 'default')
    concept_filter = request.args.get('concept')
    period_filter = request.args.get('period')
    dimension_filter = request.args.get('dimension')

    model = models_cache.get(session_id)
    if not model:
        return jsonify({'error': 'Session not found'}), 404

    facts = []
    for fact in model.facts:
        if concept_filter and fact.concept.name != concept_filter:
            continue

        # Apply period filter
        if period_filter and str(fact.context.period) != period_filter:
            continue

        facts.append({
            'id': fact.id,
            'concept': fact.concept.name,
            'value': fact.value,
            'unit': str(fact.unit) if fact.unit else None,
            'decimals': fact.decimals,
            'context': fact.contextID,
            'period': str(fact.context.period) if fact.context else None,
            'label': fact.concept.label() if fact.concept else None,
        })

    return jsonify({'facts': facts, 'count': len(facts)})

@app.route('/api/calculations', methods=['GET'])
def get_calculations():
    """Get calculation hierarchy as tree."""
    session_id = request.args.get('session_id', 'default')
    model = models_cache.get(session_id)
    if not model:
        return jsonify({'error': 'Session not found'}), 404

    calc_rels = model.relationshipSet(
        'http://www.xbrl.org/2003/arcrole/concept-calculation'
    )

    tree = {}
    for rel in calc_rels or []:
        parent = rel.source.name if rel.source else None
        child = rel.target.name if rel.target else None
        weight = getattr(rel, 'weight', 1.0)

        if parent:
            if parent not in tree:
                tree[parent] = {'children': [], 'parent_of': []}
            if child:
                tree[parent]['children'].append({
                    'concept': child,
                    'weight': float(weight),
                    'label': get_concept_label(model, child),
                })
                if child not in tree:
                    tree[child] = {'children': [], 'parent_of': [parent]}
                else:
                    tree[child]['parent_of'].append(parent)

    return jsonify({'calculations': tree})

@app.route('/api/render/balance-sheet', methods=['GET'])
def render_balance_sheet():
    """Render balance sheet as HTML table."""
    session_id = request.args.get('session_id', 'default')
    model = models_cache.get(session_id)
    if not model:
        return jsonify({'error': 'Session not found'}), 404

    html = render_financial_statement(model, [
        'idx:Assets', 'idx:CurrentAssets', 'idx:NonCurrentAssets',
        'idx:Liabilities', 'idx:CurrentLiabilities', 'idx:NonCurrentLiabilities',
        'idx:Equity', 'idx:IssuedCapital', 'idx:RetainedEarnings',
    ], title="Balance Sheet (Neraca)")

    return html, 200, {'Content-Type': 'text/html'}

def render_financial_statement(model, concept_list, title="Statement"):
    """Build HTML table for given concepts."""
    html = f'<table class="xbrl-statement"><thead><tr><th>{title}</th></tr></thead><tbody>'

    for concept_name in concept_list:
        label = get_concept_label(model, concept_name)
        facts = list(model.factsByQname.get(concept_name, []))

        if facts:
            fact = facts[0]  # Use first matching fact
            value = format_value(fact.value, fact.decimals)
            html += f'<tr><td class="label">{label}</td><td class="value">{value}</td></tr>'
        else:
            html += f'<tr class="empty"><td class="label">{label}</td><td class="value">—</td></tr>'

    html += '</tbody></table>'
    return html

def get_entity_id(model):
    for fact in model.facts:
        if fact.concept and fact.concept.name.endswith('EntityCentralIndexKey'):
            return fact.value
    return None

def get_filing_date(model):
    for fact in model.facts:
        if fact.concept and fact.concept.name.endswith('DocumentType'):
            return str(fact.context.period) if fact.context else None
    return None

def get_concept_label(model, concept_name):
    concept = model.concepts.get(concept_name)
    if concept:
        return concept.label()
    return concept_name

def format_value(value, decimals=None):
    if value is None:
        return '—'
    try:
        num = float(value)
        if decimals:
            fmt = f"{{:,.{abs(int(decimals))}f}}"
        else:
            fmt = "{:,.0f}"
        return fmt.format(num)
    except (ValueError, TypeError):
        return str(value)

@app.teardown_appcontext
def cleanup_models(exception=None):
    """Close models on app context teardown."""
    pass  # Keep models alive for session
```

### React Frontend — XBRL Table Component

```tsx
// React component for rendering XBRL financial statement
import { useState, useEffect } from 'react';

interface XBRLFact {
  concept: string;
  value: string;
  label: string;
  period: string;
  unit: string;
}

interface StatementTableProps {
  sessionId: string;
  conceptList: string[];
  title: string;
}

export function StatementTable({ sessionId, conceptList, title }: StatementTableProps) {
  const [facts, setFacts] = useState<XBRLFact[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [hiddenConcepts, setHiddenConcepts] = useState<Set<string>>(new Set());

  useEffect(() => {
    fetch(`/api/facts?session_id=${sessionId}`)
      .then(r => r.json())
      .then(data => {
        setFacts(data.facts || []);
        setLoading(false);
      })
      .catch(err => {
        setError(err.message);
        setLoading(false);
      });
  }, [sessionId]);

  const toggleConcept = (concept: string) => {
    setHiddenConcepts(prev => {
      const next = new Set(prev);
      if (next.has(concept)) next.delete(concept);
      else next.add(concept);
      return next;
    });
  };

  if (loading) return <div className="xbrl-loading">Loading XBRL data...</div>;
  if (error) return <div className="xbrl-error">Error: {error}</div>;

  return (
    <div className="xbrl-statement">
      <h2 className="statement-title">{title}</h2>
      <table className="xbrl-table">
        <thead>
          <tr>
            <th>Concept</th>
            <th>Value</th>
            <th>Period</th>
            <th>Unit</th>
            <th>Toggle</th>
          </tr>
        </thead>
        <tbody>
          {conceptList.map(concept => {
            const fact = facts.find(f => f.concept === concept);
            const isHidden = hiddenConcepts.has(concept);

            return (
              <tr key={concept} className={isHidden ? 'row-hidden' : ''}>
                <td className="concept-label">{fact?.label || concept}</td>
                <td className="concept-value">
                  {fact?.value ? formatNumber(fact.value) : <span className="na">—</span>}
                </td>
                <td className="period">{fact?.period || '—'}</td>
                <td className="unit">{fact?.unit || '—'}</td>
                <td>
                  <button onClick={() => toggleConcept(concept)}>
                    {isHidden ? 'Show' : 'Hide'}
                  </button>
                </td>
              </tr>
            );
          })}
        </tbody>
      </table>
    </div>
  );
}

function formatNumber(value: string): string {
  try {
    const num = parseFloat(value);
    if (Math.abs(num) >= 1_000_000_000) {
      return (num / 1_000_000_000).toFixed(2) + 'B';
    } else if (Math.abs(num) >= 1_000_000) {
      return (num / 1_000_000).toFixed(2) + 'M';
    } else if (Math.abs(num) >= 1_000) {
      return (num / 1_000).toFixed(2) + 'K';
    }
    return num.toFixed(2);
  } catch {
    return value;
  }
}
```

---

## iXBRL Viewer (ESEF/SEC Filings)

For ESEF and SEC filings using Inline XBRL, rendering approach differs:

```javascript
// iXBRL Viewer: extract ix: elements from HTML
class IXBRLViewer {
  constructor(htmlContent: string) {
    this.doc = new DOMParser().parseFromString(htmlContent, 'text/html');
    this.ns = {
      ix: 'http://www.xbrl.org/2008/inlineXBRL',
      html: 'http://www.w3.org/1999/xhtml',
      xbrli: 'http://www.xbrl.org/2003/instance',
    };
  }

  extractFacts() {
    const facts = [];
    const elements = this.doc.querySelectorAll('ix:*');

    elements.forEach(el => {
      const localName = el.localName;
      const concept = el.getAttribute('name');
      const contextRef = el.getAttribute('contextRef');
      const unitRef = el.getAttribute('unitRef');
      const value = el.textContent.trim();
      const decimals = el.getAttribute('decimals');

      if (localName === 'nonFraction') {
        facts.push({
          type: 'numeric',
          concept,
          contextRef,
          unitRef,
          value: parseFloat(value.replace(/,/g, '')),
          decimals,
          format: el.getAttribute('format'),
          scale: el.getAttribute('scale'),
        });
      } else if (localName === 'nonNumeric') {
        facts.push({
          type: 'text',
          concept,
          contextRef,
          value,
          escape: el.getAttribute('escape') === 'true',
        });
      }
    });

    return facts;
  }

  renderWithHighlights(highlights: Record<string, string>) {
    const facts = this.extractFacts();

    for (const fact of facts) {
      const highlight = highlights[fact.concept];
      if (highlight && highlight !== 'none') {
        // Apply CSS class for highlight
        const el = this.doc.querySelector(`[name="${fact.concept}"]`);
        if (el) {
          el.classList.add(`ixf-highlight-${highlight}`);
        }
      }
    }

    return this.doc.documentElement.outerHTML;
  }
}
```

---

## Related

- [[Arelle]] — Backend XBRL processing engine for viewer
- [[Inline-XBRL]] — iXBRL spec used in SEC/ESEF viewers
- [[SEC-XBRL]] — SEC IX Viewer reference
- [[EDINET]] — Japan EDINET Viewer reference
- [[Indonesia-Stock-Exchange-IDX]] — IDX XBRL Viewer
- [[XBRL-IDXnet-Submission]] — Viewer used after submission

## Sources

- [SEC IX Viewer](https://www.sec.gov/ixviewer/)
- [SEC EDGAR API](https://www.sec.gov/developer)
- [EDINET XBRL Viewer](https://info.edinet.go.jp)
- [IDX XBRL Viewer](https://idx.co.id/xbrl)
