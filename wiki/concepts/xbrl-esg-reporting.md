---
title: XBRL for ESG Reporting — Standards, Taxonomy, Implementation
date: 2026-04-12
tags: [xbrl, esg, sustainability, taxonomy, development, esrs, ifs, idx]
sources: [xbrl-international-web]
links: [[XBRL]], [[Indonesia-Stock-Exchange-IDX]], [[Arelle]], [[Inline-XBRL], [XBRL-OIM-Future]], [[XBRL-Taxonomy-Authoring]]
---

# XBRL for ESG Reporting — Standards, Taxonomy, Implementation

**Summary:** ESG (Environmental, Social, Governance) reporting increasingly menggunakan XBRL sebagai machine-readable format. ESEF telah mandatory untuk sustainability reports, ESRS taxonomy menyediakan standardized ESG concepts untuk EU, dan Indonesia mulai memerlukan ESG disclosure di BEI. XBRL taxonomy untuk ESG berbeda dari financial taxonomy — menggunakan non-financial measures, qualitative text, dan multi-year time series.

---

## ESG XBRL Landscape

```
ESG XBRL Ecosystem
│
├── XBRL International
│   ├── XBRL Standards Board (XSB) — ESG taxonomy governance
│   ├── Table Linkbase 1.0 — untuk multidimensional ESG tables
│   └── OIM (xBRL-JSON) — untuk ESG data APIs
│
├── Regional Standards
│   ├── ESRS (EU)        → IFRS Sustainability Taxonomy
│   ├── SASB (US)        → SASB Standards (now ISSB/IFRS)
│   ├── TCFD             → Task Force Climate Disclosure
│   ├── GRI              → Global Reporting Initiative
│   └── Indonesia BEI    → SEOJK No 16/2025 + IDX ESG Guidelines
│
└── Tools
    ├── Arelle           → ESG taxonomy parsing & validation
    ├── Workiva          → Enterprise ESG XBRL reporting
    └── IDX Taxonomy     → Indonesia ESG extension
```

---

## Global ESG Taxonomy Standards

### 1. IFRS Sustainability Taxonomy (ISSB/IFRS S1/S2)

IFRS Foundation übernimmt SASB standards, jetzt als IFRS Sustainability:

```
IFRS Sustainability Taxonomy Structure
├── IFRS S1 — General Requirements
│   ├── Governance        → Board oversight of ESG risks
│   ├── Strategy        → Climate risks to business model
│   ├── Risk Management → ESG risk identification
│   └── Metrics & Targets → Quantified ESG KPIs
│
└── IFRS S2 — Climate Disclosure
    ├── Greenhouse Gas Emissions (Scope 1/2/3)
    ├── Physical Climate Risks (acute/chronic)
    ├── Transition Risks (policy/technology/market)
    ├── Climate Targets (aligned with Paris Agreement)
    └── Industry-specific metrics (SASB-derived)
```

### 2. ESRS — European Sustainability Reporting Standards

ESMA mandated ESEF für sustainability reports seit 2024:

```
ESRS Structure (delegated regulation)
├── ESRS 1 — General Principles
├── ESRS 2 — General Disclosures
│   ├── Governance         → Climate governance board
│   ├── Strategy           → Double materiality
│   └── Risk Management    → ESG risk process
├── ESRS E — Environmental
│   ├── E1 Climate Change   → GHG emissions, targets
│   ├── E2 Pollution        → Air/water/soil
│   ├── E3 Water            → Water consumption
│   ├── E4 Biodiversity     → Nature dependencies
│   └── E5 Resource Use    → Circular economy
├── ESRS S — Social
│   ├── S1 Own Workforce    → Employees
│   ├── S2 Workers in chain → Supply chain
│   ├── S3 Affected comm.   → Communities
│   └── S4 Consumers/users  → End consumers
└── ESRS G — Governance
    └── G1 Governance       → Corporate governance
```

### 3. SASB Standards (now ISSB/IFRS S2)

SASB industry-specific standards (nutzen XBRL tagging):

