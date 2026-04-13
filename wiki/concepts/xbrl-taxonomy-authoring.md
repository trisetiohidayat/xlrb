---
title: XBRL Taxonomy Authoring — Creating Custom Extension Taxonomies
date: 2026-04-12
tags: [xbrl, taxonomy, authoring, extension, development, schema, linkbase]
sources: [idx-taxonomy-2020, xbrl-international-web]
links: [[XBRL]], [[Indonesia-Stock-Exchange-IDX]], [[XBRL-Taxonomy-Versioning], [Formula-Asersi-XBRL], [Arelle-Python-API-Tutorial]]
---

# XBRL Taxonomy Authoring — Creating Custom Extension Taxonomies

**Summary:** Taxonomy authoring adalah proses membuat atau extend XBRL taxonomy untuk use case spesifik — baik extension taxonomy untuk company-specific disclosures, maupun full taxonomy untuk new regulatory regimes. Core skills: XSD schema authoring, linkbase XML creation, dan namespace management.

---

## Taxonomy Architecture

```
XBRL TAXONOMY PACKAGE
│
├── Entry Point Schema (.xsd)
│   └── Defines: concepts, types, substitution groups
│
├── Linkbases (.xml)
│   ├── Calculation Linkbase  (.xml)  → arithmetic relationships
│   ├── Definition Linkbase   (.xml)  → concept definitions, dimensions
│   ├── Label Linkbase       (.xml)  → human-readable labels
│   ├── Presentation Linkbase(.xml)  → display hierarchy
│   ├── Reference Linkbase   (.xml)  → authoritative references
│   └── Formula Linkbase    (.xml)  → assertion rules
│
└── References
    └── Points to base taxonomy (e.g., IFRS, US GAAP)
```

---

## XSD Schema: Defining Concepts

### Minimal Entry Point Schema

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           xmlns="http://www.example.com/xbrl/pt-test/2024-04-01"
           xmlns:xbrli="http://www.xbrl.org/2003/instance"
           xmlns:link="http://www.xbrl.org/2003/linkbase"
           xmlns:xlink="http://www.w3.org/1999/xlink"
           targetNamespace="http://www.example.com/xbrl/pt-test/2024-04-01"
           elementFormDefault="qualified"
           attributeFormDefault="unqualified">

  <!-- Import standard types -->
  <xs:import namespace="http://www.xbrl.org/2003/instance"
             schemaLocation="http://www.xbrl.org/2003/xbrl-instance-2003-12-31.xsd"/>

  <!-- === CONCEPTS === -->

  <!-- Monetary Item (balance sheet) -->
  <xs:element name="Revenue"
              id="example_Revenue"
              type="xbrli:monetaryItemType"
              substitutionGroup="xbrli:item"
              abstract="false"
              nillable="true">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">Revenue</link:label>
        <link:label xml:lang="id">Pendapatan</link:label>
        <link:roleRef xlink:type="simple"
          xlink:href="http://www.xbrl.org/2003/role/label"
          use="optional"/>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

  <!-- String Item (text disclosure) -->
  <xs:element name="RevenueExplanation"
              id="example_RevenueExplanation"
              type="xbrli:stringItemType"
              substitutionGroup="xbrli:item"
              abstract="false"
              nillable="true">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">Revenue Explanation</link:label>
        <link:label xml:lang="id">Penjelasan Pendapatan</link:label>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

  <!-- Shares Item (for EPS calculation) -->
  <xs:element name="WeightedAverageSharesOutstanding"
              id="example_WeightedAverageSharesOutstanding"
              type="xbrli:sharesItemType"
              substitutionGroup="xbrli:item"
              abstract="false"
              nillable="true">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">Weighted Average Shares Outstanding</link:label>
        <link:label xml:lang="id">Rata-rata Tertimbang Saham Beredar</link:label>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

</xs:schema>
```

### Concept Type Hierarchy

```
Abstract concept (container)
  │
  ├── Monetary items    → xbrli:monetaryItemType
  │   (currency values, IDR amounts)
  │
  ├── Shares items     → xbrli:sharesItemType
  │   (share counts)
  │
  ├── String items     → xbrli:stringItemType
  │   (text disclosures)
  │
  ├── Date items       → xbrli:dateItemType
  │   (dates)
  │
  ├── Boolean items    → xbrli:booleanItemType
  │   (true/false)
  │
  └── Decimal items   → xbrli:decimalItemType
      (numeric ratios)
```

### Period Types

```xml
<!-- Instant (balance sheet) — value at a point in time -->
<xs:element name="Assets"
            id="example_Assets"
            type="xbrli:monetaryItemType"
            substitutionGroup="xbrli:item"
            xbrli:periodType="instant"/>

<!-- Duration (income statement) — value over a period -->
<xs:element name="Revenue"
            id="example_Revenue"
            type="xbrli:monetaryItemType"
            substitutionGroup="xbrli:item"
            xbrli:periodType="duration"/>

