---
title: XBRL Table Linkbase — Multidimensional Financial Tables
date: 2026-04-12
tags: [xbrl, table-linkbase, development, taxonomy, ifrs, dimensions, development]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-Taxonomy-Authoring]], [[XBRL-Dimensions]], [[Arelle]], [[Formula-Asersi-XBRL]]
---

# XBRL Table Linkbase — Multidimensional Financial Tables

**Summary:** Table Linkbase 1.0 adalah spesifikasi XBRL yang memungkinkan definisi multidimensional financial tables secara declarative — rows, columns, axes, dan cells didefinisikan dalam XML taxonomy. ESEF dan SEC filings menggunakan Table Linkbase untuk menghasilkan standardized disclosure tables. Memahami Table Linkbase adalah advanced skill untuk taxonomy authors.

---

## Table Linkbase Architecture

### Concept Overview

```
Table Linkbase Purpose:
│
├── Problem: Financial reports are inherently multidimensional
│   ├── Dimensions: Geography, Segment, Product, Time
│   ├── Hierarchies: Calculation parent → children
│   └── Axes: Rows vs Columns vs Layers
│
├── Solution: Declarative table definition in XML
│   ├── Define table structure without data
│   ├── Table = axes + coordinates → tagged cells
│   └── Human-readable formula language
│
└── Use Cases:
    ├── IFRS Disclosure Tables (IFRS Taxonomy)
    ├── SEC 10-K/10-Q Financial Statements
    ├── ESRS Sustainability Tables
    └── IDX CALK Tables
```

### Core Concepts

```
Table Linkbase Elements:
│
├── xbrldt:table
│   ├── Defines one table structure
│   ├── References hypercubes from Definition Linkbase
│   └── Contains: header, body, footer definitions
│
├── xbrldt:axis
│   ├── rowAxis, columnAxis, companionAxis, secondaryAxis
│   ├── References concept, dimension, or tag
│   └── Contains: aspectBreakdown, coveredArea
│
├── xbrldt:breakdown
│   ├── Defines which aspects (dimensions) apply
│   ├── explicitDimension or typedDimension
│   └── taggedCoordinates vs data
│
└── xbrldt:cell
    ├── Coordinates define intersection
    ├── taggedCoordinates links to XBRL instance fact
    └── displayCoordinates links to table render
```

---

## Table Linkbase XML Structure

### Basic Table Definition

```xml
<?xml version="1.0" encoding="UTF-8"?>
<link:linkbase xmlns:link="http://www.xbrl.org/2003/linkbase"
               xmlns:xlink="http://www.w3.org/1999/xlink"
               xmlns:xbrldt="http://xbrl.org/2006/xbrldi/dimtable"
               xmlns:xbrli="http://www.xbrl.org/2003/instance"
               xmlns:idx="http://www.idx.co.id/taxonomy/2020-04-01"
               xmlns:iso4217="http://www.xbrl.org/2003/iso4217">

  <!-- Define table: Balance Sheet by Segment -->
  <xbrldt:table
    xlink:type="locator"
    xlink:href="idx-concepts-2020.xsd#idx_BalanceSheetTable"
    xlink:label="table_bs_segment"
    id="bs_segment_table">

    <!-- Table metadata -->
    <xbrldt:tableStyle>
      <xbrldt:title xml:lang="en">Balance Sheet by Segment</xbrldt:title>
      <xbrldt:title xml:lang="id">Neraca per Segmen</xbrldt:title>
    </xbrldt:tableStyle>

    <!-- Row Axis: Assets hierarchy -->
    <xbrldt:rowAxis>
      <xbrldt:axisOrder>1</xbrldt:axisOrder>
      <xbrldt:breakdown>
        <xbrldt:breakdownTree>
          <xbrldt:dimensionTarget axis="row" closed="true">
            <xbrldt:dimension>idx:SegmentAxis</xbrldt:dimension>
          </xbrldt:dimensionTarget>
        </xbrldt:breakdownTree>
      </xbrldt:breakdown>
    </xbrldt:rowAxis>

    <!-- Column Axis: Time Periods -->
    <xbrldt:columnAxis>
      <xbrldt:axisOrder>1</xbrldt:axisOrder>
      <xbrldt:breakdown>
        <xbrldt:breakdownTree>
          <xbrldt:periodTarget axis="column" static="false">
            <xbrldt:periodAlternatives>
              <xbrldt:periodStartEnd>
                <xbrldt:startDate replace="true">2024-01-01</xbrldt:startDate>
                <xbrldt:endDate replace="true">2024-12-31</xbrldt:endDate>
              </xbrldt:periodStartEnd>
            </xbrldt:periodAlternatives>
          </xbrldt:periodTarget>
        </xbrldt:breakdownTree>
      </xbrldt:breakdown>
    </xbrldt:columnAxis>

  </xbrldt:table>

</link:linkbase>
```

