---
title: "Anomaly Detection Report"
generated: "2026-12-27"
model_version: "v6.0.7"
dataset: "AxonFramework-5.4.3"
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
| 1655 | 74 | 18 | 6 |

### 1.2 Overview of Analyzed Structures

| Abstraction Level | Units | Anomalies | Bridges | Outliers |
| --- | --- | --- | --- | --- |
| Type,Java,Interface | 430 | 36 | 1 | 0 |
| Type,Java,Class | 858 | 21 | 7 | 0 |
| Package,Java | 172 | 8 | 8 | 6 |
| Type,Java,Annotation | 47 | 4 | 2 | 0 |
| Type,Java,Record | 77 | 3 | 0 | 0 |
| Type,Java,Class,Throwable | 43 | 2 | 0 | 0 |
| Type,Java,Enum | 18 | 0 | 0 | 0 |
| Artifact,Jar,Archive,Zip,Java | 10 | 0 | 0 | 0 |

### 1.3 Overview Charts

#### Treemap Charts

![JavaTreemap1AverageAnomalyScorePerDirectory](./JavaTreemap1AverageAnomalyScorePerDirectory.svg)

![JavaTreemap2ArchetypesOverviewPerDirectory](./JavaTreemap2ArchetypesOverviewPerDirectory.svg)

![JavaTreemap3ArchetypeBridgePerDirectory](./JavaTreemap3ArchetypeBridgePerDirectory.svg)

![JavaTreemap4ArchetypeOutlierPerDirectory](./JavaTreemap4ArchetypeOutlierPerDirectory.svg)

---

## 2. Deep Dives by Abstraction Level

Each abstraction level includes anomaly statistics, SHAP feature importance, archetype distribution, and example anomalies.

### 2.1 Java Package

#### Anomaly Results

##### Total anomalies

| Anomalies | Bridges | Outliers | CodeUnits | Dependencies | GraphDensity |
| --- | --- | --- | --- | --- | --- |
| 8 | 8 | 6 | 142 | 1942 | 0.096993 |

##### Top global contributing features (via SHAP)

| Feature | Mean absolute SHAP value |
| --- | --- |
| *Node embeddings aggregated* | 0.035565 |
| pageToArticleRankDifference | 0.018494 |
| pageRank | 0.012238 |
| incomingDependencies | 0.009752 |
| articleRank | 0.008197 |
| topologicalComponentLayer | 0.007473 |
| localClusteringCoefficient | 0.006686 |
| degree | 0.004678 |
| nodeEmbeddingPCA_10 | 0.004068 |
| nodeEmbeddingPCA_12 | 0.003500 |
| nodeEmbeddingPCA_19 | 0.003208 |

#### Archetype Distribution

| Archetype | Count | Max. Score | Model Status | Examples |
| --- | --- | --- | --- | --- |
| Bridge | 8 | 0.0328 | Anomalous | org.axonframework.messaging.core, org.axonframework.common.annotation, org.axonframework.common.util |
| Outlier | 2 | 0.0291 | Anomalous | org.axonframework.common.annotation, org.axonframework.conversion |
| Outlier | 4 | -0.0456 | Typical | org.axonframework.common.nullability, org.axonframework.eventsourcing.tracing.configuration, org.axonframework.eventsourcing.configuration |

#### Top anomalies with their local contributing features (via SHAP)

| Name | Contained in | Anomaly Score | Archetypes | Top Feature 1 | Top Feature 1 SHAP | Top Feature 2 | Top Feature 2 SHAP | Top Feature 3 | Top Feature 3 SHAP | Model Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| org.axonframework.messaging.core | axon-messaging-5.4.3.jar | 0.0328 | Bridge, Outlier | pageToArticleRankDifference | -0.1894 | pageRank | -0.1617 | articleRank | -0.1202 | Anomalous |
| org.axonframework.common.annotation | axon-common-5.4.3.jar | 0.0291 | Outlier, Bridge | pageToArticleRankDifference | -0.1776 | pageRank | -0.1501 | articleRank | -0.0943 | Anomalous |
| org.axonframework.common.util | axon-common-5.4.3.jar | 0.0181 | Bridge, Outlier | nodeEmbeddingPCA_10 | -0.1393 | nodeEmbeddingPCA_6 | -0.0604 | nodeEmbeddingPCA_11 | -0.0559 | Anomalous |
| org.axonframework.conversion | axon-conversion-5.4.3.jar | 0.0177 | Outlier, Bridge | pageToArticleRankDifference | -0.1662 | pageRank | -0.1326 | articleRank | -0.0871 | Anomalous |
| org.axonframework.messaging.core.annotation | axon-messaging-5.4.3.jar | 0.0141 | Bridge, Outlier | pageToArticleRankDifference | -0.113 | betweenness | -0.0981 | nodeEmbeddingPCA_19 | -0.0919 | Anomalous |
| org.axonframework.common.io | axon-common-5.4.3.jar | 0.0097 | Bridge, Outlier | nodeEmbeddingPCA_10 | -0.1113 | pageToArticleRankDifference | -0.0847 | topologicalComponentLayer | -0.0615 | Anomalous |
| org.axonframework.common | axon-common-5.4.3.jar | 0.00030 | Bridge, Outlier | pageToArticleRankDifference | -0.1894 | pageRank | -0.168 | articleRank | -0.1223 | Anomalous |
| io.axoniq.framework.axonserver.connector.api | axon-server-connector-5.4.3.jar | 0.00020 | Bridge, Outlier | incomingDependencies | -0.0979 | pageToArticleRankDifference | -0.0972 | degree | -0.0609 | Anomalous |