```
SASB Sectors & Metrics
├── Health Care
│   ├── Drug safety          → Clinical trial phases
│   ├── Access to medicine    → LMIC availability
│   └── Data security         → Data breaches
│
├── Financials
│   ├── Financial inclusion   → Lending to underserved
│   └── Climate risk         → Physical risk exposure
│
├── Technology
│   ├── Data privacy         → User data handling
│   ├── Intellectual prop    → Patent disputes
│   └── Labor practices      → Turnover rate
│
└── Consumer Goods
    ├── Supply chain labor    → Supplier audits
    └── Product safety       → Recalls
```

### 4. Indonesia ESG Taxonomy (SEOJK 16/2025)

Indonesia ESG disclosure requirements berdasarkan SEOJK Otoritas Jasa Keuangan:

```
Indonesia ESG Framework (SEOJK 16/2025)
├── Environmental (E)
│   ├── Energy consumption      → Total, renewable %
│   ├── Water consumption       → Total, recycled
│   ├── GHG Emissions          → Scope 1, 2, 3
│   ├── Waste management       → Hazardous/non-hazardous
│   └── Environmental compliance → Fines/violations
│
├── Social (S)
│   ├── Employee count          → Total, by category
│   ├── Turnover rate          → Voluntary/involuntary
│   ├── Training hours         → Per employee average
│   ├── Diversity              → Women in management %
│   └── Safety incidents       → LTIR, TRIR
│
└── Governance (G)
    ├── Board composition      → Independence, diversity
    ├── Audit committee        → Members, independence
    ├── ESG oversight          → Board ESG committee
    └── Executive pay ratio   → CEO/median employee
```

---

## ESG Taxonomy Development

### Extension Taxonomy Pattern (Adding ESG to IDX)

