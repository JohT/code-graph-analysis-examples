---
title: "Anomaly Detection Report"
generated: "2026-12-24"
model_version: "v6.0.6"
dataset: "requests-2.34.2"
authors: ["JohT/code-graph-analysis-pipeline"]
---

# 📊 Anomaly Detection Report

## 1. Executive Overview

This report analyzes structural and dependency anomalies across multiple abstraction levels of the codebase.
The goal is to detect potential **software quality, design, and architecture issues** using graph-based features, anomaly detection (Isolation Forest), and SHAP explainability.

## 📚 Table of Contents

1. [Executive Overview](#1-executive-overview)
1. [Deep Dives by Abstraction Level](#2-deep-dives-by-abstraction-level)
1. [Plot Interpretation Guide](#3-plot-interpretation-guide)
1. [Taxonomy of Anomaly Archetypes](#4-taxonomy-of-anomaly-archetypes)
1. [Recommendations](#5-recommendations)
1. [Appendix](#6-appendix)

---

### 1.1 Anomalies in total

| Analyzed Units | Anomalies | Bridges | Outliers |
| --- | --- | --- | --- |
| 677 | 16 | 10 | 0 |

### 1.2 Overview of Analyzed Structures

| Abstraction Level | Units | Anomalies | Bridges | Outliers |
| --- | --- | --- | --- | --- |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | 282 | 11 | 7 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexInternalType,_SemanticCodeIndexClass | 41 | 5 | 3 | 0 |
| SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 310 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalFile | 19 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexInternalType,_SemanticCodeIndexFile | 18 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexArtifact | 6 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexModule | 1 | 0 | 0 | 0 |

### 1.3 Overview Charts

#### Treemap Charts

![SCIPTreemap1AverageAnomalyScorePerDirectory](./SCIPTreemap1AverageAnomalyScorePerDirectory.svg)

![SCIPTreemap2ArchetypesOverviewPerDirectory](./SCIPTreemap2ArchetypesOverviewPerDirectory.svg)

![SCIPTreemap3ArchetypeBridgePerDirectory](./SCIPTreemap3ArchetypeBridgePerDirectory.svg)

![SCIPTreemap4ArchetypeOutlierPerDirectory](./SCIPTreemap4ArchetypeOutlierPerDirectory.svg)

---

## 2. Deep Dives by Abstraction Level

Each abstraction level includes anomaly statistics, SHAP feature importance, archetype distribution, and example anomalies.

### 2.1 SCIP SemanticCodeIndexInternalSymbol

#### Anomaly Results

##### Total anomalies

| Anomalies | Bridges | Outliers | CodeUnits | Dependencies | GraphDensity |
| --- | --- | --- | --- | --- | --- |
| 16 | 10 | 0 | 320 | 1972 | 0.019318 |

##### Top global contributing features (via SHAP)

| Feature | Mean absolute SHAP value |
| --- | --- |
| *Node embeddings aggregated* | 0.027230 |
| pageToArticleRankDifference | 0.022340 |
| pageRank | 0.016314 |
| articleRank | 0.013407 |
| incomingDependencies | 0.006702 |
| betweenness | 0.005983 |
| topologicalComponentLayer | 0.003055 |
| degree | 0.002965 |
| nodeEmbeddingPCA_5 | 0.002744 |
| nodeEmbeddingPCA_12 | 0.002654 |
| stronglyConnectedComponentSizeRatio | 0.002550 |

#### Archetype Distribution

| Archetype | Count | Max. Score | Model Status | Examples |
| --- | --- | --- | --- | --- |
| Bridge | 10 | 0.0666 | Anomalous | Request, SupportsItems, chardet |

#### Top anomalies with their local contributing features (via SHAP)

| Name | Contained in | Anomaly Score | Archetypes | Top Feature 1 | Top Feature 1 SHAP | Top Feature 2 | Top Feature 2 SHAP | Top Feature 3 | Top Feature 3 SHAP | Model Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Response | requests | 0.1256 | Bridge, Outlier | pageToArticleRankDifference | -0.2765 | pageRank | -0.183 | articleRank | -0.1581 | Anomalous |
| RequestException | requests | 0.105 | Bridge, Outlier | pageToArticleRankDifference | -0.2994 | pageRank | -0.1908 | articleRank | -0.1624 | Anomalous |
| PreparedRequest | requests | 0.0745 | Bridge, Outlier | pageToArticleRankDifference | -0.3205 | pageRank | -0.215 | articleRank | -0.1637 | Anomalous |
| Request | requests | 0.0666 | Bridge, Outlier | pageToArticleRankDifference | -0.2828 | pageRank | -0.193 | betweenness | -0.1667 | Anomalous |
| str | requests | 0.0652 | Bridge, Outlier | pageToArticleRankDifference | -0.3181 | pageRank | -0.2205 | articleRank | -0.1894 | Anomalous |
| SupportsItems | requests | 0.0459 | Bridge, Outlier | pageToArticleRankDifference | -0.3313 | pageRank | -0.2383 | topologicalComponentLayer | -0.0693 | Anomalous |
| chardet | requests | 0.0386 | Bridge, Outlier | nodeEmbeddingPCA_10 | -0.086 | nodeEmbeddingPCA_5 | -0.0702 | pageToArticleRankDifference | -0.0589 | Anomalous |
| HookType.HookType | requests | 0.0364 | Bridge, Outlier | pageToArticleRankDifference | -0.3191 | pageRank | -0.2333 | articleRank | -0.1744 | Anomalous |
| SupportsRead | requests | 0.0296 | Bridge, Outlier | pageToArticleRankDifference | -0.3447 | pageRank | -0.2274 | articleRank | -0.0918 | Anomalous |
| RequestsCookieJar | requests | 0.0288 | Bridge, Outlier | pageToArticleRankDifference | -0.3041 | pageRank | -0.2165 | articleRank | -0.1835 | Anomalous |
| CaseInsensitiveDict | requests | 0.0237 | Bridge, Outlier | pageToArticleRankDifference | -0.2959 | pageRank | -0.2234 | articleRank | -0.1867 | Anomalous |
| PreparedRequest#prepare() | requests | 0.0215 | Bridge, Outlier | betweenness | -0.2162 | nodeEmbeddingPCA_5 | -0.1419 | nodeEmbeddingPCA_6 | -0.0447 | Anomalous |
| bytes | requests | 0.0091 | Bridge, Outlier | pageToArticleRankDifference | -0.2601 | pageRank | -0.2264 | articleRank | -0.1789 | Anomalous |
| InvalidURL | requests | 0.0089 | Bridge, Outlier | nodeEmbeddingPCA_9 | -0.0947 | betweenness | -0.0599 | articleRank | -0.0569 | Anomalous |
| LookupDict#__init__().(name) | requests | 0.0077 | Bridge, Outlier | pageToArticleRankDifference | -0.3019 | nodeEmbeddingPCA_7 | -0.0946 | nodeEmbeddingPCA_8 | -0.0747 | Anomalous |
| Response#ok() | requests | 0.0056 | Bridge, Outlier | nodeEmbeddingPCA_4 | -0.0598 | nodeEmbeddingPCA_12 | -0.0548 | nodeEmbeddingPCA_17 | -0.0515 | Anomalous |

#### Visualizations

##### Anomalies

![Anomalies](./SCIP_SemanticCodeIndexInternalSymbol/Anomalies.svg)

##### Global feature importance SHAP summary plots

![Anomaly feature importance explained (global)](./SCIP_SemanticCodeIndexInternalSymbol/Anomaly_feature_importance_explained.svg)

##### Feature dependence plots for top important features

![Anomaly feature dependence explained (global)](./SCIP_SemanticCodeIndexInternalSymbol/Anomaly_feature_dependence_explained.svg)

---

##### Local SHAP Force Plots – Top 6 Anomalies

![Top 1 anomaly - local feature importance](./SCIP_SemanticCodeIndexInternalSymbol/Anomaly_1_shap_explanation.svg)
![Top 2 anomaly - local feature importance](./SCIP_SemanticCodeIndexInternalSymbol/Anomaly_2_shap_explanation.svg)
![Top 3 anomaly - local feature importance](./SCIP_SemanticCodeIndexInternalSymbol/Anomaly_3_shap_explanation.svg)
![Top 4 anomaly - local feature importance](./SCIP_SemanticCodeIndexInternalSymbol/Anomaly_4_shap_explanation.svg)
![Top 5 anomaly - local feature importance](./SCIP_SemanticCodeIndexInternalSymbol/Anomaly_5_shap_explanation.svg)
![Top 6 anomaly - local feature importance](./SCIP_SemanticCodeIndexInternalSymbol/Anomaly_6_shap_explanation.svg)

---



##### Cluster Diagnostics

![Clusters largest average radius](./SCIP_SemanticCodeIndexInternalSymbol/Clusters_largest_average_radius.svg)
![Clusters largest max radius](./SCIP_SemanticCodeIndexInternalSymbol/Clusters_largest_max_radius.svg)
![Clusters largest size](./SCIP_SemanticCodeIndexInternalSymbol/Clusters_largest_size.svg)

---

##### Cluster Membership Strength

![Cluster probabilities](./SCIP_SemanticCodeIndexInternalSymbol/Cluster_probabilities.svg)

---

##### Cluster Noise and Bridge Analysis

![Cluster Noise: Highly central and popular](./SCIP_SemanticCodeIndexInternalSymbol/ClusterNoise_highly_central_and_popular.svg)
![Cluster Noise: Poorly integrated bridges](./SCIP_SemanticCodeIndexInternalSymbol/ClusterNoise_poorly_integrated_bridges.svg)
![Cluster Noise: Role inverted bridges](./SCIP_SemanticCodeIndexInternalSymbol/ClusterNoise_role_inverted_bridges.svg)

---

##### Feature Distributions

![Betweenness Centrality Distribution](./SCIP_SemanticCodeIndexInternalSymbol/BetweennessCentrality_distribution.svg)
![Clustering coefficient distribution](./SCIP_SemanticCodeIndexInternalSymbol/ClusteringCoefficient_distribution.svg)
![PageRank minus ArticleRank distribution](./SCIP_SemanticCodeIndexInternalSymbol/PageRank_Minus_ArticleRank_Distribution.svg)

---

##### Feature Relationships

![Clustering coefficient versus PageRank](./SCIP_SemanticCodeIndexInternalSymbol/ClusteringCoefficient_versus_PageRank.svg)

---

#### Graph Visualizations

##### TopBridge Graph Visualizations

![TopBridge 1](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopBridge1.svg)

![TopBridge 2](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopBridge2.svg)

![TopBridge 3](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopBridge3.svg)

![TopBridge 4](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopBridge4.svg)

![TopBridge 5](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopBridge5.svg)

--


## 3. Plot Interpretation Guide

> **Applies to:** All abstraction levels.

| Plot | Purpose |
|------|----------|
| **Anomalies Plot** | 2D visualization showing clusters & anomalies. Guides investigation. |
| **SHAP Summary** | Global feature importance ranked by impact magnitude & direction. |
| **Local SHAP Force** | Per-sample feature contributions. Explains individual anomalies. |
| **Dependence Plot** | Feature–anomaly relationships revealing nonlinear effects. |
| **Cluster Metrics** | Cluster cohesion, size, noise; identifies weak groupings. |

> **Scope:** Applies to plots for *Java Type*, *Java Package*, and similar abstraction levels.

---

### 📘 Main Plots

| Plot | Purpose |
|------|----------|
| **Anomalies** | 2D visualization of all code units showing clusters and anomalies. Reveals isolated vs cluster-based anomalies. |
| **Global Feature Importance (SHAP Summary)** | Mean absolute SHAP values ranking global feature impact. Shows what drives anomalies consistently. |
| **Feature Dependence (Top Important Features)** | Shows how specific feature values affect anomaly score. Identifies nonlinear relationships & interactions. |

---

### 📙 Local Explanation Plots

| Plot | Purpose |
|------|----------|
| **Local SHAP Force Plots (Top Anomalies 1–6)** | Per-feature contributions to each anomaly's score relative to baseline. Enables case-by-case debugging. |

---

### 📗 Cluster-Level Diagnostic Plots

| Plot | Purpose |
|------|----------|
| **Clusters – Overall** | All clusters in one view. Holistic summary of distribution & key metrics. |
| **Clusters – Largest Radius (Avg)** | Ranks by mean member distance from centroid. Identifies dispersed clusters. |
| **Clusters – Largest Radius (Max)** | Shows farthest outlying member per cluster. Highlights extreme members. |
| **Clusters – Largest Size** | Membership counts per cluster. Reveals common design patterns vs. specialized groups. |
| **Cluster Probabilities** | HDBSCAN membership strength distribution. Detects weakly-defined or noisy clusters. |


---

### 📒 Cluster Noise & Bridge Diagnostics

| Plot | Purpose |
|------|----------|
| **Cluster Noise – Highly Central and Popular** | Central nodes that don't fit any cluster. May be key but unstable integration points. |
| **Cluster Noise – Poorly Integrated Bridges** | Nodes connecting clusters but weakly integrated. May reveal boundary violations. |
| **Cluster Noise – Role Inverted Bridges** | Bridges with reversed structural roles. Indicates architectural inversion. |

---

### 📙 Feature Distribution & Relationship Plots

| Plot | Purpose |
|------|----------|
| **Betweenness Centrality Distribution** | Histogram of betweenness values. Detects bottlenecks & single points of failure. |
| **Clustering Coefficient Distribution** | Histogram of local clustering coefficients. Reveals cohesion in different graph regions. |
| **PageRank – ArticleRank Difference Distribution** | Distribution of influence vs popularity. Highlights disproportionate architectural impact. |
| **Clustering Coefficient vs PageRank** | Scatterplot: local vs global influence trade-offs. Finds units both locally & globally critical. |

---

### 📕 Graph Visualizations (Archetype-Level Network Views)

| Plot | Purpose |
|------|----------|
| **Top Hub** | Most-connected node with dependencies. Detects over-centralization & bottlenecks. |
| **Top Bottleneck** | Highest betweenness: controls information flow. Reveals single points of failure. |
| **Top Authority** | Most authoritative (high PageRank). Indicates "sources of truth" in system. |
| **Top Bridge** | Cross-cluster connector. Identifies boundary leaks & undesired coupling. |
| **Top Outlier** | Anomalous isolated node. Highlights deviations from dependency norms. |

> **Note:**
> - In all Graph Visualizations, the **central node** represents the selected *Top Archetype* (e.g., *Top 1 Hub*).  
> - **Darker nodes** indicate *incoming dependencies*, while **brighter nodes** indicate *outgoing dependencies*.  
> - **Emphasized nodes** (thicker borders or larger size) mark particularly influential or anomalous dependencies, depending on the archetype.  
> - These visualizations are most effective for interpreting *local dependency topology* and *role significance* of key components.

---

### 📔 Summary Categories

| Category | Included Plots | Typical Usage |
|-----------|----------------|----------------|
| **Main Diagnostic** | Anomalies, Global SHAP, Feature Dependence | High-level anomaly review |
| **Local Explanation** | Local SHAP Force Plots | Case-by-case anomaly debugging |
| **Cluster Diagnostics** | Cluster Radius / Size / Probability | Assess cluster cohesion and outliers |
| **Cluster Noise Analysis** | Cluster Noise (3 types) | Identify special structural anomalies |
| **Feature Distributions** | Betweenness, Clustering, Rank Difference | Assess feature-based structure patterns |
| **Feature Relationships** | Clustering vs PageRank | Evaluate global vs local influence balance |
| **Archetype Graphs** | Top Hub / Bottleneck / Authority / Bridge / Outlier | Visualizing key dependency roles and structural importance |

---

### 💡 Reading Guidance

- **Color Conventions:**  
  Red = anomalous, Green = typical, Light grey = noise, Pale colors = clusters.  
- **Scales:**  
  SHAP values are normalized (mean absolute); graph metrics standardized by z-score.  
- **How to Use:**  
  1. Start with *Main Diagnostic* plots to identify anomalies and drivers.  
  2. Use *Local SHAP* for detailed case analysis.  
  3. Check *Cluster Diagnostics* and *Noise Plots* to verify grouping quality.  
  4. Use *Feature Distributions* to contextualize metrics.  
  5. Cross-reference *Feature Relationships* for architectural interpretation.

---

## 4. Taxonomy of Anomaly Archetypes

| Archetype | Feature Profile | Architectural Risk |
|-----------|-----------------|--------------------|
| **Hub** | High degree, low clustering coefficient | Central dependency; fragile hotspot |
| **Bottleneck** | High betweenness, low redundancy | Single point of failure; slows evolution |
| **Outlier** | High cluster distance, small cluster size | Misfit or irregular dependency pattern |
| **Authority** | High PageRank, low ArticleRank | Over-relied utility; low local stability |
| **Bridge** | Cross-cluster connection | Risky coupling; weak modular boundaries |

---

## 5. Recommendations

* **Refactor hubs:** Decompose large or over-connected utilities.
* **Mitigate bottlenecks:** Introduce redundancy or alternative communication paths.
* **Investigate outliers:** Determine if anomalies are justified exceptions.
* **Raise cohesion:** Increase local clustering by improving modular boundaries.
* **Stabilize authorities:** Encapsulate frequently used but fragile components.
* **Validate bridges:** Confirm cross-cluster connectors are intentional and safe.

---

## 6. Appendix

### 6.1 Methodology Overview

1. Build dependency graph (types, packages, artifacts).
1. Compute graph metrics: degree, PageRank, betweenness, clustering coefficient, etc.
1. Generate embeddings via Fast Random Projection.
1. Reduce embeddings with PCA (retain 90% variance).
1. Train Isolation Forest for anomaly detection.
1. Explain results using SHAP (via Random Forest proxy).
1. Cluster anomalies via HDBSCAN, tuned with Leiden reference communities (AMI score).
1. Hyperparameter optimization for both Isolation Forest and Random Forest proxy with their F1 score

### 6.2 Feature Set

* Degree (in/out)
* PageRank
* ArticleRank
* Page-to-Article Rank Difference
* Betweenness Centrality
* Local Clustering Coefficient
* Cluster Outlier Score (1.0 - cluster probability)
* Cluster Radius (avg, max)
* Cluster Size
* Node Embedding (PCA 20–35 dims)

### 6.3 Architecture Diagram

![Anomaly Detection Architecture](./AnomalyDetectionArchitecture.svg)