### Advanced Table: IFRS-Style Disclosure Table

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- IFRS-style 3-axis table: Revenue by Product × Geography × Year -->
<link:linkbase xmlns:link="http://www.xbrl.org/2003/linkbase"
               xmlns:xlink="http://www.w3.org/1999/xlink"
               xmlns:xbrldt="http://xbrl.org/2006/xbrldi/dimtable"
               xmlns:xbrldi="http://xbrl.org/2006/xbrldi"
               xmlns:xbrli="http://www.xbrl.org/2003/instance"
               xmlns:ifrs="http://xbrl.ifrs.org/taxonomy/ifrs-full">

  <!-- Revenue Disclosure Table -->
  <xbrldt:table id="ifrs_revenue_disclosure"
                xlink:type="resource"
                xlink:label="table_revenue"
                xbrldt:useglobal="true">

    <xbrldt:tableStyle>
      <xbrldt:title xml:lang="en">Revenue Disaggregation</xbrldt:title>
      <xbrldt:title xml:lang="id">Disagregasi Pendapatan</xbrldt:title>
      <xbrldt:title xml:lang="id" role="documentation">
        Breakdown of revenue by product, geography, and contract type
      </xbrldt:title>
    </xbrldt:tableStyle>

    <!-- Primary Axis: Product Categories -->
    <xbrldt:rowAxis>
      <xbrldt:axisOrder>1</xbrldt:axisOrder>
      <xbrldt:breakdown>
        <xbrldt:breakdownTree>
          <!-- Concept hierarchy (revenue breakdown) -->
          <xbrldt:conceptTarget axis="row" closed="true" tag="true">
            <xbrldt:taggedCoordinates>
              <xbrldt:concept>
                <xbrldt:qname>ifrs:Revenue</xbrldt:qname>
              </xbrldt:concept>
            </xbrldt:taggedCoordinates>
          </xbrldt:conceptTarget>

          <!-- Children from calculation linkbase -->
          <xbrldt:conceptTarget axis="row" tag="true">
            <xbrldt:breakdownTree>
              <xbrldt:conceptRelationship>
                <xbrldt:relationshipTarget>
                  <xbrldt:arcrole>http://www.xbrl.org/2003/arcrole/concept-calculation</xbrldt:arcrole>
                  <xbrldt:weight>1.0</xbrldt:weight>
                </xbrldt:relationshipTarget>
              </xbrldt:conceptRelationship>
            </xbrldt:breakdownTree>
          </xbrldt:conceptTarget>
        </xbrldt:breakdownTree>
      </xbrldt:breakdown>
    </xbrldt:rowAxis>

    <!-- Column Axis: Geographic Segments -->
    <xbrldt:columnAxis>
      <xbrldt:axisOrder>1</xbrldt:axisOrder>
      <xbrldt:breakdown>
        <xbrldt:breakdownTree>
          <xbrldt:dimensionTarget axis="column" closed="true" tag="true">
            <xbrldt:dimension>ifrs:GeographicalSegmentsAxis</xbrldt:dimension>
            <xbrldt:taggedCoordinates>
              <xbrldt:explicitMember>
                <xbrldt:dimension>ifrs:GeographicalSegmentsAxis</xbrldt:dimension>
                <xbrldt:member>ifrs:AsiaPacificMember</xbrldt:member>
              </xbrldt:explicitMember>
            </xbrldt:taggedCoordinates>
          </xbrldt:dimensionTarget>
        </xbrldt:breakdownTree>
      </xbrldt:breakdown>
    </xbrldt:columnAxis>

    <!-- Companion Axis: Secondary dimension (optional) -->
    <xbrldt:companionAxis>
      <xbrldt:axisOrder>2</xbrldt:axisOrder>
      <xbrldt:breakdown>
        <xbrldt:breakdownTree>
          <xbrldt:dimensionTarget axis="companion" closed="true">
            <xbrldt:dimension>ifrs:ContractTypeAxis</xbrldt:dimension>
          </xbrldt:dimensionTarget>
        </xbrldt:breakdownTree>
      </xbrldt:breakdown>
    </xbrldt:companionAxis>

    <!-- Static Header: Year labels -->
    <xbrldt:header>
      <xbrldt:headerCells>
        <xbrldt:cell>
          <xbrldt:label xml:lang="en">Year ended December 31</xbrldt:label>
          <xbrldt:colSpan>3</xbrldt:colSpan>
        </xbrldt:cell>
      </xbrldt:headerCells>
    </xbrldt:header>

  </xbrldt:table>