```xml
<!-- idx-esg-extension.xsd — extending IDX Taxonomy 2020 with ESG -->
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           xmlns="http://www.idx.co.id/xbrl/esg/2025"
           xmlns:xbrli="http://www.xbrl.org/2003/instance"
           xmlns:link="http://www.xbrl.org/2003/linkbase"
           xmlns:xlink="http://www.w3.org/1999/xlink"
           targetNamespace="http://www.idx.co.id/xbrl/esg/2025">

  <xs:import namespace="http://www.idx.co.id/taxonomy/2020-04-01"
             schemaLocation="idx-2020-04-01.xsd"/>

  <!-- === ENVIRONMENTAL CONCEPTS === -->

  <!-- Energy -->
  <xs:element name="TotalEnergyConsumption"
              id="idx_TotalEnergyConsumption"
              type="xbrli:integerItemType"
              substitutionGroup="xbrli:item"
              xbrli:periodType="duration"
              xbrli:balance="debit"
              abstract="false">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">Total Energy Consumption (GJ)</link:label>
        <link:label xml:lang="id">Total Konsumsi Energi (GJ)</link:label>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

  <xs:element name="RenewableEnergyPercentage"
              id="idx_RenewableEnergyPercentage"
              type="xbrli:percentItemType"
              substitutionGroup="xbrli:item"
              xbrli:periodType="duration"
              xbrli:balance="credit"
              abstract="false">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">Renewable Energy Share (%)</link:label>
        <link:label xml:lang="id">Persentase Energi Terbarukan (%)</link:label>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

  <!-- GHG Emissions -->
  <xs:element name="GreenhouseGasEmissionsScope1"
              id="idx_GreenhouseGasEmissionsScope1"
              type="xbrli:decimalItemType"
              substitutionGroup="xbrli:item"
              xbrli:periodType="duration"
              xbrli:balance="debit"
              abstract="false">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">GHG Emissions Scope 1 (tonnes CO2e)</link:label>
        <link:label xml:lang="id">Emisi GRK Cakupan 1 (ton CO2e)</link:label>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

  <xs:element name="GreenhouseGasEmissionsScope2"
              id="idx_GreenhouseGasEmissionsScope2"
              type="xbrli:decimalItemType"
              substitutionGroup="xbrli:item"
              xbrli:periodType="duration"
              xbrli:balance="debit"
              abstract="false">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">GHG Emissions Scope 2 (tonnes CO2e)</link:label>
        <link:label xml:lang="id">Emisi GRK Cakupan 2 (ton CO2e)</link:label>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

  <!-- === SOCIAL CONCEPTS === -->

  <xs:element name="TotalEmployees"
              id="idx_TotalEmployees"
              type="xbrli:decimalItemType"
              substitutionGroup="xbrli:item"
              xbrli:periodType="duration"
              abstract="false">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">Total Employees</link:label>
        <link:label xml:lang="id">Jumlah Total Karyawan</link:label>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

  <xs:element name="EmployeeTurnoverRate"
              id="idx_EmployeeTurnoverRate"
              type="xbrli:percentItemType"
              substitutionGroup="xbrli:item"
              xbrli:periodType="duration"
              abstract="false">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">Employee Turnover Rate (%)</link:label>
        <link:label xml:lang="id">Tingkat Pergantian Karyawan (%)</link:label>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

  <xs:element name="WomenInManagementPercentage"
              id="idx_WomenInManagementPercentage"
              type="xbrli:percentItemType"
              substitutionGroup="xbrli:item"
              xbrli:periodType="duration"
              abstract="false">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">Women in Management Positions (%)</link:label>
        <link:label xml:lang="id">Persentase Perempuan di Posisi Manajemen (%)</link:label>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

  <xs:element name="TotalTrainingHoursPerEmployee"
              id="idx_TotalTrainingHoursPerEmployee"
              type="xbrli:decimalItemType"
              substitutionGroup="xbrli:item"
              xbrli:periodType="duration"
              abstract="false">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">Training Hours per Employee</link:label>
        <link:label xml:lang="id">Jam Pelatihan per Karyawan</link:label>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

  <!-- === GOVERNANCE CONCEPTS === -->

  <xs:element name="BoardOfDirectorsIndependencePercentage"
              id="idx_BoardOfDirectorsIndependencePercentage"
              type="xbrli:percentItemType"
              substitutionGroup="xbrli:item"
              xbrli:periodType="instant"
              abstract="false">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">Independent Board Members (%)</link:label>
        <link:label xml:lang="id">Persentase Dewan Direksi Independen (%)</link:label>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

  <xs:element name="BoardGenderDiversityPercentage"
              id="idx_BoardGenderDiversityPercentage"
              type="xbrli:percentItemType"
              substitutionGroup="xbrli:item"
              xbrli:periodType="instant"
              abstract="false">
    <xs:annotation>
      <xs:appinfo>
        <link:label xml:lang="en">Women on Board (%)</link:label>
        <link:label xml:lang="id">Persentase Perempuan di Dewan (%)</link:label>
      </xs:appinfo>
    </xs:annotation>
  </xs:element>

</xs:schema>
```

### ESG Label Linkbase (Bilingual)