#### Visualizations

##### Anomalies

![Anomalies](./Java_Package/Anomalies.svg)

##### Global feature importance SHAP summary plots

![Anomaly feature importance explained (global)](./Java_Package/Anomaly_feature_importance_explained.svg)

##### Feature dependence plots for top important features

![Anomaly feature dependence explained (global)](./Java_Package/Anomaly_feature_dependence_explained.svg)

---

##### Local SHAP Force Plots – Top 6 Anomalies

![Top 1 anomaly - local feature importance](./Java_Package/Anomaly_1_shap_explanation.svg)
![Top 2 anomaly - local feature importance](./Java_Package/Anomaly_2_shap_explanation.svg)
![Top 3 anomaly - local feature importance](./Java_Package/Anomaly_3_shap_explanation.svg)
![Top 4 anomaly - local feature importance](./Java_Package/Anomaly_4_shap_explanation.svg)
![Top 5 anomaly - local feature importance](./Java_Package/Anomaly_5_shap_explanation.svg)
![Top 6 anomaly - local feature importance](./Java_Package/Anomaly_6_shap_explanation.svg)

---

##### Cluster Diagnostics

![Cluster Overall](./Java_Package/Clusters_Overall.svg)

---



##### Cluster Membership Strength

![Cluster probabilities](./Java_Package/Cluster_probabilities.svg)

---

##### Cluster Noise and Bridge Analysis

![Cluster Noise: Highly central and popular](./Java_Package/ClusterNoise_highly_central_and_popular.svg)
![Cluster Noise: Poorly integrated bridges](./Java_Package/ClusterNoise_poorly_integrated_bridges.svg)
![Cluster Noise: Role inverted bridges](./Java_Package/ClusterNoise_role_inverted_bridges.svg)

---

##### Feature Distributions

![Betweenness Centrality Distribution](./Java_Package/BetweennessCentrality_distribution.svg)
![Clustering coefficient distribution](./Java_Package/ClusteringCoefficient_distribution.svg)
![PageRank minus ArticleRank distribution](./Java_Package/PageRank_Minus_ArticleRank_Distribution.svg)

---

##### Feature Relationships

![Clustering coefficient versus PageRank](./Java_Package/ClusteringCoefficient_versus_PageRank.svg)

---

#### Graph Visualizations

##### TopBridge Graph Visualizations

![TopBridge 1](./Java_Package/GraphVisualizations/TopBridge1.svg)

![TopBridge 2](./Java_Package/GraphVisualizations/TopBridge2.svg)

![TopBridge 3](./Java_Package/GraphVisualizations/TopBridge3.svg)

![TopBridge 4](./Java_Package/GraphVisualizations/TopBridge4.svg)

![TopBridge 5](./Java_Package/GraphVisualizations/TopBridge5.svg)

---

##### TopOutlier Graph Visualizations

![TopOutlier 1](./Java_Package/GraphVisualizations/TopOutlier1.svg)

![TopOutlier 2](./Java_Package/GraphVisualizations/TopOutlier2.svg)

![TopOutlier 3](./Java_Package/GraphVisualizations/TopOutlier3.svg)

![TopOutlier 4](./Java_Package/GraphVisualizations/TopOutlier4.svg)

![TopOutlier 5](./Java_Package/GraphVisualizations/TopOutlier5.svg)

--

### 2.2 Java Type

#### Anomaly Results

##### Total anomalies

| Anomalies | Bridges | Outliers | CodeUnits | Dependencies | GraphDensity |
| --- | --- | --- | --- | --- | --- |
| 66 | 10 | 0 | 1317 | 13384 | 0.007722 |

##### Top global contributing features (via SHAP)

