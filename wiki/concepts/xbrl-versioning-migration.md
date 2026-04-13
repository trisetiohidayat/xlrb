---
title: XBRL Versioning & Migration — Taxonomy Changes, Versioning Reports, and Filing Upgrades
date: 2026-04-12
tags: [xbrl, versioning, taxonomy, migration, changes, development, update, upgrade]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-Taxonomy-Authoring]], [[XBRL-Taxonomy-Versioning], [XBRL-Taxonomy-Authoring], [Arelle], [Indonesia-Stock-Exchange-IDX]]
---

# XBRL Versioning & Migration — Taxonomy Changes, Versioning Reports, and Filing Upgrades

**Summary:** XBRL taxonomy versioning adalah mekanisme resmi untuk tracked changes antar taxonomy versions. Ketika taxonomy berubah (PSAK update, new IFRS standards), companies harus upgrade filings dan adapt mapping tables. Indonesia Taxonomy berkembang dari 2014 ke 2020; Global taxonomies undergo annual updates (SEC US GAAP, IFRS Foundation, J-GAAP). Arelle menyediakan versioning plugin untuk compare taxonomy versions dan generate versioning reports.

---

## What is XBRL Versioning?

XBRL Versioning adalah standar yang memungkinkan taxonomy authors mendokumentasikan perubahan antar versi secara formal:

```
VERSIONING PURPOSE:
│
├── 1. Track changes in standard taxonomies
│   └── What concepts were added/removed/modified?
│
├── 2. Help filing agents adapt
│   └── What needs to change in instance documents?
│
├── 3. Audit trail for regulators
│   └── When did which concept change and why?
│
├── 4. Automated migration assistance
│   └── Which old concept maps to which new concept?
│
└── 5. Deprecation warnings
    └── When will old concepts be removed?
```

### Versioning Report Structure

A versioning report (VR) adalah XML document yang describes differences between two taxonomy versions:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xbrl versioning="http://www.xbrl.org/2011/versioning-report"
      xmlns:ver="http://www.xbrl.org/2011/versioning-report"
      xmlns:link="http://www.w3.org/1999/xlink"
      xmlns:xsd="http://www.w3.org/2001/XMLSchema">

  <!-- Source and target taxonomy identification -->
  <ver:source>
    <link:schemaRef href="taxonomy-v1.xsd"/>
    <ver:taxonomyDescription>IDX Taxonomy 2014</ver:taxonomyDescription>
  </ver:source>

  <ver:target>
    <link:schemaRef href="taxonomy-v2.xsd"/>
    <ver:taxonomyDescription>IDX Taxonomy 2020</ver:taxonomyDescription>
  </ver:target>

  <!-- Concept-level changes -->
  <ver:conceptsDeltas>
    <ver:conceptAdditions>
      <ver:concept qname="idx:NewConcept2020" type="xbrli:monetaryItemType"/>
    </ver:conceptAdditions>

    <ver:conceptDeletions>
      <ver:concept qname="idx:DeprecatedConcept2014"/>
    </ver:conceptDeletions>

    <ver:conceptModifications>
      <ver:conceptModification
        sourceQname="idx:OldLabel"
        targetQname="idx:NewLabel"
        modificationType="renamed"
        modifiedProperties="label"/>
    </ver:conceptModifications>
  </ver:conceptsDeltas>

  <!-- Relationship changes -->
  <ver:relationshipsDeltas>
    <ver:relationshipAdditions arcrole="http://www.xbrl.org/2003/arcrole/parent">
      <link:presentationLink role="http://www.idx.co.id/role/Neraca">
        <link:presentationArc
          order="10"
          targetQname="idx:NewAssetItem"
          sourceQname="idx:CurrentAssets"/>
      </link:presentationLink>
    </ver:relationshipAdditions>
  </ver:relationshipsDeltas>

</xbrl>
```

---

## Global Taxonomy Versioning Cycles

### SEC US GAAP Taxonomy (Annual)

```
US GAAP TAXONOMY VERSIONING:
│
├── Release Schedule: October each year
│   └── October 2023, October 2024, etc.
│
├── Version Naming: us-gaap-YYYYMMDD
│   └── us-gaap-20241031 (for FY2024 filings)
│
├── Change Types:
│   ├── New industry modules
│   ├── SEC rule-driven additions
│   ├── IFRS convergence updates
│   ├── DEI (Document & Entity Information) updates
│   └── Concept label improvements
│
├── Deprecation Cycle: 2-year notice
│   └── Concepts deprecated with 2-year sunset period
│
└── Migration: Companies extend deprecated concepts
    └── Must file using new taxonomy for next fiscal year
