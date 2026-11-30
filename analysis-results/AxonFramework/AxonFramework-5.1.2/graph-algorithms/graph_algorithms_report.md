---
title: "Graph Algorithms Report"
generated: "2026-11-30"
model_version: "v6.0.0"
dataset: "AxonFramework-5.1.2"
authors: ["JohT/code-graph-analysis-pipeline"]
---

# 📊 Graph Algorithms Report

## 1. Overview

Graph algorithm results from the code graph: centrality, community detection, and node similarity.

- **Centrality** — which nodes (packages, types, artifacts) are most influential
- **Community Detection** — how code units cluster based on dependencies
- **Similarity** — which code units share the most common dependencies (Jaccard)

> **Reading the tables**: Rows are sorted by algorithm score — the **first rows are the most significant**.

## 📚 Table of Contents

1. [Overview](#1-overview)
1. [Centrality](#2-centrality)
1. [Community Detection](#3-community-detection)
1. [Similarity](#4-similarity)

---

## 2. Centrality

High PageRank = depended on by many important nodes. High betweenness = bridge between graph parts.

### 2.1 Top Nodes by PageRank

| nodeLabels | nodeName | pageRankScore |
| --- | --- | --- |
| ["Type","Java","Class","GenericDeclaration"] | org.axonframework.common.TypeReference | 53.88884355019088 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReference$1 | 23.050914895163437 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReference$2 | 23.050914895163437 |
| ["Type","Java","Class","GenericDeclaration"] | org.axonframework.messaging.core.Context$ResourceKey | 22.415779759592745 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 18.587622448669737 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 16.884484613817282 |
| ["Package","Java"] | org.axonframework.common | 11.605407781911774 |
| ["Type","Java","Interface"] | org.axonframework.common.infra.ComponentDescriptor | 11.165464275573267 |
| ["Type","Java","Interface"] | org.axonframework.common.infra.DescribableComponent | 11.04024416277604 |
| ["Type","Java","Interface"] | org.axonframework.conversion.Converter | 10.524578358009311 |

[Full data](./Java_Package/centrality/Package_Centrality_Page_Rank.csv)

### 2.2 Top Nodes by ArticleRank

| nodeLabels | nodeName | articleRankScore |
| --- | --- | --- |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 8.76143753951803 |
| ["Type","Java","Class","GenericDeclaration"] | org.axonframework.messaging.core.Context$ResourceKey | 7.664558490342938 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 7.15846209585333 |
| ["Package","Java"] | org.axonframework.common | 6.034603518270908 |
| ["Type","Java","Class","GenericDeclaration"] | org.axonframework.common.TypeReference | 5.93866390485003 |
| ["Type","Java","Interface"] | org.axonframework.conversion.Converter | 4.531077454325549 |
| ["Package","Java"] | org.axonframework.messaging.core | 4.520396567052293 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Context | 3.2271814483597234 |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageStream | 3.2248654589302514 |
| ["Type","Java","Interface"] | org.axonframework.messaging.eventhandling.EventMessage | 2.7517491051033196 |

[Full data](./Java_Package/centrality/Package_Centrality_Article_Rank.csv)

### 2.3 Top Nodes by Betweenness Centrality

| nodeLabels | nodeName | betweennessScore |
| --- | --- | --- |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageStream | 11352.07135642137 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 9809.049206349211 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 6610.471428571431 |
| ["Type","Java","Record"] | org.axonframework.messaging.core.QualifiedName | 4625.822222222224 |
| ["Type","Java","Class"] | org.axonframework.common.ReflectionUtils | 4488.466666666668 |
| ["Type","Java","Record"] | org.axonframework.messaging.core.MessageType | 4159.611111111112 |
| ["Type","Java","Class","GenericDeclaration"] | org.axonframework.modelling.entity.annotation.AnnotatedEntityMetamodel | 3527.9704545454542 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingLifecycle | 2523.4428571428566 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReflectionUtils | 2054 |
| ["Type","Java","Class","GenericDeclaration"] | org.axonframework.eventsourcing.configuration.SimpleEventSourcedEntityModule | 2006.2623015873016 |

[Full data](./Java_Package/centrality/Package_Centrality_Betweeness.csv)

---

## 3. Community Detection

High community sizes may indicate monolithic modules; many small = well-modularised.

### 3.1 Leiden Communities Overview

| communityId | communitySize |
| --- | --- |
| 1 | 176 |
| 8 | 160 |
| 2 | 143 |
| 3 | 122 |
| 7 | 94 |
| 15 | 86 |
| 6 | 75 |
| 20 | 73 |
| 9 | 57 |
| 4 | 51 |

[Full data](./Java_Package/communities/Package_Communities_Leiden.csv)

### 3.2 Strongly Connected Components (SCC)

Components with more than one member = circular dependencies.

| componentId | componentSize |
| --- | --- |
| 317 | 33 |
| 46 | 20 |
| 851 | 14 |
| 797 | 12 |
| 306 | 12 |
| 858 | 12 |
| 801 | 10 |
| 893 | 9 |
| 515 | 9 |
| 109 | 8 |

[Full data](./Java_Package/communities/Package_Communities_Strongly_Connected_Components.csv)

### 3.3 Weakly Connected Components (WCC)

Weakly connected components identify isolated clusters of code units.

| componentId | componentSize |
| --- | --- |
| 0 | 1304 |
| 2 | 5 |
| 1 | 3 |
| 3 | 2 |

[Full data](./Java_Package/communities/Package_Communities_Weakly_Connected_Components.csv)

### 3.4 Local Clustering Coefficient

How tightly interconnected a node's neighbours are. High = dependencies are also mutually dependent.

> No graph algorithm data available.
> Run `centralityCsv.sh`, `communityCsv.sh`, and `similarityCsv.sh` first to generate the required data.

---

## 4. Similarity

Jaccard similarity: code units sharing common dependencies. High = potential duplication or related functionality.

### 4.1 Top Jaccard Similarity Pairs

| sourceNodeLabels | sourceNodeName | targetNodeLabels | targetNodeName | similarityScore |
| --- | --- | --- | --- | --- |
| ["Type","Java","Enum"] | org.axonframework.update.api.DetectedVulnerabilitySeverity | ["Type","Java","Class"] | org.axonframework.update.detection.KotlinVersion | 1 |
| ["Type","Java","Enum"] | org.axonframework.update.api.DetectedVulnerabilitySeverity | ["Type","Java","Class"] | org.axonframework.update.detection.MachineId | 1 |
| ["Type","Java","Record"] | org.axonframework.update.api.ArtifactAvailableUpgrade | ["Type","Java","Class"] | org.axonframework.update.detection.KotlinVersion | 1 |
| ["Type","Java","Enum"] | org.axonframework.update.api.DetectedVulnerabilitySeverity | ["Type","Java","Class"] | org.axonframework.update.common.DelayedTask | 1 |
| ["Type","Java","Record"] | org.axonframework.update.api.ArtifactAvailableUpgrade | ["Type","Java","Class"] | org.axonframework.update.common.DelayedTask | 1 |
| ["Type","Java","Class"] | org.axonframework.update.configuration.DefaultUsagePropertyProvider | ["Type","Java","Class"] | org.axonframework.update.configuration.CommandLineUsagePropertyProvider | 1 |
| ["Type","Java","Record"] | org.axonframework.update.api.ArtifactAvailableUpgrade | ["Type","Java","Class"] | org.axonframework.update.detection.MachineId | 1 |
| ["Type","Java","Class"] | org.axonframework.update.detection.TestEnvironmentDetector | ["Type","Java","Class"] | org.axonframework.update.detection.KotlinVersion | 1 |
| ["Type","Java","Record"] | org.axonframework.update.api.Artifact | ["Type","Java","Class"] | org.axonframework.update.detection.KotlinVersion | 1 |
| ["Type","Java","Record"] | org.axonframework.update.api.Artifact | ["Type","Java","Class"] | org.axonframework.update.common.DelayedTask | 1 |

[Full data](./Java_Package/similarity/Package_Similarity.csv)
