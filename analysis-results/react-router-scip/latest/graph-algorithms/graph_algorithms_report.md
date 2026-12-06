---
title: "Graph Algorithms Report"
generated: "2026-12-06"
model_version: "v6.0.4"
dataset: "react-router-scip-8.5.3"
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
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/router | 3.941336007333326 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | RouteManifestEntry | 2.7908616251074556 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexTypeAlias","_SemanticCodeIndexTypeAlias"] | RouteObject | 2.629718493361339 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | invariant | 2.6001661670378193 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/types | 2.3445512237337027 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | Path | 2.2567636039893313 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev/config | 2.1761653451660323 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | RouterContext | 2.078713898446621 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev/vite | 1.9852863176251963 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | color | 1.826056364356127 |

### 2.2 Top Nodes by ArticleRank

| nodeLabels | nodeName | articleRankScore |
| --- | --- | --- |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/router | 2.9674458021233376 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/types | 1.764264388491529 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev/config | 1.6438629215079787 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev/vite | 1.4678893869047602 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexTypeAlias","_SemanticCodeIndexTypeAlias"] | RouteObject | 1.1183631880902742 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | color | 1.0950384446016805 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/dom/ssr | 1.058299530059394 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev | 1.0049939124861624 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | typeLiteral11:id | 0.9874617083131424 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | invariant | 0.8877905829337047 |

### 2.3 Top Nodes by Betweenness Centrality

| nodeLabels | nodeName | betweennessScore |
| --- | --- | --- |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | router.ts | 9628.823692814436 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | server.ts | 7582.292277167276 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | instrumentation.ts | 7570.978735153733 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | context.ts | 5194.617698999548 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | utils.ts | 4929.234582243836 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | navigation.ts | 4293.919286301135 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | createStaticHandler | 3814.328846153846 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | single-fetch.ts | 3236.1916666666666 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | Router | 2536.6377344877346 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | build.ts | 2374.4621186401673 |

---

## 3. Community Detection

High community sizes may indicate monolithic modules; many small = well-modularised.

### 3.1 Leiden Communities Overview

| communityId | communitySize |
| --- | --- |
| 128 | 300 |
| 141 | 176 |
| 142 | 169 |
| 145 | 155 |
| 143 | 137 |
| 122 | 135 |
| 232 | 115 |
| 146 | 94 |
| 150 | 74 |
| 151 | 52 |

### 3.2 Strongly Connected Components (SCC)

Components with more than one member = circular dependencies.

| componentId | componentSize |
| --- | --- |
| 736 | 25 |
| 14 | 12 |
| 11 | 8 |
| 24 | 5 |
| 756 | 5 |
| 324 | 4 |
| 825 | 3 |
| 6 | 2 |
| 5 | 2 |
| 2 | 2 |

### 3.3 Weakly Connected Components (WCC)

Weakly connected components identify isolated clusters of code units.

| componentId | componentSize |
| --- | --- |
| 139 | 881 |
| 127 | 348 |
| 122 | 135 |
| 222 | 115 |
| 202 | 37 |
| 135 | 19 |
| 131 | 17 |
| 159 | 15 |
| 73 | 13 |
| 123 | 12 |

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
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#right() | ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#delete() | 1 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | clear | ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | align | 1 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#left() | ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#delete() | 1 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#deleteForward() | ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#delete() | 1 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | TextPromptOptions | ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | ConfirmPromptOptions | 1 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#right() | ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#left() | 1 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#delete() | ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#deleteForward() | 1 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#delete() | ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#left() | 1 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | MultiSelectPromptOptions | ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | SelectPromptOptions | 1 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#delete() | ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | TextPrompt#right() | 1 |