</link:linkbase>
```

---

## Arelle Table Linkbase Support

### Parsing Table Structures

```python
from arelle import ModelXbrl
from arelle.ModelDpmObject import ModelTable
from arelle.ModelInstanceObject import ModelUnit

def parse_table_linkbase(taxonomy_path: str) -> list[dict]:
    """
    Parse all tables defined in taxonomy's Table Linkbase.
    Extract table structure: axes, breakdowns, tagged coordinates.
    """
    model = ModelXbrl.load(taxonomy_path)

    tables = []

    for obj in model.objects:
        if isinstance(obj, ModelTable):
            table_info = {
                'id': obj.id,
                'label': getattr(obj, 'label', None),
                'axes': parse_table_axes(obj),
                'concepts_tagged': parse_tagged_concepts(obj),
                'dimensions': parse_axis_dimensions(obj),
            }
            tables.append(table_info)

    model.close()
    return tables


def parse_table_axes(table_obj) -> list[dict]:
    """Extract axis definitions from table."""
    axes = []

    # Table axes: row, column, companion, secondary
    axis_types = [
        ('rowAxis', 'row'),
        ('columnAxis', 'column'),
        ('companionAxis', 'companion'),
        ('secondaryAxis', 'secondary'),
    ]

    for attr_name, axis_type in axis_types:
        axis_obj = getattr(table_obj, attr_name, None)
        if not axis_obj:
            continue

        axis_info = {
            'type': axis_type,
            'order': getattr(axis_obj, 'axisOrder', 1),
            'breakdowns': parse_breakdowns(axis_obj),
        }
        axes.append(axis_info)

    return axes


def parse_breakdowns(axis_obj) -> list[dict]:
    """Parse breakdown tree from axis."""
    breakdowns = []

    for breakdown in getattr(axis_obj, 'breakdowns', []) or []:
        bd_info = {
            'tree': parse_breakdown_tree(breakdown),
        }
        breakdowns.append(bd_info)

    return breakdowns


def parse_breakdown_tree(breakdown) -> list[dict]:
    """Parse breakdown tree recursively."""
    nodes = []

    for node in getattr(breakdown, 'breakdownTree', []) or []:
        node_info = {
            'type': node.__class__.__name__,
            'concept': getattr(node, 'concept', None),
            'dimension': getattr(node, 'dimension', None),
            'member': getattr(node, 'member', None),
            'closed': getattr(node, 'closed', False),
            'tag': getattr(node, 'tag', False),
        }

        # Recurse into nested tree
        if hasattr(node, 'breakdownTree'):
            node_info['children'] = parse_breakdown_tree(node)

        nodes.append(node_info)

    return nodes


