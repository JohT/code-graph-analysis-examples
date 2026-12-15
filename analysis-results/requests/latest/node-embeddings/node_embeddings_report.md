---
title: "Node Embeddings Report"
generated: "2026-12-15"
model_version: "v6.0.5"
dataset: "requests-2.34.2"
authors: ["JohT/code-graph-analysis-pipeline"]
---

# 🧬 Node Embeddings Report

## 1. Overview

This report summarises node embedding vectors computed from the code dependency graph via the Neo4j Graph Data Science Library.

Node embeddings approximate the structural position of each code unit (package, type, artifact, module) in the graph as a fixed-length vector of floating-point numbers. The embeddings are computed using:

- **FastRP** (Fast Random Projection) — efficient approximate embedding based on random projections
- **HashGNN** (Hash Graph Neural Networks) — lightweight GNN-inspired embedding
- **Node2Vec** — random-walk-based embedding that captures local neighbourhood structure

The UMAP scatter plots visualise the embeddings projected to 2D. Points are coloured by Leiden community (when available) to show how well the embeddings capture community structure.

## 📚 Table of Contents

1. [Overview](#1-overview)
1. [Embedding Properties](#2-embedding-properties)
1. [Embeddings with Community and Centrality](#3-embeddings-with-community-and-centrality)
1. [Package Embedding Charts](#4-package-embedding-charts)
1. [Artifact Embedding Charts](#5-artifact-embedding-charts)
1. [Type Embedding Charts](#6-type-embedding-charts)
1. [Module Embedding Charts](#7-module-embedding-charts)

---

## 2. Embedding Properties

Shows which embedding properties exist and on how many nodes per label.

| nodeLabels | nodeCount | fastRandomProjectionCount | hashGNNCount | node2VecCount | fastRandomProjectionDimensions | hashGNNDimensions | node2VecDimensions |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | 276 | 276 | 276 | 276 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | 41 | 41 | 41 | 41 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexFile"] | 3 | 3 | 3 | 3 | 64 | 128 | 64 |

---

## 3. Embeddings with Community and Centrality

Sample of nodes showing FastRP embedding dimension count alongside Leiden community id and PageRank centrality.
Useful to verify that the embedding pipeline ran end-to-end and that the properties are co-located on the same nodes.

| nodeLabels | nodeName | embeddingDimensions | communityLeidenId | pageRankScore |
| --- | --- | --- | --- | --- |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | str | 64 | 10 | 6.241266783740256 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | PreparedRequest | 64 | 4 | 3.0969047008013635 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | RequestException | 64 | 1 | 3.0968416795035534 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | Response | 64 | 5 | 2.438747281603381 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | HookType.HookType | 64 | 6 | 1.6741169862549565 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | SupportsRead | 64 | 6 | 1.2820786370363662 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | RequestsCookieJar | 64 | 7 | 1.2656914780433475 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | SupportsItems | 64 | 6 | 1.1874621509171646 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | CaseInsensitiveDict | 64 | 8 | 1.1613398873712137 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | Request | 64 | 7 | 1.119225486830255 |

---

## 4. Package Embedding Charts

UMAP 2D projections of Package node embeddings. Each algorithm produces one scatter plot.



---

## 5. Artifact Embedding Charts

UMAP 2D projections of Artifact node embeddings. Each algorithm produces one scatter plot.



---

## 6. Type Embedding Charts

UMAP 2D projections of Java Type node embeddings. Each algorithm produces one scatter plot.



---

## 7. Module Embedding Charts

UMAP 2D projections of TypeScript Module node embeddings. Each algorithm produces one scatter plot.


