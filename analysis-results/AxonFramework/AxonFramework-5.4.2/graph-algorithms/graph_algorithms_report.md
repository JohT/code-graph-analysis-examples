---
title: "Graph Algorithms Report"
generated: "2026-11-30"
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
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.common.TypeReference | 42.645951507427554 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.messaging.core.Context$ResourceKey | 25.74815057625063 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 20.428209100907388 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 18.373671370954632 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReflectionUtils$VarMap | 17.10054794453316 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReference$1 | 15.685257547642681 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReference$2 | 15.685257547642681 |
| ["Package","Java"] | org.axonframework.common | 13.245774089219221 |
| ["Type","Java","Interface"] | org.axonframework.common.infra.ComponentDescriptor | 11.639743263954967 |
| ["Type","Java","Interface"] | org.axonframework.common.infra.DescribableComponent | 11.262717268419742 |

[Full data](./Java_Package/centrality/Package_Centrality_Page_Rank.csv)

### 2.2 Top Nodes by ArticleRank

| nodeLabels | nodeName | articleRankScore |
| --- | --- | --- |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 8.893099455388345 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.messaging.core.Context$ResourceKey | 8.633939456252309 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 8.459782231011124 |
| ["Package","Java"] | org.axonframework.common | 6.545260635358038 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.common.TypeReference | 6.316835056728528 |
| ["Package","Java"] | org.axonframework.messaging.core | 4.900332268599058 |
| ["Type","Java","Interface"] | org.axonframework.conversion.Converter | 4.57946631195642 |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageStream | 4.058129934509228 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Context | 3.583827234110541 |
| ["Type","Java","Interface"] | org.axonframework.common.configuration.Configuration | 3.102577611931893 |

[Full data](./Java_Package/centrality/Package_Centrality_Article_Rank.csv)

### 2.3 Top Nodes by Betweenness Centrality

| nodeLabels | nodeName | betweennessScore |
| --- | --- | --- |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageStream | 15655.810173160173 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 10298.080519480518 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 7233.935317460319 |
| ["Type","Java","Record"] | org.axonframework.messaging.core.MessageType | 4720.950000000001 |
| ["Type","Java","Record"] | org.axonframework.messaging.core.QualifiedName | 4548.161904761905 |
| ["Type","Java","Class"] | org.axonframework.common.ReflectionUtils | 3596.8285714285744 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.common.TypeReference | 3567.0547619047625 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.VersionedType | 3335.45 |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.modelling.entity.EntityMetamodel | 2923.344444444445 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.modelling.entity.annotation.AnnotatedEntityMetamodel | 2699.25 |

[Full data](./Java_Package/centrality/Package_Centrality_Betweeness.csv)

---

## 3. Community Detection

High community sizes may indicate monolithic modules; many small = well-modularised.

### 3.1 Leiden Communities Overview

| communityId | communitySize |
| --- | --- |
| 2 | 226 |
| 0 | 157 |
| 1 | 155 |
| 4 | 108 |
| 11 | 103 |
| 6 | 101 |
| 5 | 100 |
| 7 | 99 |
| 3 | 97 |
| 8 | 91 |

[Full data](./Java_Package/communities/Package_Communities_Leiden.csv)

### 3.2 Strongly Connected Components (SCC)

Components with more than one member = circular dependencies.

| componentId | componentSize |
| --- | --- |
| 10 | 39 |
| 3 | 21 |
| 675 | 16 |
| 913 | 12 |
| 907 | 12 |
| 694 | 12 |
| 916 | 10 |
| 224 | 9 |
| 719 | 9 |
| 89 | 8 |

[Full data](./Java_Package/communities/Package_Communities_Strongly_Connected_Components.csv)

### 3.3 Weakly Connected Components (WCC)

Weakly connected components identify isolated clusters of code units.

| componentId | componentSize |
| --- | --- |
| 0 | 1456 |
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
| ["Type","Java","Interface"] | org.axonframework.messaging.core.ResultMessage | ["Type","Java","Interface"] | org.axonframework.messaging.queryhandling.QueryMessage | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.commandhandling.CommandMessage | ["Type","Java","Interface"] | org.axonframework.messaging.core.ResultMessage | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.commandhandling.CommandMessage | ["Type","Java","Interface"] | org.axonframework.messaging.queryhandling.QueryMessage | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.ResultMessage | ["Type","Java","Interface"] | org.axonframework.messaging.eventhandling.EventMessage | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.commandhandling.CommandMessage | ["Type","Java","Interface"] | org.axonframework.messaging.eventhandling.EventMessage | 1 |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageDispatchInterceptorChain | ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageHandlerInterceptorChain | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.commandhandling.CommandResultMessage | ["Type","Java","Interface"] | org.axonframework.messaging.queryhandling.QueryResponseMessage | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.queryhandling.QueryMessage | ["Type","Java","Interface"] | org.axonframework.messaging.core.ResultMessage | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.queryhandling.QueryMessage | ["Type","Java","Interface"] | org.axonframework.messaging.commandhandling.CommandMessage | 1 |
| ["Type","Java","Interface"] | org.axonframework.messaging.queryhandling.QueryMessage | ["Type","Java","Interface"] | org.axonframework.messaging.eventhandling.EventMessage | 1 |

[Full data](./Java_Package/similarity/Package_Similarity.csv)
