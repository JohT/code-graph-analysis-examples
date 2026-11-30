---
title: "Graph Algorithms Report"
generated: "2026-11-30"
model_version: "v5.0.1"
dataset: "react-router-7.18.5"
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
| ["TS","Local","Module"] | ./index.ts | 8.190229939583029 |
| ["TS","Local","Module"] | ./index-react-server.ts | 5.227391375051671 |
| ["TS","Local","Module"] | ./config/routes.ts | 4.590541454489806 |
| ["TS","Local","Module"] | ./routes.ts | 4.117128388905979 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 3.869709398283889 |
| ["TS","Local","Module"] | ./lib/rsc/server.rsc.ts | 2.1341892930723043 |
| ["TS","Local","Module"] | ./lib/router/history.ts | 1.8284064360398942 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 1.5411518756586755 |
| ["TS","Local","Module"] | ./config/config.ts | 1.3778280655650803 |
| ["TS","Local","Module"] | ./utils.ts | 1.2269413226782617 |

### 2.2 Top Nodes by ArticleRank

| nodeLabels | nodeName | articleRankScore |
| --- | --- | --- |
| ["TS","Local","Module"] | ./index.ts | 6.690384800153688 |
| ["TS","Local","Module"] | ./index-react-server.ts | 4.260844860440278 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 3.196052075822496 |
| ["TS","Local","Module"] | ./config/routes.ts | 2.0061077459967547 |
| ["TS","Local","Module"] | ./routes.ts | 1.9124711857147834 |
| ["TS","Local","Module"] | ./lib/rsc/server.rsc.ts | 1.6666618013930077 |
| ["TS","Local","Module"] | ./lib/router/history.ts | 1.5233030578676956 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 1.2846941541141106 |
| ["TS","Local","Module"] | ./utils.ts | 1.2084995505165743 |
| ["TS","Local","Module"] | ./vite/vite.ts | 0.6958505944932478 |

### 2.3 Top Nodes by Betweenness Centrality

| nodeLabels | nodeName | betweennessScore |
| --- | --- | --- |
| ["TS","Local","Module"] | ./index.ts | 1281.5 |
| ["TS","Local","Module"] | ./lib/server-runtime/server.ts | 535.5 |
| ["TS","Local","Module"] | ./dom-export.ts | 430 |
| ["TS","Local","Module"] | ./index-react-server.ts | 398.5 |
| ["TS","Local","Module"] | ./lib/types/route-data.ts | 360 |
| ["TS","Local","Module"] | ./lib/dom/ssr/routeModules.ts | 357 |
| ["TS","Local","Module"] | ./lib/server-runtime/routes.ts | 205.5 |
| ["TS","Local","Module"] | ./lib/dom/ssr/entry.ts | 147 |
| ["TS","Local","Module"] | ./lib/server-runtime/single-fetch.ts | 142 |
| ["TS","Local","Module"] | ./lib/router/instrumentation.ts | 137 |

---

## 3. Community Detection

High community sizes may indicate monolithic modules; many small = well-modularised.

### 3.1 Leiden Communities Overview

| communityId | communitySize |
| --- | --- |
| 13 | 45 |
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
| 17 | 36 |
| 0 | 2 |
| 85 | 2 |
| 13 | 2 |
| 16 | 2 |
| 40 | 2 |
| 38 | 2 |
| 63 | 2 |
| 6 | 1 |
| 11 | 1 |

### 3.3 Weakly Connected Components (WCC)

Weakly connected components identify isolated clusters of code units.

| componentId | componentSize |
| --- | --- |
| 5 | 53 |
| 9 | 45 |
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
| ["TS","Local","Module"] | ./vite/vite.ts | ["TS","Local","Module"] | ./vite/ssr-externals.ts | 1 |
| ["TS","Local","Module"] | ./prompts-confirm.ts | ["TS","Local","Module"] | ./prompts-text.ts | 1 |
| ["TS","Local","Module"] | ./prompts-select.ts | ["TS","Local","Module"] | ./prompts-multi-select.ts | 0.9537190082644628 |
| ["TS","Local","Module"] | ./prompts-multi-select.ts | ["TS","Local","Module"] | ./prompts-select.ts | 0.9537190082644628 |
| ["TS","Local","Module"] | ./prompts-select.ts | ["TS","Local","Module"] | ./prompts-text.ts | 0.8648180242634316 |
| ["TS","Local","Module"] | ./prompts-select.ts | ["TS","Local","Module"] | ./prompts-confirm.ts | 0.8648180242634316 |
| ["TS","Local","Module"] | ./prompts-confirm.ts | ["TS","Local","Module"] | ./prompts-select.ts | 0.8648180242634316 |
| ["TS","Local","Module"] | ./prompts-text.ts | ["TS","Local","Module"] | ./prompts-select.ts | 0.8648180242634316 |