```xml
<!-- idx-esg-labels.xml — bilingual labels for ESG concepts -->
<link:linkbase xmlns:link="http://www.xbrl.org/2003/linkbase"
               xmlns:xlink="http://www.w3.org/1999/xlink"
               xmlns:xml="http://www.w3.org/XML/1998/namespace"
               xmlns="http://www.idx.co.id/xbrl/esg/2025">

  <!-- English Standard Labels -->
  <link:labelLink xlink:type="extended"
    xlink:role="http://www.xbrl.org/2003/role/label">

    <link:loc xlink:type="locator"
      xlink:href="idx-esg-extension.xsd#idx_TotalEnergyConsumption"
      xlink:label="energy_consumption"/>

    <link:label xlink:type="resource"
      xlink:label="lbl_energy_en"
      xml:lang="en"
      link:role="http://www.xbrl.org/2003/role/label">
      Total Energy Consumption
    </link:label>
    <link:labelArc xlink:type="arc"
      xlink:from="energy_consumption"
      xlink:to="lbl_energy_en"
      link:arcrole="http://www.xbrl.org/2003/arcrole/concept-label"/>

    <link:loc xlink:type="locator"
      xlink:href="idx-esg-extension.xsd#idx_GreenhouseGasEmissionsScope1"
      xlink:label="ghg_scope1"/>

    <link:label xlink:type="resource"
      xlink:label="lbl_ghg1_en"
      xml:lang="en"
      link:role="http://www.xbrl.org/2003/role/label">
      GHG Emissions Scope 1
    </link:label>
    <link:labelArc xlink:type="arc"
      xlink:from="ghg_scope1"
      xlink:to="lbl_ghg1_en"
      link:arcrole="http://www.xbrl.org/2003/arcrole/concept-label"/>

  </link:labelLink>

  <!-- Indonesian Labels -->
  <link:labelLink xlink:type="extended"
    xlink:role="http://www.xbrl.org/2003/role/label">

    <link:loc xlink:type="locator"
      xlink:href="idx-esg-extension.xsd#idx_TotalEnergyConsumption"
      xlink:label="energy_consumption"/>

    <link:label xlink:type="resource"
      xlink:label="lbl_energy_id"
      xml:lang="id"
      link:role="http://www.xbrl.org/2003/role/label">
      Total Konsumsi Energi
    </link:label>
    <link:labelArc xlink:type="arc"
      xlink:from="energy_consumption"
      xlink:to="lbl_energy_id"
      link:arcrole="http://www.xbrl.org/2003/arcrole/concept-label"/>

    <link:loc xlink:type="locator"
      xlink:href="idx-esg-extension.xsd#idx_GreenhouseGasEmissionsScope1"
      xlink:label="ghg_scope1"/>

    <link:label xlink:type="resource"
      xlink:label="lbl_ghg1_id"
      xml:lang="id"
      link:role="http://www.xbrl.org/2003/role/label">
      Emisi GRK Cakupan 1
    </link:label>
    <link:labelArc xlink:type="arc"
      xlink:from="ghg_scope1"
      xlink:to="lbl_ghg1_id"
      link:arcrole="http://www.xbrl.org/2003/arcrole/concept-label"/>

  </link:labelLink>

</link:linkbase>
```

---

## ESG XBRL Instance Document

### ESG Instance Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xbrli:xbrl xmlns:xbrli="http://www.xbrl.org/2003/instance"
            xmlns:idx="http://www.idx.co.id/xbrl/esg/2025"
            xmlns:iso4217="http://www.xbrl.org/2003/iso4217"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

  <!-- Context: ESG Reporting Period -->
  <xbrli:context id="ctx-esg-2024">
    <xbrli:entity>
      <xbrli:identifier scheme="https://idx.co.id">BB-CA</xbrli:identifier>
    </xbrli:entity>
    <xbrli:period>
      <xbrli:duration startDate="2024-01-01" endDate="2024-12-31"/>
    </xbrli:period>
  </xbrli:context>

  <xbrli:context id="ctx-esg-instant">
    <xbrli:entity>
      <xbrli:identifier scheme="https://idx.co.id">BB-CA</xbrli:identifier>
    </xbrli:entity>
    <xbrli:period>
      <xbrli:instant>2024-12-31</xbrli:instant>
    </xbrli:period>
  </xbrli:context>

  <!-- Units -->
  <xbrli:unit id="u-gj"><xbrli:measure>idx:GJ</xbrli:measure></xbrli:unit>
  <xbrli:unit id="u-tonne-co2e"><xbrli:measure>idx:tonneCO2e</xbrli:measure></xbrli:unit>
  <xbrli:unit id="u-percent"><xbrli:divide><xbrli:measure>idx:percent</xbrli:measure><xbrli:measure>idx:percent</xbrli:measure></xbrli:divide></xbrli:unit>

  <!-- === ENVIRONMENTAL FACTS === -->
  <!-- Energy (duration period) -->
  <idx:TotalEnergyConsumption contextRef="ctx-esg-2024" unitRef="u-gj" decimals="0">485000</idx:TotalEnergyConsumption>
  <idx:RenewableEnergyPercentage contextRef="ctx-esg-2024" unitRef="u-percent" decimals="1">23.5</idx:RenewableEnergyPercentage>

  <!-- GHG (duration period) -->
  <idx:GreenhouseGasEmissionsScope1 contextRef="ctx-esg-2024" unitRef="u-tonne-co2e" decimals="0">12450</idx:GreenhouseGasEmissionsScope1>
  <idx:GreenhouseGasEmissionsScope2 contextRef="ctx-esg-2024" unitRef="u-tonne-co2e" decimals="0">28900</idx:GreenhouseGasEmissionsScope2>

  <!-- === SOCIAL FACTS === -->
  <!-- Employees (duration for flow metrics, instant for headcount snapshot) -->
  <idx:TotalEmployees contextRef="ctx-esg-2024" decimals="0">4523</idx:TotalEmployees>
  <idx:EmployeeTurnoverRate contextRef="ctx-esg-2024" unitRef="u-percent" decimals="1">12.3</idx:EmployeeTurnoverRate>
  <idx:WomenInManagementPercentage contextRef="ctx-esg-2024" unitRef="u-percent" decimals="1">34.7</idx:WomenInManagementPercentage>
  <idx:TotalTrainingHoursPerEmployee contextRef="ctx-esg-2024" unitRef="u-gj" decimals="1">42.5</idx:TotalTrainingHoursPerEmployee>

  <!-- === GOVERNANCE FACTS === -->
  <!-- Governance metrics are instant (point in time) -->
  <idx:BoardOfDirectorsIndependencePercentage contextRef="ctx-esg-instant" unitRef="u-percent" decimals="0">40</idx:BoardOfDirectorsIndependencePercentage>
  <idx:BoardGenderDiversityPercentage contextRef="ctx-esg-instant" unitRef="u-percent" decimals="0">20</idx:BoardGenderDiversityPercentage>

