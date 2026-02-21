# FDA-Link: Inspections, Recalls & Regulatory Signals

## 1. Overview

**FDA-Link** is an end-to-end data analysis project that investigates how **FDA facility inspections** relate to **product recalls** from **2010 to 2024**. Using official FDA datasets, it links inspection outcomes to recall events at the **facility level**, treating inspections as a regulatory signal for downstream market safety actions.

- **Data scope:** 93,834 recall records and 304,294 inspection records  
- **Unit of analysis:** FDA facilities identified by **FEI Number**  
- **Goal:** Understand how inspection activity and outcomes align with recall behavior over time and across product types

***

## 2. Project Identity & Structure

### Identity

- **Project Name:** FDA-Link  
- **Domain:** Regulatory analytics / public health data  
- **Focus:** Relationship between **inspection intensity** and **recall patterns** across all FDA‑regulated products (food, drugs, devices, cosmetics, biologics, veterinary, etc.)

### Repository Layout

```text
fda-link/
├── data/
│   ├── raw/              # manually downloaded CSVs from FDA Dashboard (ignored in Git)
│   └── processed/        # cleaned / merged tables (optional, local only)
├── notebooks/
│   └── 01_fda_inspections_recalls_eda.ipynb
├── README.md             # this file
└── requirements.txt      # pandas, numpy, matplotlib, seaborn, etc.
```

- The project is intentionally **notebook-first**, optimized for exploratory analysis and storytelling.  
- Raw and processed data directories are typically **Git-ignored** to avoid publishing large or sensitive files.

***

## 3. Data Pipeline & Architecture

FDA-Link follows a simple but clear analysis pipeline: **download → clean → link → analyze → visualize**.

```mermaid
graph TD
    subgraph Ingest["Data Acquisition"]
        RCSV["Recalls CSV (FDA Dashboard)"]
        ICSV["Inspections CSV (FDA Dashboard)"]
    end

    subgraph Clean["Cleaning & Standardization"]
        RCSV --> RCLEAN["Standardize dates, product types"]
        ICSV --> ICLEAN["Normalize City/State, outcomes"]
    end

    subgraph Link["Facility-Level Linking"]
        RCLEAN --> JOIN["Join on FEI Number<br/>(Facility Establishment Identifier)"]
        ICLEAN --> JOIN
        JOIN --> FAC["Facility-level stats<br/>inspections & recalls per FEI"]
    end

    subgraph Analyze["Exploratory Analysis"]
        FAC --> TRENDS["Time trends 2010–2024"]
        FAC --> GEO["Geographic & product-type views"]
    end

    subgraph Visuals["Visual Reporting"]
        TRENDS --> PLOTS["Line charts, bar plots"]
        GEO --> MAPS["Geographical heatmaps"]
    end

    classDef node fill:#1e3a8a,stroke:#3b82f6,stroke-width:2px,color:#ffffff;
    class RCSV,ICSV,RCLEAN,ICLEAN,JOIN,FAC,TRENDS,GEO,PLOTS,MAPS node;
```

All logic currently lives in the main notebook, but the pipeline is structured so it can later be refactored into scripts if needed.

***

## 4. Data Sources & Cleaning

### 4.1 Official FDA Data

- **Recalls dataset:** Product recall events with information such as recall date, product type, classification, and associated facility FEI Number.  
- **Inspections dataset:** Facility inspection records with dates, locations, and outcomes (e.g., NAI, VAI).

Both datasets are **manually downloaded CSVs** from the **FDA Data Dashboard** and saved under `data/raw/`.

### 4.2 Cleaning & Standardization

Within the notebook:

- **Location normalization**
  - Standardized **City** and **State** fields for consistent grouping and mapping.  
- **Date handling**
  - Parsed and unified date formats for both inspections and recalls to support **time-series analysis** (yearly/quarterly trends).  
- **Missing values**
  - Handled missing FEI Numbers and incomplete records by either dropping or flagging them, depending on analysis needs.  
- **Scope**
  - No restriction to a single product class: the analysis includes **all FDA-regulated product categories**, allowing cross‑category comparisons.

***

## 5. Core Analysis Logic

### 5.1 Linking Inspections to Recalls

The central design decision in FDA-Link is to treat **FEI Number** as the **primary key** for connecting regulatory actions to market outcomes:

- **Join key:** `FEI Number (Facility Establishment Identifier)`  
- **Join result:** A facility-level table containing:
  - Count of inspections per facility  
  - Count of recalls associated with the same facility  
  - Inspection outcomes (e.g., **NAI** – No Action Indicated, **VAI** – Voluntary Action Indicated)

This enables analysis such as:

- “How often do heavily inspected facilities produce recalls?”  
- “Do facilities with more VAI outcomes have more recalls?”

### 5.2 Facility-Level Statistics

The notebook computes aggregated metrics such as:

- **Inspections per facility** (total and by year)  
- **Recalls per facility** (total and by year)  
- **Top facilities** by recall volume or inspection count  
- Basic breakdowns by **product type** and **inspection outcome category**

***

## 6. Exploratory Data Analysis Highlights

### 6.1 Long-Term Trends (2010–2024)

Using yearly aggregations and line charts, FDA-Link shows:

- A **general decline** in both **inspection counts** and **recall counts** from 2010 through 2024.  
- This trend is framed **neutrally**: the decline **may reflect multiple factors**, including:
  - Improved industry compliance  
  - Shifts in FDA risk-based inspection strategies  
  - Pandemic-related resource reallocation and subsequent recovery

### 6.2 Inspections–Recalls Alignment

A key insight is the **“Aligned Trend”**:

- When inspection activity rises or falls, **recalls tend to move in the same direction**.  
- This suggests that **regulatory oversight is a direct driver of detected safety issues**:  
  - More inspections → more opportunities to uncover problems that lead to recalls.  
  - Fewer inspections → fewer identified issues, regardless of underlying risk.

### 6.3 Severity & Outcomes (NAI vs VAI)

While the current version focuses primarily on NAI and VAI outcomes:

- Facilities with more **VAI (Voluntary Action Indicated)** results appear more frequently in the **higher recall-count segments** than facilities with purely **NAI** histories.  
- This supports the idea that inspection outcomes provide an **early warning signal** for potential recall risk.

***

## 7. Visuals & Reporting

Within the EDA notebook, FDA-Link produces several key visualizations:

- **Time-Series Line Charts**
  - Yearly inspections vs recalls (2010–2024).  
  - Visual comparison of trends across different product categories.

- **Product Type Distributions**
  - Bar plots showing recall counts by product type (e.g., food, drugs, devices).  
  - Optional normalization by total inspections per product type.

- **Geographical Views**
  - State-level heatmaps or bar charts: which regions have the most inspections and recalls.  
  - Helps contextualize geographic concentration of regulatory activity.

- **Facility-Level Tables**
  - Ranked views of facilities with the highest recall counts or inspection frequencies.  
  - Useful for spotting high-risk entities.

These outputs live in the notebook but can easily be exported as PNGs or CSVs for reports.

***

## 8. Tech Stack & Environment

- **Language:** Python  
- **Libraries:**  
  - `pandas` – data loading, cleaning, joins  
  - `numpy` – numerical utilities  
  - `matplotlib` & `seaborn` – visualization

- **Execution environment:**  
  - Jupyter Notebook (e.g., VS Code, JupyterLab, or classic notebook interface)  
  - Uses **relative paths** to load CSVs from `data/raw/`, making it easy to run locally once data is downloaded.

Example `requirements.txt` (simplified):

```text
pandas
numpy
matplotlib
seaborn
```

***

## 9. How to Use This Project

1. **Download Data**

   - From the FDA Data Dashboard, download:
     - **Recalls** CSV (2010–2024)  
     - **Inspections** CSV (2010–2024)  
   - Save them under `data/raw/` (filenames can be configured inside the notebook).

2. **Open Notebook**

   ```bash
   jupyter notebook notebooks/01_fda_inspections_recalls_eda.ipynb
   ```

3. **Run EDA**

   - Execute the cells in order to:
     - Clean and standardize datasets  
     - Link recalls to inspections via FEI Number  
     - Generate time-series, product type, and geographic plots  
     - Inspect top facilities and inspection outcomes

***

## 10. Interpretation & Next Steps

### What FDA-Link Shows

- **Inspections and recalls are tightly aligned.** When inspection activity changes, recall counts respond in the same direction, reinforcing that regulatory oversight directly shapes what safety issues are discovered and acted upon.  
- **Long-term declines in both** may indicate:
  - Better baseline compliance,  
  - More targeted, risk-based inspection strategies, or  
  - Changes in resource allocation (e.g., during and after the COVID-19 pandemic).  
  FDA-Link intentionally presents these interpretations **neutrally**, acknowledging multiple plausible drivers.

### Potential Extensions

- Add **time-window logic** (e.g., recall within X months of an inspection) to make causal links more explicit.  
- Enrich severity analysis with more outcome categories (e.g., OAI – Official Action Indicated).  
- Build a small **facility risk scoring model** using inspection history to predict recall likelihood.  
- Refactor the notebook into a lightweight **ETL + analysis script** for scheduled re-runs as new FDA data is published.