| Feature | Mean absolute SHAP value |
| --- | --- |
| *Node embeddings aggregated* | 0.036119 |
| pageRank | 0.016481 |
| articleRank | 0.014508 |
| pageToArticleRankDifference | 0.012728 |
| incomingDependencies | 0.009106 |
| degree | 0.006672 |
| topologicalComponentLayer | 0.004332 |
| betweenness | 0.003292 |
| nodeEmbeddingPCA_27 | 0.002894 |
| nodeEmbeddingPCA_22 | 0.002122 |
| nodeEmbeddingPCA_23 | 0.002005 |

#### Archetype Distribution

| Archetype | Count | Max. Score | Model Status | Examples |
| --- | --- | --- | --- | --- |
| Bridge | 10 | 0.0294 | Anomalous | org.axonframework.test.util.MessageMonitorReport$Report, org.axonframework.test.util.RecordingMessageMonitor$1, io.axoniq.framework.springboot.autoconfig.DeadLetterQueueAutoConfiguration |

#### Top anomalies with their local contributing features (via SHAP)

| Name | Contained in | Anomaly Score | Archetypes | Top Feature 1 | Top Feature 1 SHAP | Top Feature 2 | Top Feature 2 SHAP | Top Feature 3 | Top Feature 3 SHAP | Model Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| org.axonframework.messaging.core.unitofwork.ProcessingContext | axon-messaging-5.4.3.jar | 0.1458 | Bridge, Outlier | pageRank | -0.2244 | articleRank | -0.1988 | pageToArticleRankDifference | -0.1733 | Anomalous |
| org.axonframework.messaging.core.Message | axon-messaging-5.4.3.jar | 0.1193 | Bridge, Outlier | pageRank | -0.2235 | articleRank | -0.1949 | pageToArticleRankDifference | -0.1719 | Anomalous |
| org.axonframework.messaging.core.MessageStream | axon-messaging-5.4.3.jar | 0.1136 | Bridge, Outlier | articleRank | -0.2246 | pageRank | -0.2188 | incomingDependencies | -0.1521 | Anomalous |
| org.axonframework.common.TypeReference | axon-common-5.4.3.jar | 0.102 | Bridge, Outlier | pageRank | -0.2216 | articleRank | -0.1927 | pageToArticleRankDifference | -0.1762 | Anomalous |
| org.axonframework.messaging.core.Context$ResourceKey | axon-messaging-5.4.3.jar | 0.0823 | Bridge, Outlier | pageRank | -0.2378 | articleRank | -0.2094 | pageToArticleRankDifference | -0.1935 | Anomalous |
| org.axonframework.common.annotation.Internal | axon-common-5.4.3.jar | 0.0819 | Bridge, Outlier | pageRank | -0.2348 | articleRank | -0.2098 | pageToArticleRankDifference | -0.1859 | Anomalous |
| org.axonframework.messaging.eventhandling.EventMessage | axon-messaging-5.4.3.jar | 0.0785 | Bridge, Outlier | articleRank | -0.2384 | pageRank | -0.194 | incomingDependencies | -0.16 | Anomalous |
| org.axonframework.messaging.core.QualifiedName | axon-messaging-5.4.3.jar | 0.0688 | Bridge, Outlier | articleRank | -0.2287 | pageRank | -0.1847 | incomingDependencies | -0.1478 | Anomalous |
| org.axonframework.conversion.Converter | axon-conversion-5.4.3.jar | 0.0683 | Bridge, Outlier | pageRank | -0.2261 | articleRank | -0.2132 | pageToArticleRankDifference | -0.1702 | Anomalous |
| org.axonframework.common.configuration.Configuration | axon-common-5.4.3.jar | 0.0674 | Bridge, Outlier | pageRank | -0.2308 | articleRank | -0.2134 | pageToArticleRankDifference | -0.1721 | Anomalous |
| org.axonframework.common.TypeReflectionUtils$VarMap | axon-common-5.4.3.jar | 0.0645 | Bridge, Outlier | pageRank | -0.286 | pageToArticleRankDifference | -0.2607 | nodeEmbeddingPCA_27 | -0.1587 | Anomalous |
| org.axonframework.common.TypeReflectionUtils | axon-common-5.4.3.jar | 0.0643 | Bridge, Outlier | pageRank | -0.2549 | pageToArticleRankDifference | -0.2323 | nodeEmbeddingPCA_27 | -0.1552 | Anomalous |
| org.axonframework.common.AxonException | axon-common-5.4.3.jar | 0.0612 | Bridge, Outlier | pageRank | -0.2981 | pageToArticleRankDifference | -0.2391 | articleRank | -0.2303 | Anomalous |
| org.axonframework.common.infra.ComponentDescriptor | axon-common-5.4.3.jar | 0.0585 | Bridge, Outlier | pageRank | -0.2358 | articleRank | -0.2116 | pageToArticleRankDifference | -0.1923 | Anomalous |
| org.axonframework.messaging.core.Context | axon-messaging-5.4.3.jar | 0.0562 | Bridge, Outlier | pageRank | -0.281 | articleRank | -0.2444 | pageToArticleRankDifference | -0.2144 | Anomalous |
| org.axonframework.messaging.core.Metadata | axon-messaging-5.4.3.jar | 0.0555 | Bridge, Outlier | pageRank | -0.2327 | articleRank | -0.2047 | pageToArticleRankDifference | -0.1908 | Anomalous |
| org.axonframework.common.AxonNonTransientException | axon-common-5.4.3.jar | 0.0484 | Bridge, Outlier | pageRank | -0.2887 | articleRank | -0.2337 | pageToArticleRankDifference | -0.2315 | Anomalous |
| org.axonframework.common.infra.DescribableComponent | axon-common-5.4.3.jar | 0.0474 | Bridge, Outlier | pageRank | -0.23 | articleRank | -0.2064 | pageToArticleRankDifference | -0.1789 | Anomalous |
| org.axonframework.messaging.core.MessageType | axon-messaging-5.4.3.jar | 0.0467 | Bridge, Outlier | articleRank | -0.2496 | incomingDependencies | -0.1672 | pageRank | -0.1453 | Anomalous |
| org.axonframework.common.TypeReflectionUtils$VarMap$ParameterizedTypeImpl | axon-common-5.4.3.jar | 0.0461 | Bridge, Outlier | pageRank | -0.272 | pageToArticleRankDifference | -0.2571 | nodeEmbeddingPCA_27 | -0.1739 | Anomalous |

