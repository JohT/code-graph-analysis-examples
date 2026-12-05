---
title: "Graph Algorithms Report"
generated: "2026-12-05"
model_version: "v6.0.2"
dataset: "react-router-8.5.3"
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
| ["TS","Local","Module"] | ./index.ts | 9.413456970265463 |
| ["TS","Local","Module"] | ./index-react-server.ts | 5.164700362498055 |
| ["TS","Local","Module"] | ./config/routes.ts | 4.493046014998005 |
| ["TS","Local","Module"] | ./routes.ts | 4.0341530102579215 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 4.0082115948123125 |
| ["TS","Local","Module"] | ./lib/router/history.ts | 2.424810465238798 |
| ["TS","Local","Module"] | ./lib/rsc/server.rsc.ts | 2.1546471174230217 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 1.7953358381503115 |
| ["TS","Local","Module"] | ./utils.ts | 1.2291176427335708 |
| ["TS","Local","Module"] | ./config/config.ts | 1.1436744943775459 |

### 2.2 Top Nodes by ArticleRank

| nodeLabels | nodeName | articleRankScore |
| --- | --- | --- |
| ["TS","Local","Module"] | ./index.ts | 7.720533071598315 |
| ["TS","Local","Module"] | ./index-react-server.ts | 4.240047277999034 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 3.3539359200305197 |
| ["TS","Local","Module"] | ./config/routes.ts | 2.017179398374667 |
| ["TS","Local","Module"] | ./lib/router/history.ts | 2.0109856321401844 |
| ["TS","Local","Module"] | ./routes.ts | 1.9219906505929298 |
| ["TS","Local","Module"] | ./lib/rsc/server.rsc.ts | 1.6947503794136598 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 1.5022666850338307 |
| ["TS","Local","Module"] | ./utils.ts | 1.2090839232530504 |
| ["TS","Local","Module"] | ./lib/context.ts | 0.7600686456174335 |

### 2.3 Top Nodes by Betweenness Centrality

| nodeLabels | nodeName | betweennessScore |
| --- | --- | --- |
| ["TS","Local","Module"] | ./index.ts | 1447 |
| ["TS","Local","Module"] | ./index-react-server.ts | 719 |
| ["TS","Local","Module"] | ./dom-export.ts | 619 |
| ["TS","Local","Module"] | ./lib/server-runtime/server.ts | 602 |
| ["TS","Local","Module"] | ./lib/dom/ssr/routeModules.ts | 323.5 |
| ["TS","Local","Module"] | ./lib/server-runtime/routes.ts | 281.5 |
| ["TS","Local","Module"] | ./lib/router/navigation.ts | 275 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 256 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 238 |
| ["TS","Local","Module"] | ./lib/router/instrumentation.ts | 181.5 |

---

## 3. Community Detection

High community sizes may indicate monolithic modules; many small = well-modularised.

### 3.1 Leiden Communities Overview

| communityId | communitySize |
| --- | --- |
| 15 | 46 |
| 5 | 28 |
| 8 | 11 |
| 2 | 10 |
| 10 | 10 |
| 3 | 4 |
| 13 | 4 |
| 17 | 4 |
| 18 | 4 |
| 0 | 3 |

### 3.2 Strongly Connected Components (SCC)

Components with more than one member = circular dependencies.

| componentId | componentSize |
| --- | --- |
| 17 | 40 |
| 0 | 3 |
| 16 | 2 |
| 13 | 2 |
| 4 | 2 |
| 3 | 2 |
| 38 | 2 |
| 1 | 2 |
| 88 | 2 |
| 2 | 2 |

### 3.3 Weakly Connected Components (WCC)

Weakly connected components identify isolated clusters of code units.

| componentId | componentSize |
| --- | --- |
| 5 | 57 |
| 9 | 46 |
| 2 | 10 |
| 3 | 4 |
| 11 | 4 |
| 12 | 4 |
| 0 | 3 |
| 13 | 3 |
| 4 | 2 |
| 10 | 2 |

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
| ["TS","Local","Module"] | ./vite/has-rsc-plugin.ts | ["TS","Local","Module"] | ./vite/build.ts | 1 |
| ["TS","Local","Module"] | ./vite/ssr-externals.ts | ["TS","Local","Module"] | ./vite/vite.ts | 1 |
| ["TS","Local","Module"] | ./vite/vite.ts | ["TS","Local","Module"] | ./vite/ssr-externals.ts | 1 |
| ["TS","Local","Module"] | ./vite/build.ts | ["TS","Local","Module"] | ./vite/has-rsc-plugin.ts | 1 |
| ["TS","Local","Module"] | ./prompts-text.ts | ["TS","Local","Module"] | ./prompts-confirm.ts | 1 |
| ["TS","Local","Module"] | ./prompts-confirm.ts | ["TS","Local","Module"] | ./prompts-text.ts | 1 |
| ["TS","Local","Module"] | ./prompts-multi-select.ts | ["TS","Local","Module"] | ./prompts-select.ts | 0.9517335146159075 |
| ["TS","Local","Module"] | ./prompts-select.ts | ["TS","Local","Module"] | ./prompts-multi-select.ts | 0.9517335146159075 |
| ["TS","Local","Module"] | ./prompts-confirm.ts | ["TS","Local","Module"] | ./prompts-select.ts | 0.8585714285714285 |
| ["TS","Local","Module"] | ./prompts-select.ts | ["TS","Local","Module"] | ./prompts-text.ts | 0.8585714285714285 |