```

### IFRS Taxonomy (Continuous)

```
IFRS TAXONOMY VERSIONING:
│
├── Release: Annual (January) + quarterly updates
│
├── Modules:
│   ├── IFRS full (comprehensive)
│   ├── IFRS core (common concepts)
│   ├── IFRS industry (sector-specific)
│   └── ESRS (Sustainability)
│
├── Change Policy:
│   └── Changes published with rationale document
│
└── ESEF Impact:
    └── All EU listed companies must use current version
```

### IDX Taxonomy (Irregular)

```
IDX TAXONOMY VERSIONING:
│
├── Versions Known:
│   ├── IDX Taxonomy 2014 (first version)
│   └── IDX Taxonomy 2020 (PSAK-IFRS convergence)
│
├── Gap: 6 years without update
│   └── Gap between 2014 and 2020
│
├── Current Status (2026):
│   └── No announced update schedule
│
└── Implication:
    └── Companies should monitor PSAK changes
       and prepare for future taxonomy updates
```

---

## Arelle Versioning Plugin

### Using Arelle to Compare Taxonomies

```bash
# Compare two taxonomy versions
arelleCmdLine \
  --compareVersions \
    source="idx-taxonomy-2014.zip" \
    target="idx-taxonomy-2020.zip" \
  --output versioning-report.xml

# Show only concept changes (additions/deletions)
arelleCmdLine \
  --compareVersions \
    source="idx-taxonomy-2014.zip" \
    target="idx-taxonomy-2020.zip" \
  --compareConcepts \
  --output concepts-diff.json

# Show only relationship changes
arelleCmdLine \
  --compareVersions \
    source="us-gaap-2023.zip" \
    target="us-gaap-2024.zip" \
  --compareRelationships \
  --output relationships-diff.xml
```

### Python API for Versioning

```python
from arelle import ModelXbrl
from arelle.Versioning import compareVersions

# Load both taxonomy versions
source_model = ModelXbrl.load("idx-taxonomy-2014.zip")
target_model = ModelXbrl.load("idx-taxonomy-2020.zip")

# Compare
diff_report = compareVersions(source_model, target_model)

# Analyze differences
concepts_added = []
concepts_removed = []
concepts_modified = []

for delta in diff_report.get('conceptDeltas', []):
    change_type = delta.get('type')
    source_qname = delta.get('sourceQname')
    target_qname = delta.get('targetQname')

    if change_type == 'addition':
        concepts_added.append({
            'qname': source_qname,
            'type': delta.get('conceptType'),
        })
    elif change_type == 'deletion':
        concepts_removed.append({'qname': source_qname})
    elif change_type == 'modification':
        concepts_modified.append({
            'from': source_qname,
            'to': target_qname,
            'properties': delta.get('modifiedProperties'),
        })

print(f"Added: {len(concepts_added)}")
print(f"Removed: {len(concepts_removed)}")
print(f"Modified: {len(concepts_modified)}")

source_model.close()
target_model.close()
```

---

## IDX Taxonomy Migration: 2014 → 2020

### What Changed in IDX Taxonomy 2020

```
IDX TAXONOMY CHANGES (2014 → 2020):
│
├── Architecture Changes:
│   ├── 8 entry points maintained
│   ├── 29 CALK accounts (new)
│   └── Formula asersi (new — 15+ sheets)
│
├── Concept Changes:
│   ├── PSAK-IFRS alignment
│   ├── New monetary types
│   ├── Refined balance types
│   └── Updated labels (bilingual EN/ID)
│
├── Linkbase Changes:
│   ├── Enhanced calculation links
│   ├── New formula linkbase (asersi)
│   ├── Updated label linkbase
│   └── New reference linkbase
│
└── Impact on Filings:
    ├── Existing 2014 filings remain valid
    ├── New filings must use 2020
    └── Account mapping tables updated
```

### Creating an IDX Migration Mapping

```python
"""
IDX 2014 → 2020 Account Mapping Generator
Helps companies migrate their XBRL filings from 2014 to 2020 taxonomy.
"""
from arelle import ModelXbrl
from collections import defaultdict