<!-- Both (can appear in both contexts) -->
<xs:element name="ComprehensiveIncome"
            id="example_ComprehensiveIncome"
            type="xbrli:monetaryItemType"
            substitutionGroup="xbrli:item"
            xbrli:periodType="duration"/>
```

### Balance Types

```xml
<!-- Credit balance (equity, revenue) -->
<xs:element name="Revenue"
            id="example_Revenue"
            type="xbrli:monetaryItemType"
            substitutionGroup="xbrli:item"
            xbrli:balance="credit"/>

<!-- Debit balance (assets, expenses) -->
<xs:element name="Assets"
            id="example_Assets"
            type="xbrli:monetaryItemType"
            substitutionGroup="xbrli:item"
            xbrli:balance="debit"/>
```

---

## Linkbase Authoring

### Label Linkbase

```xml
<?xml version="1.0" encoding="UTF-8"?>
<link:linkbase xmlns:link="http://www.xbrl.org/2003/linkbase"
               xmlns:xlink="http://www.w3.org/1999/xlink"
               xmlns:xml="http://www.w3.org/XML/1998/namespace"
               xmlns="http://www.example.com/xbrl/pt-test/2024-04-01">

  <!-- English labels -->
  <link:labelLink xlink:type="extended"
    xlink:role="http://www.xbrl.org/2003/role/label">

    <link:loc xlink:type="locator"
      xlink:href="example-schema.xsd#example_Revenue"
      xlink:label="revenue"/>
    <link:label xlink:type="resource"
      xlink:label="lbl_revenue_en"
      xml:lang="en"
      link:role="http://www.xbrl.org/2003/role/label">
      Revenue
    </link:label>
    <link:labelArc xlink:type="arc"
      xlink:from="revenue"
      xlink:to="lbl_revenue_en"
      link:arcrole="http://www.xbrl.org/2003/arcrole/concept-label"/>

  </link:labelLink>

  <!-- Indonesian labels -->
  <link:labelLink xlink:type="extended"
    xlink:role="http://www.xbrl.org/2003/role/label">

    <link:loc xlink:type="locator"
      xlink:href="example-schema.xsd#example_Revenue"
      xlink:label="revenue"/>
    <link:label xlink:type="resource"
      xlink:label="lbl_revenue_id"
      xml:lang="id"
      link:role="http://www.xbrl.org/2003/role/label">
      Pendapatan
    </link:label>
    <link:labelArc xlink:type="arc"
      xlink:from="revenue"
      xlink:to="lbl_revenue_id"
      link:arcrole="http://www.xbrl.org/2003/arcrole/concept-label"/>

  </link:labelLink>

  <!-- Standard label roles -->
  <!--
    http://www.xbrl.org/2003/role/label            → standard label
    http://www.xbrl.org/2003/role/documentation     → documentation
    http://www.xbrl.org/2003/role/totalLabel         → total label
    http://www.xbrl.org/2003/role/periodStartLabel   → start period label
    http://www.xbrl.org/2003/role/periodEndLabel     → end period label
  -->

</link:linkbase>
```

### Calculation Linkbase

Defines arithmetic relationships:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<link:linkbase xmlns:link="http://www.xbrl.org/2003/linkbase"
               xmlns:xlink="http://www.w3.org/1999/xlink"
               xmlns:xbrli="http://www.xbrl.org/2003/instance">

  <link:calculationLink xlink:type="extended"
    xlink:role="http://www.xbrl.org/2003/role/link">

    <!-- Revenue hierarchy -->
    <!-- Total Revenue = Product Revenue + Service Revenue -->
    <link:loc xlink:type="locator"
      xlink:href="example-schema.xsd#example_TotalRevenue"
      xlink:label="total_revenue"/>
    <link:loc xlink:type="locator"
      xlink:href="example-schema.xsd#example_ProductRevenue"
      xlink:label="product_revenue"/>
    <link:loc xlink:type="locator"
      xlink:href="example-schema.xsd#example_ServiceRevenue"
      xlink:label="service_revenue"/>

    <!-- Product + Service = Total -->
    <link:calculationArc xlink:type="arc"
      xlink:from="total_revenue"
      xlink:to="product_revenue"
      link:arcrole="http://www.xbrl.org/2003/arcrole/summation-item"
      link:order="1"
      xbrli:weight="1"/>

    <link:calculationArc xlink:type="arc"
      xlink:from="total_revenue"
      xlink:to="service_revenue"
      link:arcrole="http://www.xbrl.org/2003/arcrole/summation-item"
      link:order="2"
      xbrli:weight="1"/>

  </link:calculationLink>
</link:linkbase>
```

