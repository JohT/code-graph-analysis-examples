---
title: "Graph Algorithms Report"
generated: "2026-12-24"
model_version: "v6.0.6"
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
| ["TS","Local","Module"] | ./config/routes.ts | 4.382253952019088 |
| ["TS","Local","Module"] | ./routes.ts | 3.9335120524908773 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 3.6343455629592345 |
| ["TS","Local","Module"] | ./lib/rsc/server.rsc.ts | 3.430246047920536 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 1.932731612150721 |
| ["TS","Local","Module"] | ./lib/router/history.ts | 1.7057590744699571 |
| ["TS","Local","Module"] | ./utils.ts | 1.2538037408536684 |
| ["TS","Local","Module"] | ./config/is-react-router-repo.ts | 1.1570457473941609 |

### 2.2 Top Nodes by ArticleRank

| nodeLabels | nodeName | articleRankScore |
| --- | --- | --- |
| ["TS","Local","Module"] | ./index.ts | 7.688730211390186 |
| ["TS","Local","Module"] | ./index-react-server.ts | 5.157752872542948 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 3.1483996117894963 |
| ["TS","Local","Module"] | ./lib/rsc/server.rsc.ts | 2.794959714356779 |
| ["TS","Local","Module"] | ./config/routes.ts | 1.7146850880753814 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 1.658705775046875 |
| ["TS","Local","Module"] | ./routes.ts | 1.627840915631801 |
| ["TS","Local","Module"] | ./lib/router/history.ts | 1.4718160192855827 |
| ["TS","Local","Module"] | ./utils.ts | 1.147914756845163 |
| ["TS","Local","Module"] | ./lib/server-runtime/cookies.ts | 0.6526779008561236 |

### 2.3 Top Nodes by Betweenness Centrality

| nodeLabels | nodeName | betweennessScore |
| --- | --- | --- |
| ["TS","Local","Module"] | ./index.ts | 1458 |
| ["TS","Local","Module"] | ./index-react-server.ts | 798 |
| ["TS","Local","Module"] | ./dom-export.ts | 750 |
| ["TS","Local","Module"] | ./lib/server-runtime/server.ts | 648 |
| ["TS","Local","Module"] | ./lib/server-runtime/routes.ts | 378 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 264 |
| ["TS","Local","Module"] | ./lib/dom/ssr/routeModules.ts | 258 |
| ["TS","Local","Module"] | ./lib/router/navigation.ts | 254 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 238 |
| ["TS","Local","Module"] | ./lib/router/instrumentation.ts | 197 |

---

## 3. Community Detection

High community sizes may indicate monolithic modules; many small = well-modularised.

### 3.1 Leiden Communities Overview

| communityId | communitySize |
| --- | --- |
| 19 | 46 |
| 4 | 20 |
| 8 | 10 |
| 18 | 10 |
| 3 | 8 |
| 9 | 6 |
| 2 | 5 |
| 0 | 4 |
| 1 | 4 |
| 12 | 4 |

### 3.2 Strongly Connected Components (SCC)

Components with more than one member = circular dependencies.

| componentId | componentSize |
| --- | --- |
| 6 | 40 |
| 0 | 3 |
| 4 | 3 |
| 34 | 2 |
| 2 | 2 |
| 1 | 2 |
| 49 | 2 |
| 3 | 2 |
| 73 | 2 |
| 46 | 2 |

### 3.3 Weakly Connected Components (WCC)

Weakly connected components identify isolated clusters of code units.

| componentId | componentSize |
| --- | --- |
| 2 | 57 |
| 11 | 46 |
| 10 | 10 |
| 0 | 4 |
| 1 | 4 |
| 6 | 4 |
| 7 | 3 |
| 8 | 2 |
| 12 | 2 |
| 3 | 1 |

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
| ["TS","Local","Module"] | ./vite/vite.ts | ["TS","Local","Module"] | ./vite/ssr-externals.ts | 1 |
| ["TS","Local","Module"] | ./vite/ssr-externals.ts | ["TS","Local","Module"] | ./vite/vite.ts | 1 |
| ["TS","Local","Module"] | ./prompts-confirm.ts | ["TS","Local","Module"] | ./prompts-text.ts | 1 |
| ["TS","Local","Module"] | ./prompts-text.ts | ["TS","Local","Module"] | ./prompts-confirm.ts | 1 |
| ["TS","Local","Module"] | ./vite/build.ts | ["TS","Local","Module"] | ./vite/has-rsc-plugin.ts | 1 |
| ["TS","Local","Module"] | ./prompts-multi-select.ts | ["TS","Local","Module"] | ./prompts-select.ts | 0.9213483146067416 |
| ["TS","Local","Module"] | ./prompts-select.ts | ["TS","Local","Module"] | ./prompts-multi-select.ts | 0.9213483146067416 |
| ["TS","Local","Module"] | ./routes.ts | ["TS","Local","Module"] | ./typegen/route.ts | 0.8571428571428571 |
| ["TS","Local","Module"] | ./typegen/route.ts | ["TS","Local","Module"] | ./routes.ts | 0.8571428571428571 |