</xbrli:xbrl>
```

---

## ESG XBRL Analysis Pipeline

### Python: Extract and Score ESG Metrics

```python
from arelle import ModelXbrl
import pandas as pd

def extract_esg_metrics(instance_path, taxonomy_path) -> pd.DataFrame:
    """
    Extract ESG metrics from XBRL instance into structured DataFrame.
    Maps to standardized ESG scoring framework.
    """
    model = ModelXbrl.load(instance_path, taxonomy=taxonomy_path)

    esg_metrics = []

    for fact in model.facts:
        concept_name = fact.concept.name if fact.concept else None
        if not concept_name or 'idx:' not in concept_name:
            continue

        concept_short = concept_name.replace('idx:', '')

        # Categorize by ESG dimension
        dimension = classify_esg_dimension(concept_short)
        metric_type = classify_metric_type(concept_short)

        try:
            value = float(fact.value) if fact.value else None
        except (ValueError, TypeError):
            value = fact.value

        esg_metrics.append({
            'concept': concept_short,
            'dimension': dimension,  # E, S, or G
            'metric_type': metric_type,  # absolute, percentage, ratio
            'value': value,
            'unit': str(fact.unit) if fact.unit else None,
            'period': str(fact.context.period) if fact.context else None,
            'period_type': fact.context.periodType if fact.context else None,
            'decimals': fact.decimals,
        })

    model.close()
    return pd.DataFrame(esg_metrics)


def classify_esg_dimension(concept: str) -> str:
    """Classify concept into ESG dimension."""
    e_keywords = ['Energy', 'GHG', 'Emission', 'Water', 'Waste', 'Pollution',
                  'Biodiversity', 'Climate', 'Renewable', 'Carbon']
    s_keywords = ['Employee', 'Training', 'Turnover', 'Women', 'Safety',
                  'Incident', 'Diversity', 'Labor', 'Workforce', 'Community']
    g_keywords = ['Board', 'Governance', 'Audit', 'Compliance', 'Director',
                  'Executive', 'Independence', 'Committee', 'Bribery', 'Ethics']

    if any(k in concept for k in e_keywords):
        return 'E'
    elif any(k in concept for k in s_keywords):
        return 'S'
    elif any(k in concept for k in g_keywords):
        return 'G'
    return 'Unknown'


def classify_metric_type(concept: str) -> str:
    """Classify metric type for analysis."""
    if 'Percentage' in concept or 'Rate' in concept or 'Ratio' in concept:
        return 'percentage'
    elif 'Count' in concept or 'Employees' in concept or 'Headcount' in concept:
        return 'absolute'
    elif 'Emission' in concept or 'Consumption' in concept:
        return 'absolute'
    else:
        return 'mixed'