### Definition Linkbase (Dimensions)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<link:linkbase xmlns:link="http://www.xbrl.org/2003/linkbase"
               xmlns:xlink="http://www.w3.org/1999/xlink"
               xmlns:xbrldi="http://xbrl.org/2006/xbrldi">

  <!-- Define dimension: Segment -->
  <link:definitionLink xlink:type="extended">

    <!-- Domain (all possible values) -->
    <link:loc xlink:type="locator"
      xlink:href="example-schema.xsd#example_SegmentAxis"
      xlink:label="seg_axis"/>
    <link:loc xlink:type="locator"
      xlink:href="example-schema.xsd#example_SegmentBanking"
      xlink:label="seg_banking"/>

    <!-- Domain-member relationship -->
    <link:definitionArc xlink:type="arc"
      xlink:from="seg_axis"
      xlink:to="seg_banking"
      link:arcrole="http://xbrl.org/2006/xbrldi/dimension-domain"
      link:order="1"/>

  </link:definitionLink>

  <!-- Hybrcubes (which tables use this dimension) -->
  <link:definitionLink xlink:type="extended">
    <link:loc xlink:type="locator"
      xlink:href="example-schema.xsd#example_SegmentTable"
      xlink:label="hc_revenue"/>
    <link:loc xlink:type="locator"
      xlink:href="example-schema.xsd#example_SegmentAxis"
      xlink:label="seg_axis"/>

    <link:definitionArc xlink:type="arc"
      xlink:from="hc_revenue"
      xlink:to="seg_axis"
      link:arcrole="http://xbrl.org/2006/xbrldi/hypercubeDimension">
    </link:definitionArc>

  </link:definitionLink>
</link:linkbase>
```

---

## Extension Taxonomy Pattern

### Extend IDX Taxonomy

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- pt-test-extension.xsd -->
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           xmlns="http://www.pttest.co.id/xbrl/extension/2024"
           xmlns:xbrli="http://www.xbrl.org/2003/instance"
           xmlns:link="http://www.xbrl.org/2003/linkbase"
           xmlns:xlink="http://www.w3.org/1999/xlink"
           targetNamespace="http://www.pttest.co.id/xbrl/extension/2024">

  <!-- Import base IDX taxonomy -->
  <xs:import namespace="http://www.idx.co.id/taxonomy/2020-04-01"
             schemaLocation="idx-2020-04-01.xsd"/>

  <!-- Custom concept: company-specific KPI -->
  <xs:element name="CustomOperatingMargin"
              id="pt_CustomOperatingMargin"
              type="xbrli:percentItemType"
              substitutionGroup="xbrli:item"
              xbrli:periodType="duration"
              xbrli:balance="debit"
              xbrli:abstract="false"
              xbrli:nillable="true">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">Custom Operating Margin (PT Test)</link:label>
        <link:label xml:lang="id">Marjin Operasional Kustom (PT Test)</link:label>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

</xs:schema>
```

### Entry Point XML

```xml
<!-- entry-point-GI-2024.xml -->
<tx:package xmlns:tx="http://xbrl.org/2013/package"
            xmlns="http://www.pttest.co.id/xbrl/extension/2024"
            xmlns:alt="http://www.idx.co.id/taxonomy/2020-04-01"
            version="2024-04-01">

  <!-- Reference to base IDX taxonomy -->
  <tx:import href="idx-taxonomy-2020.zip"
            path="idx-2020-04-01.xsd"
            targetNamespace="http://www.idx.co.id/taxonomy/2020-04-01"/>

  <!-- Custom extension schema -->
  <tx:module href="pt-test-extension.xsd"
             namespace="http://www.pttest.co.id/xbrl/extension/2024"/>

</tx:package>
```

---

## Arelle Taxonomy Inspection

```python
from arelle import ModelXbrl

def inspect_taxonomy(taxonomy_path):
    """Inspect taxonomy structure."""
    model = ModelXbrl.load(taxonomy_path)

    concepts = []
    for concept in model.concepts.values():
        if concept.name:
            concepts.append({
                'id': concept.id,
                'name': concept.name,
                'type': str(concept.type),
                'periodType': concept.periodType,
                'balance': getattr(concept, 'balance', None),
                'abstract': concept.isAbstract,
                'label': concept.label(),
            })

    # List linkbases
    linkbases = list(model.linkbases)
    print(f"Linkbases found: {len(linkbases)}")
    for lb in linkbases:
        print(f"  {lb.role}: {lb.targetFile}")

    # List relationships
    from arelle.ModelRelationshipSet import ModelRelationshipSet
    calc_relset = ModelRelationshipSet(model, 'http://www.xbrl.org/2003/arcrole/concept-calculation')
    print(f"Calculation arcs: {len(list(calc_relset))}")

    model.close()
    return concepts
```

---

## Related

- [[XBRL-Taxonomy-Versioning]] — Taxonomy updates and migration
- [[Formula-Asersi-XBRL]] — Formula assertions in taxonomy
- [[Arelle-Python-API-Tutorial]] — Taxonomy parsing
- [[XBRL-Pipeline-End-to-End]] — Taxonomy in the pipeline

## Sources

- [XBRL Schema Spec](https://www.xbrl.org/specification/concepts/rec-2003-12-31/)
- [Linkbase Spec](https://www.xbrl.org/specification/linkbase/rec-2012-01-25/)
- [XBRL Dimensions Spec](https://www.xbrl.org/specification/dimensions/rec-2012-01-25/)
