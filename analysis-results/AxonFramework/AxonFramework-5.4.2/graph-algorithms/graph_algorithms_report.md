---
title: "Graph Algorithms Report"
generated: "2026-12-01"
model_version: "v6.0.0"
dataset: "AxonFramework-5.4.2"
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
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.common.TypeReference | 38.1067562581865 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.messaging.core.Context$ResourceKey | 25.695315350029492 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReflectionUtils$VarMap | 20.61057060483179 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 20.373970759587547 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 18.310239667997774 |
| ["Package","Java"] | org.axonframework.common | 13.242623340767226 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReference$1 | 13.106286591971658 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReference$2 | 13.106286591971658 |
| ["Type","Java","Interface"] | org.axonframework.common.infra.ComponentDescriptor | 11.531595429308192 |
| ["Type","Java","Interface"] | org.axonframework.common.infra.DescribableComponent | 11.158058267108016 |

[Full data](./Java_Package/centrality/Package_Centrality_Page_Rank.csv)

### 2.2 Top Nodes by ArticleRank

| nodeLabels | nodeName | articleRankScore |
| --- | --- | --- |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 8.864751103955781 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.messaging.core.Context$ResourceKey | 8.615161154650975 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 8.42690882946384 |
| ["Package","Java"] | org.axonframework.common | 6.646921463952659 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.common.TypeReference | 6.05317208588581 |
| ["Package","Java"] | org.axonframework.messaging.core | 4.848987088330844 |
| ["Type","Java","Interface"] | org.axonframework.conversion.Converter | 4.557143248971823 |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageStream | 4.052488035081977 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Context | 3.576399830089832 |
| ["Type","Java","Interface"] | org.axonframework.common.configuration.Configuration | 3.1140162375751284 |

[Full data](./Java_Package/centrality/Package_Centrality_Article_Rank.csv)

### 2.3 Top Nodes by Betweenness Centrality

| nodeLabels | nodeName | betweennessScore |
| --- | --- | --- |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageStream | 15653.060173160175 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 10307.230519480518 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 7232.1019841269845 |
| ["Type","Java","Record"] | org.axonframework.messaging.core.MessageType | 4721.283333333333 |
| ["Type","Java","Record"] | org.axonframework.messaging.core.QualifiedName | 4520.5428571428565 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.common.TypeReference | 3570.407142857143 |
| ["Type","Java","Class"] | org.axonframework.common.ReflectionUtils | 3557.409523809524 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.VersionedType | 3335.7833333333338 |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.modelling.entity.EntityMetamodel | 3060.6075396825395 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.modelling.entity.annotation.AnnotatedEntityMetamodel | 2701.0166666666664 |

[Full data](./Java_Package/centrality/Package_Centrality_Betweeness.csv)

---

## 3. Community Detection

High community sizes may indicate monolithic modules; many small = well-modularised.

### 3.1 Leiden Communities Overview

| communityId | communitySize |
| --- | --- |
| 2 | 212 |
| 0 | 159 |
| 3 | 152 |
| 4 | 148 |
| 1 | 109 |
| 10 | 102 |
| 5 | 94 |
| 8 | 94 |
| 17 | 67 |
| 9 | 64 |

[Full data](./Java_Package/communities/Package_Communities_Leiden.csv)

### 3.2 Strongly Connected Components (SCC)

Components with more than one member = circular dependencies.

| componentId | componentSize |
| --- | --- |
| 10 | 39 |
| 3 | 21 |
| 670 | 16 |
| 679 | 12 |
| 907 | 12 |
| 912 | 12 |
| 915 | 10 |
| 723 | 9 |
| 222 | 9 |
| 89 | 8 |

[Full data](./Java_Package/communities/Package_Communities_Strongly_Connected_Components.csv)

### 3.3 Weakly Connected Components (WCC)

Weakly connected components identify isolated clusters of code units.

| componentId | componentSize |
| --- | --- |
| 0 | 1456 |
| 1 | 5 |
| 2 | 3 |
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
| ["Type","Java","Interface"] | org.axonframework.messaging.core.ResultMessage | ["Type","Java","Interface"] | org.axonframework.messaging.eventhandling.EventMessage | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.ResultMessage | ["Type","Java","Interface"] | org.axonframework.messaging.queryhandling.QueryMessage | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.queryhandling.QueryMessage | ["Type","Java","Interface"] | org.axonframework.messaging.eventhandling.EventMessage | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.commandhandling.CommandMessage | ["Type","Java","Interface"] | org.axonframework.messaging.queryhandling.QueryMessage | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.queryhandling.QueryMessage | ["Type","Java","Interface"] | org.axonframework.messaging.core.ResultMessage | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.commandhandling.CommandMessage | ["Type","Java","Interface"] | org.axonframework.messaging.core.ResultMessage | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.eventhandling.EventMessage | ["Type","Java","Interface"] | org.axonframework.messaging.core.ResultMessage | 1 |
| ["Package","Java"] | org.axonframework.update.configuration | ["Package","Java"] | org.axonframework.update.api | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.commandhandling.CommandMessage | ["Type","Java","Interface"] | org.axonframework.messaging.eventhandling.EventMessage | 1 |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageDispatchInterceptorChain | ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageHandlerInterceptorChain | 1 |

[Full data](./Java_Package/similarity/Package_Similarity.csv)
