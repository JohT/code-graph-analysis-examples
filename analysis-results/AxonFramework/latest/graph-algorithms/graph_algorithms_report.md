---
title: "Graph Algorithms Report"
generated: "2026-12-24"
model_version: "v6.0.6"
dataset: "AxonFramework-5.4.3"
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
| ["Type","Java","Class","GenericDeclaration"] | org.axonframework.common.TypeReference | 38.090349549084095 |
| ["Type","Java","Class","GenericDeclaration"] | org.axonframework.messaging.core.Context$ResourceKey | 25.674421957665636 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReflectionUtils$VarMap | 20.631265141318156 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 20.357220632011398 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 18.28502751070223 |
| ["Package","Java"] | org.axonframework.common | 13.258682052589506 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReference$2 | 13.100708317596787 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReference$1 | 13.100708317596787 |
| ["Type","Java","Interface"] | org.axonframework.common.infra.ComponentDescriptor | 11.491984072991372 |
| ["Type","Java","Interface"] | org.axonframework.common.infra.DescribableComponent | 11.12334195227017 |

[Full data](./Java_Package/centrality/Package_Centrality_Page_Rank.csv)

### 2.2 Top Nodes by ArticleRank

| nodeLabels | nodeName | articleRankScore |
| --- | --- | --- |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 8.85860912477735 |
| ["Type","Java","Class","GenericDeclaration"] | org.axonframework.messaging.core.Context$ResourceKey | 8.599065126241097 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 8.409377448271735 |
| ["Package","Java"] | org.axonframework.common | 6.689955524278912 |
| ["Type","Java","Class","GenericDeclaration"] | org.axonframework.common.TypeReference | 6.038256841784751 |
| ["Package","Java"] | org.axonframework.messaging.core | 4.968935709351347 |
| ["Type","Java","Interface"] | org.axonframework.conversion.Converter | 4.538708694360082 |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageStream | 4.06619178833416 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Context | 3.564048395250164 |
| ["Type","Java","Interface"] | org.axonframework.common.configuration.Configuration | 3.1103108719575667 |

[Full data](./Java_Package/centrality/Package_Centrality_Article_Rank.csv)

### 2.3 Top Nodes by Betweenness Centrality

| nodeLabels | nodeName | betweennessScore |
| --- | --- | --- |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageStream | 15455.819738594733 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 10090.650099900104 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 7256.582936507941 |
| ["Type","Java","Record"] | org.axonframework.messaging.core.MessageType | 4124.316666666667 |
| ["Type","Java","Record"] | org.axonframework.messaging.core.QualifiedName | 4022.8761904761905 |
| ["Type","Java","Class","GenericDeclaration"] | org.axonframework.common.TypeReference | 3896.0071428571428 |
| ["Type","Java","Class"] | org.axonframework.common.ReflectionUtils | 3185.1761904761906 |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.modelling.entity.EntityMetamodel | 3074.281349206348 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.VersionedType | 2753.316666666667 |
| ["Type","Java","Class","GenericDeclaration"] | org.axonframework.modelling.entity.annotation.AnnotatedEntityMetamodel | 2738.683333333334 |

[Full data](./Java_Package/centrality/Package_Centrality_Betweeness.csv)

---

## 3. Community Detection

High community sizes may indicate monolithic modules; many small = well-modularised.

### 3.1 Leiden Communities Overview

| communityId | communitySize |
| --- | --- |
| 3 | 228 |
| 2 | 164 |
| 4 | 136 |
| 5 | 129 |
| 12 | 113 |
| 1 | 106 |
| 10 | 101 |
| 8 | 78 |
| 7 | 75 |
| 6 | 74 |

[Full data](./Java_Package/communities/Package_Communities_Leiden.csv)

### 3.2 Strongly Connected Components (SCC)

Components with more than one member = circular dependencies.

| componentId | componentSize |
| --- | --- |
| 26 | 39 |
| 9 | 21 |
| 942 | 16 |
| 917 | 12 |
| 778 | 12 |
| 971 | 12 |
| 782 | 10 |
| 995 | 9 |
| 245 | 9 |
| 741 | 8 |

[Full data](./Java_Package/communities/Package_Communities_Strongly_Connected_Components.csv)

### 3.3 Weakly Connected Components (WCC)

Weakly connected components identify isolated clusters of code units.

| componentId | componentSize |
| --- | --- |
| 0 | 1459 |
| 1 | 5 |
| 3 | 3 |
| 2 | 2 |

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
| ["Type","Java","Class"] | org.axonframework.update.configuration.DefaultUsagePropertyProvider | ["Type","Java","Class"] | org.axonframework.update.configuration.CommandLineUsagePropertyProvider | 1 |
| ["Type","Java","Record"] | org.axonframework.update.api.Artifact | ["Type","Java","Class"] | org.axonframework.update.detection.MachineId | 1 |
| ["Type","Java","Class"] | org.axonframework.update.detection.TestEnvironmentDetector | ["Type","Java","Class"] | org.axonframework.update.detection.MachineId | 1 |
| ["Type","Java","Class"] | org.axonframework.update.detection.TestEnvironmentDetector | ["Type","Java","Class"] | org.axonframework.update.detection.KotlinVersion | 1 |
| ["Type","Java","Class"] | org.axonframework.update.detection.KotlinVersion | ["Type","Java","Class"] | org.axonframework.update.detection.TestEnvironmentDetector | 1 |
| ["Type","Java","Class"] | org.axonframework.update.configuration.CommandLineUsagePropertyProvider | ["Type","Java","Class"] | org.axonframework.update.configuration.DefaultUsagePropertyProvider | 1 |
| ["Package","Java"] | org.axonframework.common.caching | ["Package","Java"] | org.axonframework.common.digest | 1 |
| ["Type","Java","Class"] | org.axonframework.update.common.DelayedTask | ["Type","Java","Class"] | org.axonframework.update.detection.TestEnvironmentDetector | 1 |
| ["Type","Java","Class"] | org.axonframework.update.detection.MachineId | ["Type","Java","Class"] | org.axonframework.update.common.DelayedTask | 1 |
| ["Type","Java","Class"] | org.axonframework.update.detection.TestEnvironmentDetector | ["Type","Java","Class"] | org.axonframework.update.common.DelayedTask | 1 |

[Full data](./Java_Package/similarity/Package_Similarity.csv)