def compute_esg_scores(df: pd.DataFrame,
                       benchmarks: dict = None) -> dict:
    """
    Compute ESG scores from extracted metrics.
    Compares against sector benchmarks if available.
    """
    scores = {'E': 0, 'S': 0, 'G': 0, 'Overall': 0}
    counts = {'E': 0, 'S': 0, 'G': 0, 'Overall': 0}

    # Default benchmarks (illustrative — should come from sector data)
    if benchmarks is None:
        benchmarks = {
            'TotalEmployees': {'median': 5000},
            'EmployeeTurnoverRate': {'median': 15, 'lower_is_better': True},
            'RenewableEnergyPercentage': {'median': 30, 'higher_is_better': True},
            'WomenInManagementPercentage': {'median': 30, 'higher_is_better': True},
            'BoardOfDirectorsIndependencePercentage': {'median': 33, 'higher_is_better': True},
            'GreenhouseGasEmissionsScope1': {'median': 20000, 'lower_is_better': True},
        }

    for _, row in df.iterrows():
        dim = row['dimension']
        if dim not in ('E', 'S', 'G'):
            continue

        concept = row['concept']
        value = row['value']

        if value is None or not isinstance(value, (int, float)):
            continue

        benchmark = benchmarks.get(concept, {})
        if not benchmark:
            # No benchmark: score based on existence (presence = good)
            scores[dim] += 1
            counts[dim] += 1
            continue

        # Score vs benchmark
        median = benchmark.get('median', value)
        if benchmark.get('higher_is_better', False):
            raw_score = value / median if median else 1
        elif benchmark.get('lower_is_better', False):
            raw_score = median / value if value else 1
        else:
            raw_score = 1 if abs(value - median) / median < 0.2 else 0.5

        # Normalize to 0-1 range, cap at 1.5x
        score = min(max(raw_score, 0), 1.5)
        scores[dim] += score
        counts[dim] += 1

    # Average scores
    for dim in ('E', 'S', 'G'):
        if counts[dim] > 0:
            scores[dim] = scores[dim] / counts[dim]
        else:
            scores[dim] = None

    # Overall as weighted average (E: 30%, S: 30%, G: 40%)
    available = [(dim, scores[dim]) for dim in ('E', 'S', 'G') if scores[dim] is not None]
    if available:
        weights = {'E': 0.30, 'S': 0.30, 'G': 0.40}
        scores['Overall'] = sum(scores[dim] * weights[dim] for dim, _ in available) / len(available)

    return scores
```

### Multi-Year ESG Trend Analysis

```python
def analyze_esg_trends(instance_paths: list[str]) -> pd.DataFrame:
    """
    Analyze ESG metrics across multiple years.
    Returns trend DataFrame for key metrics.
    """
    all_data = []

    for path in sorted(instance_paths):  # sorted for chronological order
        # Extract year from filename or content
        year = extract_year_from_path(path)

        df = extract_esg_metrics(path, taxonomy_path=None)
        df['year'] = year
        all_data.append(df)

    combined = pd.concat(all_data, ignore_index=True)

    # Pivot for trend analysis
    metrics_of_interest = [
        'TotalEnergyConsumption', 'RenewableEnergyPercentage',
        'GreenhouseGasEmissionsScope1', 'GreenhouseGasEmissionsScope2',
        'TotalEmployees', 'EmployeeTurnoverRate',
        'WomenInManagementPercentage',
        'BoardOfDirectorsIndependencePercentage'
    ]

    trend_data = []
    for metric in metrics_of_interest:
        metric_rows = combined[combined['concept'] == metric]
        for _, row in metric_rows.iterrows():
            trend_data.append({
                'year': row['year'],
                'metric': metric,
                'value': row['value'],
                'dimension': row['dimension'],
            })

    return pd.DataFrame(trend_data)


def extract_year_from_path(path: str) -> int:
    """Extract year from file path or name."""
    import re
    match = re.search(r'20\d{2}', path)
    return int(match.group()) if match else 0
