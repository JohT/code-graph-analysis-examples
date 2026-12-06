---
title: "Node Embeddings Report"
generated: "2026-12-06"
model_version: "v6.0.4"
dataset: "react-router-scip-8.5.3"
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
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | 776 | 776 | 776 | 776 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | 534 | 534 | 534 | 534 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexFile"] | 198 | 198 | 198 | 198 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexTypeAlias","_SemanticCodeIndexTypeAlias"] | 193 | 193 | 193 | 193 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | 106 | 106 | 106 | 106 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | 64 | 64 | 64 | 64 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexModule"] | 55 | 55 | 55 | 55 | 32 | 64 | 32 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexClass"] | 15 | 15 | 15 | 15 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexEnum"] | 3 | 3 | 3 | 3 | 64 | 128 | 64 |

---

## 3. Embeddings with Community and Centrality

Sample of nodes showing FastRP embedding dimension count alongside Leiden community id and PageRank centrality.
Useful to verify that the embedding pipeline ran end-to-end and that the properties are co-located on the same nodes.

| nodeLabels | nodeName | embeddingDimensions | communityLeidenId | pageRankScore |
| --- | --- | --- | --- | --- |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/router | 32 | 7 | 3.941336007333326 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | RouteManifestEntry | 64 | 128 | 2.7908616251074556 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexTypeAlias","_SemanticCodeIndexTypeAlias"] | RouteObject | 64 | 146 | 2.629718493361339 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | invariant | 64 | 128 | 2.6001661670378193 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/types | 32 | 7 | 2.3445512237337027 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | Path | 64 | 145 | 2.2567636039893313 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev/config | 32 | 5 | 2.1761653451660323 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | RouterContext | 64 | 142 | 2.078713898446621 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev/vite | 32 | 5 | 1.9852863176251963 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | color | 64 | 122 | 1.826056364356127 |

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