def render_table_as_text(table_info: dict) -> str:
    """
    Render table structure as readable text.
    Useful for debugging table definitions.
    """
    lines = [
        f"Table: {table_info['id']}",
        f"Label: {table_info['label']}",
        "",
    ]

    for axis in table_info['axes']:
        lines.append(f"  {axis['type'].upper()} AXIS (order={axis['order']}):")
        for bd in axis['breakdowns']:
            lines.append(f"    Breakdown:")
            for node in bd.get('tree', []):
                lines.append(f"      - {node['type']}: {node.get('concept') or node.get('dimension')}")

    return '\n'.join(lines)
```

### Generating Table Linkbase with Arelle

```python
from arelle import ModelXbrl
from arelle.ModelDpmObject import ModelTable, ModelTableBreakdown, ModelTableBreakdownTree
from lxml import etree

def create_simple_table_linkbase(
    output_path: str,
    table_id: str,
    title: str,
    row_concepts: list[str],
    dimension_axis: str = None,
):
    """
    Create a simple Table Linkbase for a list of concepts.
    Useful for generating basic disclosure tables from concept lists.
    """

    ns = {
        'link': 'http://www.xbrl.org/2003/linkbase',
        'xlink': 'http://www.w3.org/1999/xlink',
        'xbrldt': 'http://xbrl.org/2006/xbrldi/dimtable',
        'xbrli': 'http://www.xbrl.org/2003/instance',
        'idx': 'http://www.idx.co.id/taxonomy/2020-04-01',
    }

    root = etree.Element(f"{{{ns['link']}}}linkbase", nsmap=ns)

    # Table definition
    table_elem = etree.SubElement(root, f"{{{ns['xbrldt']}}}table")
    table_elem.set(f"{{{ns['xlink']}}}type", "resource")
    table_elem.set(f"{{{ns['xlink']}}}label", f"table_{table_id}")
    table_elem.set('id', table_id)

    # Title
    title_elem = etree.SubElement(table_elem, f"{{{ns['xbrldt']}}}title")
    title_elem.set(f"{{{ns['xml']}}}lang", "en")
    title_elem.text = title

    # Row axis
    row_axis = etree.SubElement(table_elem, f"{{{ns['xbrldt']}}}rowAxis")
    order_elem = etree.SubElement(row_axis, f"{{{ns['xbrldt']}}}axisOrder")
    order_elem.text = "1"

    # Breakdown for row concepts
    breakdown = etree.SubElement(row_axis, f"{{{ns['xbrldt']}}}breakdown")
    tree = etree.SubElement(breakdown, f"{{{ns['xbrldt']}}}breakdownTree")

    for concept_name in row_concepts:
        concept_target = etree.SubElement(tree, f"{{{ns['xbrldt']}}}conceptTarget")
        concept_target.set(f"{{{ns['xlink']}}}type", "resource")
        concept_target.set(f"{{{ns['xbrldt']}}}axis", "row")
        concept_target.set(f"{{{ns['xbrldt']}}}tag", "true")

        # Tagged coordinates
        tagged_coords = etree.SubElement(concept_target, f"{{{ns['xbrldt']}}}taggedCoordinates")
        concept_elem = etree.SubElement(tagged_coords, f"{{{ns['xbrldt']}}}concept")
        qname_elem = etree.SubElement(concept_elem, f"{{{ns['xbrldt']}}}qname")
        qname_elem.text = concept_name

    # Column axis (time period)
    col_axis = etree.SubElement(table_elem, f"{{{ns['xbrldt']}}}columnAxis")
    col_order = etree.SubElement(col_axis, f"{{{ns['xbrldt']}}}axisOrder")
    col_order.text = "1"

    # Period breakdown
    col_breakdown = etree.SubElement(col_axis, f"{{{ns['xbrldt']}}}breakdown")
    col_tree = etree.SubElement(col_breakdown, f"{{{ns['xbrldt']}}}breakdownTree")
    period_target = etree.SubElement(col_tree, f"{{{ns['xbrldt']}}}periodTarget")
    period_target.set(f"{{{ns['xbrldt']}}}axis", "column")
    period_target.set(f"{{{ns['xbrldt']}}}static", "false")

    # Write to file
    xml_str = etree.tostring(root, pretty_print=True, encoding='UTF-8', xml_declaration=True)
    with open(output_path, 'wb') as f:
        f.write(xml_str)

    return output_path