```

---

## Indonesia ESG Disclosure Requirements

### Regulatory Timeline

```
Indonesia ESG Disclosure Timeline:
│
├── 2022 → BEI publishes ESG Guidelines (voluntary)
│
├── 2024 → SEOJK 16/2025 effective (OJK circular)
│          └── Mandatory ESG disclosure for listed companies
│
├── 2025 → IDX integrates ESG XBRL into existing submission
│          └── Phased approach: large-cap first
│
└── 2026 → Full mandatory ESG XBRL reporting
           └── All listed companies must submit via XBRL
```

### SEOJK 16/2025 Key Requirements

```python
# SEOJK 16/2025 mandatory ESG disclosure items

INDONESIA_ESG_REQUIREMENTS = {
    'E': {
        'TotalEnergyConsumption': {'unit': 'GJ', 'required': True},
        'RenewableEnergyPercentage': {'unit': '%', 'required': True},
        'WaterConsumption': {'unit': 'm3', 'required': True},
        'GHGEmissionsScope1': {'unit': 'tonnesCO2e', 'required': True},
        'GHGEmissionsScope2': {'unit': 'tonnesCO2e', 'required': False},
        'HazardousWasteGenerated': {'unit': 'tonnes', 'required': True},
        'EnvironmentalViolations': {'unit': 'count', 'required': True},
    },
    'S': {
        'TotalEmployees': {'unit': 'FTE', 'required': True},
        'EmployeeTurnoverRate': {'unit': '%', 'required': True},
        'WomenInWorkforcePercentage': {'unit': '%', 'required': True},
        'WomenInManagementPercentage': {'unit': '%', 'required': True},
        'TrainingHoursPerEmployee': {'unit': 'hours', 'required': True},
        'LostTimeInjuryRate': {'unit': 'per million hours', 'required': True},
        'LocalCommunityInvestment': {'unit': 'IDR', 'required': True},
    },
    'G': {
        'BoardOfDirectorsSize': {'unit': 'count', 'required': True},
        'IndependentBoardPercentage': {'unit': '%', 'required': True},
        'WomenOnBoardPercentage': {'unit': '%', 'required': True},
        'BoardMeetingFrequency': {'unit': 'count/year', 'required': True},
        'AuditCommitteeIndependence': {'unit': '%', 'required': True},
        'CEOtoMedianPayRatio': {'unit': 'ratio', 'required': False},
        'AntiCorruptionTrainingHours': {'unit': 'hours', 'required': True},
    },
}

def validate_esg_compliance(instance_path: str) -> dict:
    """
    Check ESG XBRL instance against SEOJK 16/2025 requirements.
    Returns compliance report.
    """
    # Load instance and taxonomy
    model = ModelXbrl.load(instance_path)

    reported_concepts = {f.concept.name for f in model.facts if f.concept}

    results = {'compliant': True, 'missing': [], 'present': []}

    for dim, metrics in INDONESIA_ESG_REQUIREMENTS.items():
        for concept, spec in metrics.items():
            full_concept = f'idx:{concept}'
            if full_concept in reported_concepts:
                results['present'].append(concept)
            elif spec['required']:
                results['missing'].append(concept)
                results['compliant'] = False

    model.close()
    return results
```

---

## Related

- [[XBRL-Taxonomy-Authoring]] — How to create ESG extension taxonomy
- [[Indonesia-Stock-Exchange-IDX]] — BEI ESG guidelines and requirements
- [[Arelle]] — Parse and validate ESG XBRL instances
- [[Inline-XBRL]] — iXBRL for ESG (ESEF mandatory)
- [[XBRL-OIM-Future]] — xBRL-JSON for ESG data APIs
- [[XBRL-AI-ML-Pipeline]] — AI/ML analysis of ESG XBRL data

## Sources

- [IFRS Sustainability Standards](https://www.ifrs.org/sustainability/)
- [ESRS Taxonomy](https://www.efrag.org/lab/)
- [XBRL International ESG](https://www.xbrl.org/usage/sustainability/)
- [SEOJK 16/2025](https://www.ojk.go.id/) — Indonesia ESG requirements