#### Visualizations

##### Anomalies

![Anomalies](./Java_Type/Anomalies.svg)

##### Global feature importance SHAP summary plots

![Anomaly feature importance explained (global)](./Java_Type/Anomaly_feature_importance_explained.svg)

##### Feature dependence plots for top important features

![Anomaly feature dependence explained (global)](./Java_Type/Anomaly_feature_dependence_explained.svg)

---

##### Local SHAP Force Plots – Top 6 Anomalies

![Top 1 anomaly - local feature importance](./Java_Type/Anomaly_1_shap_explanation.svg)
![Top 2 anomaly - local feature importance](./Java_Type/Anomaly_2_shap_explanation.svg)
![Top 3 anomaly - local feature importance](./Java_Type/Anomaly_3_shap_explanation.svg)
![Top 4 anomaly - local feature importance](./Java_Type/Anomaly_4_shap_explanation.svg)
![Top 5 anomaly - local feature importance](./Java_Type/Anomaly_5_shap_explanation.svg)
![Top 6 anomaly - local feature importance](./Java_Type/Anomaly_6_shap_explanation.svg)

---



##### Cluster Diagnostics

![Clusters largest average radius](./Java_Type/Clusters_largest_average_radius.svg)
![Clusters largest max radius](./Java_Type/Clusters_largest_max_radius.svg)
![Clusters largest size](./Java_Type/Clusters_largest_size.svg)

---

##### Cluster Membership Strength

![Cluster probabilities](./Java_Type/Cluster_probabilities.svg)

---

##### Cluster Noise and Bridge Analysis

![Cluster Noise: Highly central and popular](./Java_Type/ClusterNoise_highly_central_and_popular.svg)
![Cluster Noise: Poorly integrated bridges](./Java_Type/ClusterNoise_poorly_integrated_bridges.svg)
![Cluster Noise: Role inverted bridges](./Java_Type/ClusterNoise_role_inverted_bridges.svg)

---

##### Feature Distributions

![Betweenness Centrality Distribution](./Java_Type/BetweennessCentrality_distribution.svg)
![Clustering coefficient distribution](./Java_Type/ClusteringCoefficient_distribution.svg)
![PageRank minus ArticleRank distribution](./Java_Type/PageRank_Minus_ArticleRank_Distribution.svg)

---

##### Feature Relationships

![Clustering coefficient versus PageRank](./Java_Type/ClusteringCoefficient_versus_PageRank.svg)

---

#### Graph Visualizations

##### TopBridge Graph Visualizations

![TopBridge 1](./Java_Type/GraphVisualizations/TopBridge1.svg)

![TopBridge 2](./Java_Type/GraphVisualizations/TopBridge2.svg)

![TopBridge 3](./Java_Type/GraphVisualizations/TopBridge3.svg)

![TopBridge 4](./Java_Type/GraphVisualizations/TopBridge4.svg)

![TopBridge 5](./Java_Type/GraphVisualizations/TopBridge5.svg)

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