def generate_idx_mapping() -> dict:
    """
    Generate mapping between IDX 2014 and 2020 concepts.
    Returns dict: {old_concept: new_concept}
    """

    # Load both versions
    model_2014 = ModelXbrl.load("idx-taxonomy-2014.zip")
    model_2020 = ModelXbrl.load("idx-taxonomy-2020.zip")

    mapping = {}
    changed_concepts = []

    # 1. Find renamed concepts (same semantic meaning, different name)
    for name_2014, concept_2014 in model_2014.concepts.items():
        if not name_2014.startswith('idx:'):
            continue

        label_2014 = None
        if concept_2014.label:
            label_2014 = concept_2014.label

        # Search for matching concept in 2020
        # (by label or semantic equivalence)
        for name_2020, concept_2020 in model_2020.concepts.items():
            if not name_2020.startswith('idx:'):
                continue

            label_2020 = None
            if concept_2020.label:
                label_2020 = concept_2020.label

            if label_2014 and label_2020:
                if label_2014.lower().strip() == label_2020.lower().strip():
                    mapping[str(name_2014)] = str(name_2020)

    # 2. Find new concepts in 2020 (not in 2014)
    new_concepts_2020 = []
    for name_2020, concept_2020 in model_2020.concepts.items():
        if not name_2020.startswith('idx:'):
            continue
        if str(name_2020) not in [str(n) for n in model_2014.concepts]:
            new_concepts_2020.append(str(name_2020))

    # 3. Find deprecated concepts (in 2014, not in 2020)
    deprecated_2014 = []
    for name_2014, concept_2014 in model_2014.concepts.items():
        if not name_2014.startswith('idx:'):
            continue
        if str(name_2014) not in [str(n) for n in model_2020.concepts]:
            deprecated_2014.append(str(name_2014))

    model_2014.close()
    model_2020.close()

    return {
        'mapping': mapping,
        'new_concepts': new_concepts_2020,
        'deprecated_concepts': deprecated_2014,
        'total_mapped': len(mapping),
        'total_new': len(new_concepts_2020),
        'total_deprecated': len(deprecated_2014),
    }

# Usage
mapping = generate_idx_mapping()
print(f"Mapped concepts: {mapping['total_mapped']}")
print(f"New in 2020: {mapping['total_new']}")
print(f"Deprecated from 2014: {mapping['total_deprecated']}")
```

---

## Instance Document Migration

### Upgrading a 2014 Filing to 2020

```python
from arelle import ModelXbrl
from arelle.ModelDocument import Type
from pathlib import Path

def migrate_instance(
    old_instance: str,
    taxonomy_2014: str,
    taxonomy_2020: str,
    output_path: str
) -> dict:
    """
    Migrate an XBRL instance from 2014 taxonomy to 2020 taxonomy.
    Returns migration report with changes applied.
    """

    # Load instance with old taxonomy
    model = ModelXbrl.load(old_instance, taxonomy=taxonomy_2014)

    # Generate concept mapping
    mapping = generate_idx_mapping()

    migration_log = {
        'changes': [],
        'errors': [],
        'warnings': [],
    }

    # Create new instance
    new_model = ModelXbrl.new(
        schema=taxonomy_2020,
        version="2020-01-01",
    )

    # Migrate each fact
    for fact in model.facts:
        if not fact.concept:
            continue

        old_qname = str(fact.concept.qname)
        new_qname = mapping['mapping'].get(old_qname, old_qname)

        if new_qname != old_qname:
            migration_log['changes'].append({
                'from': old_qname,
                'to': new_qname,
                'context': fact.contextID,
            })

        # Check if concept exists in new taxonomy
        if new_qname not in new_model.concepts:
            migration_log['warnings'].append(
                f"Concept {new_qname} not found in 2020 taxonomy"
            )
            continue

        # Create new fact
        new_model.createFact(
            new_qname,
            contextID=fact.contextID,
            unitRef=fact.unitRef if hasattr(fact, 'unitRef') else None,
            value=fact.value,
            decimals=fact.decimals,
        )

    # Save migrated instance
    new_model.save(output_path)
    new_model.close()
    model.close()

    return migration_log

