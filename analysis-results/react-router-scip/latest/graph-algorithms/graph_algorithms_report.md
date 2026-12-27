---
title: "Graph Algorithms Report"
generated: "2026-12-27"
model_version: "v6.0.7"
dataset: "react-router-scip-8.5.5"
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
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/router | 3.9351467895186407 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | RouteManifestEntry | 2.790063733817994 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexTypeAlias","_SemanticCodeIndexTypeAlias"] | RouteObject | 2.6731063801467503 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | invariant | 2.576687522285477 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | Path | 2.380003636966136 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/types | 2.340923683926796 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev/config | 2.1792242188991566 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | RouterContext | 2.0754937383289693 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev/vite | 1.9854798865653345 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | color | 1.826056364356127 |

### 2.2 Top Nodes by ArticleRank

| nodeLabels | nodeName | articleRankScore |
| --- | --- | --- |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/router | 2.9647774591225207 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/types | 1.7626760577349858 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev/config | 1.6462870721344756 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev/vite | 1.4678875755704741 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexTypeAlias","_SemanticCodeIndexTypeAlias"] | RouteObject | 1.145405350799215 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | color | 1.095476570947113 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/dom/ssr | 1.0647723720626467 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev | 1.0025612945288396 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | typeLiteral11:id | 0.986447364795895 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | invariant | 0.8762103216228884 |

### 2.3 Top Nodes by Betweenness Centrality

| nodeLabels | nodeName | betweennessScore |
| --- | --- | --- |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | router.ts | 9769.20464519539 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | server.ts | 7642.792277167276 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | instrumentation.ts | 7633.526354201353 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | context.ts | 5238.617698999548 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | utils.ts | 4956.282201291454 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | navigation.ts | 4327.919286301135 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | createStaticHandler | 3828.420512820513 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | single-fetch.ts | 3235.0666666666666 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | Router | 2536.471067821068 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | build.ts | 2397.402594830644 |

---

## 3. Community Detection

High community sizes may indicate monolithic modules; many small = well-modularised.

### 3.1 Leiden Communities Overview

| communityId | communitySize |
| --- | --- |
| 135 | 326 |
| 148 | 254 |
| 151 | 223 |
| 149 | 160 |
| 130 | 135 |
| 239 | 116 |
| 152 | 102 |
| 157 | 74 |
| 158 | 52 |
| 219 | 37 |

### 3.2 Strongly Connected Components (SCC)

Components with more than one member = circular dependencies.

| componentId | componentSize |
| --- | --- |
| 754 | 25 |
| 14 | 12 |
| 11 | 8 |
| 24 | 5 |
| 774 | 5 |
| 341 | 4 |
| 845 | 3 |
| 6 | 2 |
| 5 | 2 |
| 2 | 2 |

### 3.3 Weakly Connected Components (WCC)

Weakly connected components identify isolated clusters of code units.

| componentId | componentSize |
| --- | --- |
| 147 | 894 |
| 135 | 349 |
| 130 | 135 |
| 230 | 116 |
| 210 | 37 |
| 143 | 19 |
| 75 | 18 |
| 139 | 17 |
| 131 | 16 |
| 167 | 15 |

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
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | ConfirmPromptOptions | ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | TextPromptOptions | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | ConfirmPrompt#submit() | ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | ConfirmPrompt#abort() | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | rsc-action-id-header-test.ts | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | rsc-discovery-patch-middleware-test.ts | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | ConfirmPrompt#moveCursor() | ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | MultiSelectPrompt#moveCursor() | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | ConfirmPrompt#abort() | ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | ConfirmPrompt#submit() | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | align | ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | lines | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | rsc-data-suffix-test.ts | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | rsc-discovery-patch-middleware-test.ts | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | rsc-data-suffix-test.ts | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | rsc-middleware-error-child-ui-test.ts | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | rsc-discovery-patch-middleware-test.ts | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | rsc-action-id-header-test.ts | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | isGithubRepoShorthand | ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | isValidGithubRepoUrl | 1.0 |
