---
title: "Graph Algorithms Report"
generated: "2026-12-31"
model_version: "v6.1.0"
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
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.common.TypeReference | 38.090349549084095 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.messaging.core.Context$ResourceKey | 25.67442195766564 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReflectionUtils$VarMap | 20.631265141318156 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 20.35722063201139 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 18.28502751070223 |
| ["Package","Java"] | org.axonframework.common | 13.258682052589506 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReference$1 | 13.100708317596789 |
| ["Type","Java","Class"] | org.axonframework.common.TypeReference$2 | 13.100708317596789 |
| ["Type","Java","Interface"] | org.axonframework.common.infra.ComponentDescriptor | 11.491984072991368 |
| ["Type","Java","Interface"] | org.axonframework.common.infra.DescribableComponent | 11.12334195227017 |

[Full data](./Java_Package/centrality/Package_Centrality_Page_Rank.csv)

### 2.2 Top Nodes by ArticleRank

| nodeLabels | nodeName | articleRankScore |
| --- | --- | --- |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 8.858609124777352 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.messaging.core.Context$ResourceKey | 8.599065126241099 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 8.409377448271737 |
| ["Package","Java"] | org.axonframework.common | 6.689955524278911 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.common.TypeReference | 6.03825684178475 |
| ["Package","Java"] | org.axonframework.messaging.core | 4.968935709351347 |
| ["Type","Java","Interface"] | org.axonframework.conversion.Converter | 4.538708694360081 |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageStream | 4.0661917883341605 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Context | 3.564048395250164 |
| ["Type","Java","Interface"] | org.axonframework.common.configuration.Configuration | 3.110310871957567 |

[Full data](./Java_Package/centrality/Package_Centrality_Article_Rank.csv)

### 2.3 Top Nodes by Betweenness Centrality

| nodeLabels | nodeName | betweennessScore |
| --- | --- | --- |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.messaging.core.MessageStream | 15455.819738594737 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.Message | 10090.650099900098 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.unitofwork.ProcessingContext | 7256.582936507938 |
| ["Type","Java","Record"] | org.axonframework.messaging.core.MessageType | 4124.3166666666675 |
| ["Type","Java","Record"] | org.axonframework.messaging.core.QualifiedName | 4022.87619047619 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.common.TypeReference | 3896.007142857143 |
| ["Type","Java","Class"] | org.axonframework.common.ReflectionUtils | 3185.1761904761906 |
| ["Type","Java","Interface","GenericDeclaration"] | org.axonframework.modelling.entity.EntityMetamodel | 3074.2813492063497 |
| ["Type","Java","Interface"] | org.axonframework.messaging.core.VersionedType | 2753.316666666667 |
| ["Type","Java","GenericDeclaration","Class"] | org.axonframework.modelling.entity.annotation.AnnotatedEntityMetamodel | 2738.6833333333334 |

[Full data](./Java_Package/centrality/Package_Centrality_Betweeness.csv)

---

## 3. Community Detection

High community sizes may indicate monolithic modules; many small = well-modularised.

### 3.1 Leiden Communities Overview

| communityId | communitySize |
| --- | --- |
| 5 | 189 |
| 4 | 161 |
| 3 | 138 |
| 1 | 129 |
| 12 | 108 |
| 8 | 105 |
| 0 | 95 |
| 10 | 87 |
| 7 | 84 |
| 2 | 82 |

[Full data](./Java_Package/communities/Package_Communities_Leiden.csv)

### 3.2 Strongly Connected Components (SCC)

Components with more than one member = circular dependencies.

| componentId | componentSize |
| --- | --- |
| 59 | 39 |
| 8 | 21 |
| 552 | 16 |
| 0 | 14 |
| 981 | 12 |
| 3 | 12 |
| 562 | 12 |
| 587 | 9 |
| 274 | 9 |
| 756 | 8 |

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
| ["Type","Java","Record"] | org.axonframework.test.util.MessageMonitorReport$Report$Ignored | ["Type","Java","Record"] | org.axonframework.test.util.MessageMonitorReport$Report$Failure | 1.0 |
| ["Type","Java","Record"] | org.axonframework.test.util.MessageMonitorReport$Report$Success | ["Type","Java","Record"] | org.axonframework.test.util.MessageMonitorReport$Report$Failure | 1.0 |
| ["Type","Java","Class","Throwable"] | org.axonframework.test.matchers.MatcherExecutionException | ["Type","Java","Class"] | org.axonframework.messaging.core.IllegalPayloadAccessException | 1.0 |
| ["Type","Java","Record"] | org.axonframework.test.util.MessageMonitorReport$Report$Ignored | ["Type","Java","Record"] | org.axonframework.test.util.MessageMonitorReport$Report$Success | 1.0 |
| ["Type","Java","Record"] | org.axonframework.test.util.MessageMonitorReport$Report$Success | ["Type","Java","Record"] | org.axonframework.test.util.MessageMonitorReport$Report$Ignored | 1.0 |
| ["Type","Java","Interface"] | org.axonframework.test.fixture.AxonTestPhase$Then$Event | ["Type","Java","Interface"] | org.axonframework.test.fixture.AxonTestPhase$Then$Nothing | 1.0 |
| ["Type","Java","Class","Throwable"] | org.axonframework.test.matchers.MatcherExecutionException | ["Type","Java","Class"] | org.axonframework.messaging.eventhandling.replay.ResetNotSupportedException | 1.0 |
| ["Type","Java","Class"] | org.axonframework.test.matchers.NonStaticFieldsFilter | ["Type","Java","Class"] | org.axonframework.test.matchers.AllFieldsFilter | 1.0 |
| ["Package","Java"] | org.axonframework.update.api | ["Package","Java"] | org.axonframework.update.configuration | 1.0 |
| ["Type","Java","Class"] | org.axonframework.test.matchers.PayloadsMatcher | ["Type","Java","GenericDeclaration","Class"] | org.axonframework.test.matchers.PayloadMatcher | 1.0 |

[Full data](./Java_Package/similarity/Package_Similarity.csv)