# Usage
report = migrate_instance(
    old_instance="TEST-2014.xbrl",
    taxonomy_2014="idx-taxonomy-2014.zip",
    taxonomy_2020="idx-taxonomy-2020.zip",
    output_path="TEST-2020.xbrl"
)
print(f"Changes applied: {len(report['changes'])}")
print(f"Warnings: {len(report['warnings'])}")
```

---

## Formula Linkbase Versioning

### Adapting Formula Asersi to New Taxonomy

When taxonomy changes, formula assertions may need updates:

```python
def migrate_formula_linkbase(
    old_formula_file: str,
    taxonomy_mapping: dict,
    output_path: str
) -> dict:
    """
    Migrate formula linkbase (.xfdl) to new taxonomy version.
    Updates concept references in XPath expressions.
    """

    from lxml import etree

    tree = etree.parse(old_formula_file)
    ns = {
        'link': 'http://www.xbrl.org/2003/linkbase',
        'var': 'http://xbrl.org/2006/variables',
        'cf': 'http://xbrl.org/2008/filter/concept',
        'p': 'http://xbrl.org/2008/filter/period',
        'xfi': 'http://www.xbrl.org/2008/function/instance',
        'xpath': 'http://www.w3.org/2002/08/xquery/features',
    }

    changes = []

    # Find all concept name references in XPath expressions
    for elem in tree.iter():
        if elem.text and 'idx:' in (elem.text or ''):
            for old_qname, new_qname in taxonomy_mapping['mapping'].items():
                if old_qname in (elem.text or ''):
                    old_text = elem.text
                    elem.text = elem.text.replace(old_qname, new_qname)
                    changes.append({
                        'element': elem.tag,
                        'from': old_qname,
                        'to': new_qname,
                    })

    # Save migrated file
    tree.write(output_path, xml_declaration=True, encoding='UTF-8')

    return {
        'total_changes': len(changes),
        'changes': changes,
    }

# Usage
changes = migrate_formula_linkbase(
    old_formula_file="formula-2014.xfdl",
    taxonomy_mapping=mapping,
    output_path="formula-2020.xfdl"
)
print(f"Formula references updated: {changes['total_changes']}")
```

---

## Practical Migration Checklist

```
XBRL TAXONOMY MIGRATION CHECKLIST
│
├── Phase 1: Assessment
│   ├── 1. Download new taxonomy version
│   ├── 2. Generate versioning report (Arelle --compareVersions)
│   ├── 3. Identify concept changes (added/removed/modified)
│   ├── 4. Identify label changes (renamed concepts)
│   └── 5. Identify relationship changes
│
├── Phase 2: Impact Analysis
│   ├── 1. Map old → new concepts (account mapping table)
│   ├── 2. Identify affected instance documents
│   ├── 3. Check formula assertions for affected concepts
│   ├── 4. Estimate effort per filing
│   └── 5. Identify filing deadlines (don't break compliance)
│
├── Phase 3: Migration
│   ├── 1. Update account mapper configuration (Odoo plugin)
│   ├── 2. Update formula linkbase references
│   ├── 3. Migrate test instance document
│   ├── 4. Validate migrated instance (Arelle)
│   ├── 5. Run formula asersi validation
│   └── 6. Verify balance sheet equation
│
├── Phase 4: Batch Migration
│   ├── 1. Migrate all historical instances
│   ├── 2. Batch validate (parallel with Arelle)
│   ├── 3. Generate migration report per company
│   └── 4. Archive old taxonomy files
│
└── Phase 5: Validation & Submission
    ├── 1. Submit using new taxonomy
    ├── 2. Verify IDXnet acceptance
    ├── 3. Check XBRL Viewer displays correctly
    └── 4. Update internal documentation
```

---

## Related

- [[XBRL-Taxonomy-Authoring]] — XSD schema and linkbase creation
- [[XBRL-Taxonomy-Versioning]] — Taxonomy evolution history
- [[Formula-Asersi-XBRL]] — IDX formula assertions
- [[XBRL-Instance-Document-Howto]] — Instance document creation
- [[Arelle]] — Versioning plugin support
- [[IDX-Taxonomy-2020]] — IDX taxonomy detail

## Sources

- [XBRL Versioning Specification](https://www.xbrl.org/specification/versioning/)
- [Arelle Versioning Plugin](https://arelle.readthedocs.io/)
- [US GAAP Taxonomy](https://www.sec.gov/spotlight/xbrl.shtml)