# Example: create balance sheet table
create_simple_table_linkbase(
    output_path='idx-table-neraca.xml',
    table_id='neraca_segmen',
    title='Balance Sheet by Segment (Neraca per Segmen)',
    row_concepts=[
        'idx:Assets',
        'idx:CurrentAssets',
        'idx:CashAndCashEquivalents',
        'idx:TradeAndOtherReceivables',
        'idx:NonCurrentAssets',
        'idx:PropertyPlantAndEquipment',
        'idx:Liabilities',
        'idx:Equity',
    ],
)
```

---

## IFRS Taxonomy Table Examples

### IFRS Balance Sheet Table

```
IFRS Taxonomy Balance Sheet Table Structure:
│
├── Table Definition
│   ├── Rows: from IFRS calculation linkbase
│   │   ├── Assets (summation)
│   │   ├── Current Assets (summation)
│   │   │   ├── Cash and cash equivalents
│   │   │   ├── Trade receivables
│   │   │   └── Inventories
│   │   └── Non-current Assets
│   │
│   └── Columns: instant periods
│       ├── As of end of current year
│       └── As of end of prior year
│
└── Tagged Cells
    ├── Each cell = specific fact with context
    ├── Context = entity + instant period
    └── Value = numeric amount
```

### Table Linkbase vs Traditional Linkbase

| Aspect | Calculation Linkbase | Table Linkbase |
|--------|---------------------|----------------|
| **Purpose** | Arithmetic relationships | Display/table structure |
| **Output** | Validation (sum check) | Rendered table |
| **Axes** | Parent-child only | Multi-dimensional |
| **Coordinates** | Implicit (concept) | Explicit (concept + dimensions) |
| **Static** | Dynamic (computed) | Static (declared) |
| **Use in ESEF** | Optional | Required for financial statements |
| **Use in IDX** | Calculation asersi | CALK tables |

---

## Table Linkbase in ESEF

ESEF mandates Table Linkbase for primary financial statements:

```
ESEF Table Linkbase Requirements:
│
├── Primary Financial Statements
│   ├── Balance Sheet (Statement of Financial Position)
│   ├── Income Statement (Statement of Profit or Loss)
│   ├── Statement of Comprehensive Income
│   ├── Cash Flow Statement
│   └── Statement of Changes in Equity
│
└── Table Requirements
    ├── Must use Table Linkbase 1.0
    ├── Rows derived from calculation linkbase
    ├── Columns = time periods (current + prior)
    ├── Each cell tagged with ix:nonFraction
    └── Tagged coordinates must match instance facts
```

---

## Related

- [[XBRL-Taxonomy-Authoring]] — Creating linkbases (including table)
- [[Arelle]] — Table Linkbase parsing support
- [[ESEF]] — ESEF Table Linkbase requirements
- [[Formula-Asersi-XBRL]] — Formula assertions on table data
- [[XBRL-Data-Quality-Issues]] — Table-related quality issues

## Sources

- [XBRL Table Linkbase 1.0 Spec](https://www.xbrl.org/specification/table-linkbase/rec-2014-01-21/)
- [IFRS Taxonomy Tables](https://www.ifrs.org/)
- [ESEF Filing Rules](https://www.esma.europa.eu/)
