---
title: "Graph Algorithms Report"
generated: "2026-12-27"
model_version: "v6.0.7"
dataset: "react-router-8.5.5"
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
| ["TS","Local","Module"] | ./index.ts | 9.071972413826275 |
| ["TS","Local","Module"] | ./index-react-server.ts | 6.078188361376878 |
| ["TS","Local","Module"] | ./config/routes.ts | 4.54360665957624 |
| ["TS","Local","Module"] | ./routes.ts | 4.075734317948535 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 3.6343455629592345 |
| ["TS","Local","Module"] | ./lib/rsc/server.rsc.ts | 3.430246047920536 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 1.932731612150721 |
| ["TS","Local","Module"] | ./lib/router/history.ts | 1.7057590744699571 |
| ["TS","Local","Module"] | ./config/config.ts | 1.6034782915483536 |
| ["TS","Local","Module"] | ./config.ts | 1.3215251440183953 |

### 2.2 Top Nodes by ArticleRank

| nodeLabels | nodeName | articleRankScore |
| --- | --- | --- |
| ["TS","Local","Module"] | ./index.ts | 7.687779464583943 |
| ["TS","Local","Module"] | ./index-react-server.ts | 5.157113926544213 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 3.1480537023144186 |
| ["TS","Local","Module"] | ./lib/rsc/server.rsc.ts | 2.7945215995596224 |
| ["TS","Local","Module"] | ./config/routes.ts | 2.2315599095359517 |
| ["TS","Local","Module"] | ./routes.ts | 2.1099958360867457 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 1.6585147600715069 |
| ["TS","Local","Module"] | ./lib/router/history.ts | 1.4716552389288022 |
| ["TS","Local","Module"] | ./utils.ts | 1.1897852283058457 |
| ["TS","Local","Module"] | ./config/is-react-router-repo.ts | 0.8044835246227527 |

### 2.3 Top Nodes by Betweenness Centrality

| nodeLabels | nodeName | betweennessScore |
| --- | --- | --- |
| ["TS","Local","Module"] | ./index.ts | 1458.0 |
| ["TS","Local","Module"] | ./index-react-server.ts | 798.0 |
| ["TS","Local","Module"] | ./dom-export.ts | 750.0 |
| ["TS","Local","Module"] | ./lib/server-runtime/server.ts | 648.0 |
| ["TS","Local","Module"] | ./lib/server-runtime/routes.ts | 378.0 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 264.0 |
| ["TS","Local","Module"] | ./lib/dom/ssr/routeModules.ts | 258.0 |
| ["TS","Local","Module"] | ./lib/router/navigation.ts | 254.0 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 238.0 |
| ["TS","Local","Module"] | ./lib/router/instrumentation.ts | 197.0 |

---

## 3. Community Detection

High community sizes may indicate monolithic modules; many small = well-modularised.

### 3.1 Leiden Communities Overview

| communityId | communitySize |
| --- | --- |
| 2 | 35 |
| 4 | 32 |
| 5 | 13 |
| 1 | 11 |
| 18 | 10 |
| 10 | 4 |
| 12 | 4 |
| 15 | 4 |
| 19 | 4 |
| 20 | 4 |

### 3.2 Strongly Connected Components (SCC)

Components with more than one member = circular dependencies.

| componentId | componentSize |
| --- | --- |
| 46 | 40 |
| 0 | 3 |
| 4 | 3 |
| 1 | 3 |
| 2 | 2 |
| 3 | 2 |
| 86 | 2 |
| 72 | 2 |
| 66 | 2 |
| 28 | 2 |

### 3.3 Weakly Connected Components (WCC)

Weakly connected components identify isolated clusters of code units.

| componentId | componentSize |
| --- | --- |
| 3 | 57 |
| 1 | 46 |
| 11 | 10 |
| 8 | 4 |
| 12 | 4 |
| 13 | 4 |
| 6 | 3 |
| 7 | 3 |
| 0 | 2 |
| 2 | 2 |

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
| ["TS","Local","Module"] | ./vite/has-rsc-plugin.ts | ["TS","Local","Module"] | ./vite/build.ts | 1.0 |
| ["TS","Local","Module"] | ./vite/ssr-externals.ts | ["TS","Local","Module"] | ./vite/vite.ts | 1.0 |
| ["TS","Local","Module"] | ./prompts-confirm.ts | ["TS","Local","Module"] | ./prompts-text.ts | 1.0 |
| ["TS","Local","Module"] | ./vite/vite.ts | ["TS","Local","Module"] | ./vite/ssr-externals.ts | 1.0 |
| ["TS","Local","Module"] | ./prompts-text.ts | ["TS","Local","Module"] | ./prompts-confirm.ts | 1.0 |
| ["TS","Local","Module"] | ./vite/build.ts | ["TS","Local","Module"] | ./vite/has-rsc-plugin.ts | 1.0 |
| ["TS","Local","Module"] | ./prompts-multi-select.ts | ["TS","Local","Module"] | ./prompts-select.ts | 0.9314516129032258 |
| ["TS","Local","Module"] | ./prompts-select.ts | ["TS","Local","Module"] | ./prompts-multi-select.ts | 0.9314516129032258 |
| ["TS","Local","Module"] | ./vendor/turbo-stream-v2/unflatten.ts | ["TS","Local","Module"] | ./vendor/turbo-stream-v2/flatten.ts | 0.8405797101449275 |
| ["TS","Local","Module"] | ./vendor/turbo-stream-v2/flatten.ts | ["TS","Local","Module"] | ./vendor/turbo-stream-v2/unflatten.ts | 0.8405797101449275 |
