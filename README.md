# Sudan Humanitarian Crisis Intelligence

**An Integrated Data Analytics Project on the Humanitarian Impact of the War in Sudan (2023–Present)**

## Project Overview

The war in Sudan, which began in April 2023, has triggered a severe humanitarian crisis involving widespread displacement, food insecurity, and escalating conflict-related incidents.

This project aims to transform fragmented humanitarian and conflict datasets into an integrated analytical framework using Microsoft Power BI.

By combining data from three major sources, the project provides a multidimensional view of the humanitarian situation across Sudanese states, supporting data-driven exploration of conflict dynamics, population displacement, returns, and food insecurity.

## Research Objectives

- Analyze the geographical and temporal distribution of conflict events.
- Examine patterns and trends in internal displacement and population returns.
- Assess acute food insecurity across Sudan using IPC classification data.
- Compare humanitarian indicators across Sudanese states.
- Integrate multiple datasets into a unified analytical model.

## Data Sources

The project integrates three primary data sources:

| Source | Data Coverage |
|---|---|
| Yale Humanitarian Research Lab (Yale HRL) | Conflict events, indicators, and military developments |
| International Organization for Migration (IOM – DTM) | Internal displacement and returns |
| Integrated Food Security Phase Classification (IPC) | Acute food insecurity and population distribution by phase |

Original datasets were collected, reviewed, cleaned, and prepared for analytical use.

## Data Preparation & Modeling

The datasets underwent preparation and standardization processes to improve consistency and analytical reliability.

Key processes included:

- Standardization of geographical names and administrative identifiers.
- Data cleaning and handling of missing values.
- Chronological organization of displacement and return snapshots.
- Harmonization of state-level identifiers using State P-Codes.
- Preparation of separate fact tables for different analytical subjects.
- Development of relationships between fact tables and shared dimensions.

The model avoids forced locality-level matching across sources where administrative identifiers are not reliably consistent.

## Dashboard Structure

The Power BI report consists of five interactive pages:

### 1. Executive Overview
A consolidated overview of key humanitarian indicators, providing a high-level view of conflict, displacement, returns, and food insecurity.

### 2. Conflict & Security
Explores conflict events, conflict indicators, military developments, temporal trends, and event classifications.

### 3. Displacement & Returns
Examines displacement and return patterns through historical snapshots and geographical comparisons.

### 4. Food Security – IPC
Analyzes acute food insecurity across different IPC analysis rounds, periods, states, and localities, including Phase 3+ indicators and population distributions.

### 5. State Comparison
Provides a comparative view of humanitarian indicators across Sudanese states, focusing on displacement and food insecurity.

## Data Model

The project uses a structured analytical model consisting of nine tables:

**Dimension Tables**
- DimState
- DimEventSources

**Fact Tables**
- FactConflictEvents
- FactConflictIndicators
- FactMilitaryDevelopments
- FactIPC
- FactDisplacement
- FactReturns

**Measures Table**
- _Measures

The model contains nine relationships and 19 DAX measures.

## Tools & Technologies

- Microsoft Power BI Desktop (PBIP)
- Power Query (M)
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Python Programming Language (Pandas Library)
- Git & GitHub

## Project Structure

```text
Sudan-Humanitarian-Crisis-Intelligence/
│
├── .gitignore
├── Sudan_Humanitarian_Crisis_Intelligence.pbip
├── DAX_Measures_Reference.dax
├── project_inventory.json
│
├── DataSources/
│   ├── Yale HRL Conflict Events Dataset.xlsx
│   ├── IPC Food Insecurity Dataset.xlsx
│   ├── IOM Displacement and Return Dataset.xlsx
│   └── Sudan_States.csv
│
├── Sudan_Humanitarian_Crisis_Intelligence.Report/
├── Sudan_Humanitarian_Crisis_Intelligence.SemanticModel/
└── README.md
```

## How to Open the Project

1. Download or clone this repository.
2. Keep the project folders and `DataSources` directory together.
3. Open the `.pbip` file using Power BI Desktop.
4. If necessary, update the `pDataFolder` parameter to point to the local `DataSources` directory.
5. Select **Close & Apply** and refresh the data.
6. If desired, import the included custom theme through Power BI's Themes menu.

An initial data refresh is required because the project does not include a cached data file.

## Data Limitations & Interpretation

- Yale HRL records may contain observation dates rather than confirmed incident dates. The `DateType` field should be considered when interpreting temporal trends.
- IPC records represent different analysis rounds and projection periods. These should not be aggregated indiscriminately.
- Displacement and return datasets have independent snapshot sequences and should not be assumed to represent identical reporting periods.
- Administrative locality boundaries and identifiers may differ between sources. Geographic integration is therefore performed at the state level using State P-Codes.
- Missing values are kept distinct from zero to avoid misleading interpretations.

## Project Purpose

This project demonstrates the application of data analytics, data modeling, and business intelligence techniques to a real-world humanitarian crisis.

It also highlights how publicly available humanitarian information can be transformed into structured datasets and interactive analytical tools.

---

**Project Category:** Data Analytics | Humanitarian Intelligence | Business Intelligence

**Primary Tools:** Microsoft Power BI, Microsoft Excel, and Ptyhon.
