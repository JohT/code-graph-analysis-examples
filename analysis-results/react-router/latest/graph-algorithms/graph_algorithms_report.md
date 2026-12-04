---
title: "Graph Algorithms Report"
generated: "2026-12-04"
model_version: "v6.0.2"
dataset: "react-router-7.18.7"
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
| ["TS","Local","Module"] | ./index.ts | 8.204586592348544 |
| ["TS","Local","Module"] | ./index-react-server.ts | 5.219621896677364 |
| ["TS","Local","Module"] | ./config/routes.ts | 4.5847493202424126 |
| ["TS","Local","Module"] | ./routes.ts | 4.112152494666397 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 3.880452227571293 |
| ["TS","Local","Module"] | ./lib/rsc/server.rsc.ts | 2.136531636571805 |
| ["TS","Local","Module"] | ./lib/router/history.ts | 1.829134375151504 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 1.529108124277447 |
| ["TS","Local","Module"] | ./config/config.ts | 1.3768565207277814 |
| ["TS","Local","Module"] | ./utils.ts | 1.2269413226782617 |

### 2.2 Top Nodes by ArticleRank

| nodeLabels | nodeName | articleRankScore |
| --- | --- | --- |
| ["TS","Local","Module"] | ./index.ts | 6.686612237272838 |
| ["TS","Local","Module"] | ./index-react-server.ts | 4.244347680523208 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 3.1980123627128063 |
| ["TS","Local","Module"] | ./config/routes.ts | 1.9977774850732084 |
| ["TS","Local","Module"] | ./routes.ts | 1.9053143492114568 |
| ["TS","Local","Module"] | ./lib/rsc/server.rsc.ts | 1.663748140459599 |
| ["TS","Local","Module"] | ./lib/router/history.ts | 1.5206516719512113 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 1.2727784709957208 |
| ["TS","Local","Module"] | ./utils.ts | 1.2083849367770205 |
| ["TS","Local","Module"] | ./vite/vite.ts | 0.6940045114218147 |

### 2.3 Top Nodes by Betweenness Centrality

| nodeLabels | nodeName | betweennessScore |
| --- | --- | --- |
| ["TS","Local","Module"] | ./index.ts | 1326.8333333333333 |
| ["TS","Local","Module"] | ./lib/server-runtime/server.ts | 551 |
| ["TS","Local","Module"] | ./dom-export.ts | 423 |
| ["TS","Local","Module"] | ./index-react-server.ts | 384.5 |
| ["TS","Local","Module"] | ./lib/types/route-data.ts | 324.5 |
| ["TS","Local","Module"] | ./lib/dom/ssr/routeModules.ts | 321.5 |
| ["TS","Local","Module"] | ./lib/router/navigation.ts | 231 |
| ["TS","Local","Module"] | ./lib/server-runtime/routes.ts | 207 |
| ["TS","Local","Module"] | ./lib/server-runtime/single-fetch.ts | 146 |
| ["TS","Local","Module"] | ./lib/router/instrumentation.ts | 139 |

---

## 3. Community Detection

High community sizes may indicate monolithic modules; many small = well-modularised.

### 3.1 Leiden Communities Overview

| communityId | communitySize |
| --- | --- |
| 13 | 46 |
| 5 | 42 |
| 2 | 10 |
| 3 | 4 |
| 9 | 4 |
| 11 | 4 |
| 14 | 4 |
| 15 | 4 |
| 0 | 3 |
| 16 | 3 |

### 3.2 Strongly Connected Components (SCC)

Components with more than one member = circular dependencies.

| componentId | componentSize |
| --- | --- |
| 17 | 37 |
| 0 | 3 |
| 3 | 2 |
| 5 | 2 |
| 4 | 2 |
| 16 | 2 |
| 37 | 2 |
| 1 | 2 |
| 85 | 2 |
| 2 | 2 |

### 3.3 Weakly Connected Components (WCC)

Weakly connected components identify isolated clusters of code units.

| componentId | componentSize |
| --- | --- |
| 5 | 53 |
| 9 | 46 |
| 2 | 10 |
| 3 | 4 |
| 10 | 4 |
| 11 | 4 |
| 0 | 3 |
| 12 | 3 |
| 4 | 2 |
| 1 | 1 |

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
| ["TS","Local","Module"] | ./vite/ssr-externals.ts | ["TS","Local","Module"] | ./vite/vite.ts | 1 |
| ["TS","Local","Module"] | ./prompts-text.ts | ["TS","Local","Module"] | ./prompts-confirm.ts | 1 |
| ["TS","Local","Module"] | ./prompts-confirm.ts | ["TS","Local","Module"] | ./prompts-text.ts | 1 |
| ["TS","Local","Module"] | ./vite/vite.ts | ["TS","Local","Module"] | ./vite/ssr-externals.ts | 1 |
| ["TS","Local","Module"] | ./prompts-select.ts | ["TS","Local","Module"] | ./prompts-multi-select.ts | 0.9537190082644628 |
| ["TS","Local","Module"] | ./prompts-multi-select.ts | ["TS","Local","Module"] | ./prompts-select.ts | 0.9537190082644628 |
| ["TS","Local","Module"] | ./prompts-select.ts | ["TS","Local","Module"] | ./prompts-text.ts | 0.8648180242634316 |
| ["TS","Local","Module"] | ./prompts-select.ts | ["TS","Local","Module"] | ./prompts-confirm.ts | 0.8648180242634316 |
| ["TS","Local","Module"] | ./prompts-confirm.ts | ["TS","Local","Module"] | ./prompts-select.ts | 0.8648180242634316 |
| ["TS","Local","Module"] | ./prompts-text.ts | ["TS","Local","Module"] | ./prompts-select.ts | 0.8648180242634316 |
