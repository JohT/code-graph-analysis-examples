---
title: "Anomaly Detection Report"
generated: "2026-12-15"
model_version: "v6.0.5"
dataset: "react-router-scip-8.5.3"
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
| 4907 | 95 | 10 | 10 |

### 1.2 Overview of Analyzed Structures

| Abstraction Level | Units | Anomalies | Bridges | Outliers |
| --- | --- | --- | --- | --- |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexTypeAlias,_SemanticCodeIndexTypeAlias | 193 | 29 | 2 | 2 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | 534 | 23 | 8 | 5 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexInterface | 106 | 23 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | 778 | 18 | 0 | 3 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexMethod,SemanticCodeIndexInternalExecutable | 64 | 1 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexClass | 15 | 1 | 0 | 0 |
| SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 2111 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalFile | 433 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | 422 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexModule | 124 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexArtifact | 124 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexEnum | 3 | 0 | 0 | 0 |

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
| 95 | 10 | 10 | 1889 | 11330 | 0.003177 |

##### Top global contributing features (via SHAP)

| Feature | Mean absolute SHAP value |
| --- | --- |
| *Node embeddings aggregated* | 0.049592 |
| pageToArticleRankDifference | 0.016047 |
| pageRank | 0.013534 |
| articleRank | 0.009814 |
| betweenness | 0.005204 |
| stronglyConnectedComponentSizeRatio | 0.004318 |
| incomingDependencies | 0.003714 |
| abstractness | 0.003117 |
| nodeEmbeddingPCA_31 | 0.002928 |
| nodeEmbeddingPCA_23 | 0.002841 |
| nodeEmbeddingPCA_16 | 0.002645 |

#### Archetype Distribution

| Archetype | Count | Max. Score | Model Status | Examples |
| --- | --- | --- | --- | --- |
| Bridge | 10 | 0.0175 | Anomalous | getOrSetFromCache, getExportDependencies, RequestHandler |
| Outlier | 2 | 0.0221 | Anomalous | FormEncType, getSession |
| Outlier | 8 | -0.0002 | Typical | params.ts, paramsType, FetcherStates |

#### Top anomalies with their local contributing features (via SHAP)

| Name | Contained in | Anomaly Score | Archetypes | Top Feature 1 | Top Feature 1 SHAP | Top Feature 2 | Top Feature 2 SHAP | Top Feature 3 | Top Feature 3 SHAP | Model Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DataRouteObject | react-router | 0.0822 | Bridge, Outlier | pageToArticleRankDifference | -0.2636 | pageRank | -0.2595 | articleRank | -0.1951 | Anomalous |
| RouteManifestEntry | @react-router/dev | 0.0795 | Bridge, Outlier | pageToArticleRankDifference | -0.2933 | pageRank | -0.2689 | articleRank | -0.2 | Anomalous |
| ResolvedReactRouterConfig | @react-router/dev | 0.077 | Bridge, Outlier | pageToArticleRankDifference | -0.2708 | pageRank | -0.2448 | articleRank | -0.1815 | Anomalous |
| RouteObject | react-router | 0.0719 | Bridge, Outlier | pageToArticleRankDifference | -0.269 | pageRank | -0.26 | articleRank | -0.2035 | Anomalous |
| Path | react-router | 0.066 | Bridge, Outlier | pageToArticleRankDifference | -0.2675 | pageRank | -0.258 | articleRank | -0.1835 | Anomalous |
| RouterContext | react-router | 0.065 | Bridge, Outlier | pageToArticleRankDifference | -0.2832 | pageRank | -0.2629 | articleRank | -0.1228 | Anomalous |
| LoaderFunctionArgs | react-router | 0.0624 | Bridge, Outlier | pageToArticleRankDifference | -0.284 | pageRank | -0.2646 | articleRank | -0.1778 | Anomalous |
| utils.ts | react-router | 0.0572 | Bridge, Outlier | betweenness | -0.3804 | stronglyConnectedComponentSizeRatio | -0.1601 | articleRank | -0.0632 | Anomalous |
| ReactRouterConfig | @react-router/dev | 0.0487 | Bridge, Outlier | pageToArticleRankDifference | -0.2537 | pageRank | -0.2192 | articleRank | -0.1169 | Anomalous |
| router.ts | react-router | 0.0471 | Bridge, Outlier | betweenness | -0.4364 | stronglyConnectedComponentSizeRatio | -0.1851 | degree | -0.0367 | Anomalous |
| logAndExec | react-router-scripts | 0.046 | Bridge, Outlier | pageToArticleRankDifference | -0.2921 | pageRank | -0.267 | articleRank | -0.1925 | Anomalous |
| RequestListenerOptions | @react-router/node | 0.0431 | Bridge, Outlier | nodeEmbeddingPCA_23 | -0.1655 | nodeEmbeddingPCA_14 | -0.1489 | nodeEmbeddingPCA_20 | -0.129 | Anomalous |
| Router | react-router | 0.0431 | Bridge, Outlier | articleRank | -0.1868 | betweenness | -0.1666 | pageRank | -0.1508 | Anomalous |
| HtmlLinkDescriptor | react-router | 0.0418 | Bridge, Outlier | pageToArticleRankDifference | -0.2774 | pageRank | -0.2428 | articleRank | -0.0602 | Anomalous |
| escapeAttribute | react-router | 0.0399 | Bridge, Outlier | nodeEmbeddingPCA_31 | -0.136 | nodeEmbeddingPCA_27 | -0.1061 | nodeEmbeddingPCA_32 | -0.0995 | Anomalous |
| babel.ts | @react-router/dev | 0.0394 | Bridge, Outlier | pageToArticleRankDifference | -0.2889 | pageRank | -0.2734 | articleRank | -0.2049 | Anomalous |
| ClientLoaderFunction | react-router | 0.0389 | Bridge, Outlier | pageToArticleRankDifference | -0.0942 | topologicalComponentLayer | -0.0876 | pageRank | -0.0808 | Anomalous |
| instrumentation.ts | react-router | 0.0379 | Bridge, Outlier | betweenness | -0.4886 | stronglyConnectedComponentSizeRatio | -0.1703 | nodeEmbeddingPCA_2 | -0.02 | Anomalous |
| Location | react-router | 0.037 | Bridge, Outlier | pageToArticleRankDifference | -0.2819 | pageRank | -0.2734 | articleRank | -0.198 | Anomalous |
| Context | @react-router/dev | 0.0362 | Bridge, Outlier | nodeEmbeddingPCA_31 | -0.0839 | articleRank | -0.0734 | nodeEmbeddingPCA_29 | -0.0666 | Anomalous |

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

