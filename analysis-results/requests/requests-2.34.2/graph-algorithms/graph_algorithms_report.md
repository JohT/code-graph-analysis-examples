---
title: "Graph Algorithms Report"
generated: "2026-12-31"
model_version: "v6.1.0"
dataset: "requests-2.34.2"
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
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | str | 6.241266783740256 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | PreparedRequest | 3.0969047008013635 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | RequestException | 3.0968416795035534 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | Response | 2.438747281603381 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | HookType.HookType | 1.6741169862549565 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | SupportsRead | 1.2820786370363662 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | RequestsCookieJar | 1.2656914780433475 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | SupportsItems | 1.1874621509171646 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | CaseInsensitiveDict | 1.1613398873712137 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | Request | 1.119225486830255 |

### 2.2 Top Nodes by ArticleRank

| nodeLabels | nodeName | articleRankScore |
| --- | --- | --- |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | str | 2.930653483332778 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | PreparedRequest | 1.0684996957276975 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | Response | 0.9165137185264629 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | RequestException | 0.7378502394347916 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | HookType.HookType | 0.5262708167737729 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | bytes | 0.5154313739396577 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | CaseInsensitiveDict | 0.5104742426796743 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | RequestsCookieJar | 0.5059268256309063 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | url | 0.47233855109263945 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | UriType | 0.4704353809950153 |

### 2.3 Top Nodes by Betweenness Centrality

| nodeLabels | nodeName | betweennessScore |
| --- | --- | --- |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | RequestException | 5742.6238095238095 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | Request | 5481.979365079364 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | Response | 3956.249999999999 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | PreparedRequest#prepare() | 3553.1000000000017 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | Session#request() | 2216.2666666666664 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | StreamConsumedError | 1872.0928571428574 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | PreparedRequest | 1186.8595238095227 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | request | 1132.138888888889 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | PreparedRequest#prepare_body() | 1026.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | Session#send() | 702.9333333333333 |

---

## 3. Community Detection

High community sizes may indicate monolithic modules; many small = well-modularised.

### 3.1 Leiden Communities Overview

| communityId | communitySize |
| --- | --- |
| 9 | 57 |
| 7 | 47 |
| 3 | 39 |
| 0 | 38 |
| 1 | 37 |
| 4 | 27 |
| 5 | 26 |
| 2 | 25 |
| 6 | 16 |
| 11 | 5 |

### 3.2 Strongly Connected Components (SCC)

Components with more than one member = circular dependencies.

| componentId | componentSize |
| --- | --- |
| 119 | 23 |
| 2 | 2 |
| 5 | 1 |
| 4 | 1 |
| 11 | 1 |
| 6 | 1 |
| 8 | 1 |
| 16 | 1 |
| 9 | 1 |
| 10 | 1 |

### 3.3 Weakly Connected Components (WCC)

Weakly connected components identify isolated clusters of code units.

| componentId | componentSize |
| --- | --- |
| 0 | 317 |
| 1 | 1 |
| 2 | 1 |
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
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | HTTPDigestAuth#KD() | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | HTTPDigestAuth#md5_utf8() | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | put | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | patch | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | HTTPBasicAuth#__init__() | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | extract_zipped_paths | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | head | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | options | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | options | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | head | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | patch | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | put | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | options | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | delete | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | HTTPBasicAuth#__init__() | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | dict_from_cookiejar | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | HTTPAdapter | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | Session#mount() | 1.0 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | HTTPAdapter#add_headers() | ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | _ValidatedRequest | 1.0 |