![Cluster Overall](./SCIP_SemanticCodeIndexInternalSymbol/Clusters_Overall.svg)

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

### 2.2 SCIP SemanticCodeIndexModule

#### Anomaly Results

##### Total anomalies

| Anomalies | Bridges | Outliers | CodeUnits | Dependencies | GraphDensity |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 55 | 178 | 0.059933 |

##### Top global contributing features (via SHAP)

⚠️ _No anomaly detection and SHAP data available for this level (model skipped or insufficient samples)._

#### Archetype Distribution

⚠️ _No anomaly detection and SHAP data available for this level (model skipped or insufficient samples)._

#### Top anomalies with their local contributing features (via SHAP)

⚠️ _No anomaly detection and SHAP data available for this level (model skipped or insufficient samples)._

#### Visualizations



##### Cluster Diagnostics

![Cluster Overall](./SCIP_SemanticCodeIndexModule/Clusters_Overall.svg)

---



##### Cluster Membership Strength

![Cluster probabilities](./SCIP_SemanticCodeIndexModule/Cluster_probabilities.svg)

---

##### Cluster Noise and Bridge Analysis

![Cluster Noise: Highly central and popular](./SCIP_SemanticCodeIndexModule/ClusterNoise_highly_central_and_popular.svg)
![Cluster Noise: Poorly integrated bridges](./SCIP_SemanticCodeIndexModule/ClusterNoise_poorly_integrated_bridges.svg)
![Cluster Noise: Role inverted bridges](./SCIP_SemanticCodeIndexModule/ClusterNoise_role_inverted_bridges.svg)

---

##### Feature Distributions

![Betweenness Centrality Distribution](./SCIP_SemanticCodeIndexModule/BetweennessCentrality_distribution.svg)
![Clustering coefficient distribution](./SCIP_SemanticCodeIndexModule/ClusteringCoefficient_distribution.svg)
![PageRank minus ArticleRank distribution](./SCIP_SemanticCodeIndexModule/PageRank_Minus_ArticleRank_Distribution.svg)

---

##### Feature Relationships

![Clustering coefficient versus PageRank](./SCIP_SemanticCodeIndexModule/ClusteringCoefficient_versus_PageRank.svg)

---

⚠️ _No anomaly detection graph visualizations for this level._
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
