---
title: "Node Embeddings Report"
generated: "2026-12-21"
model_version: "v6.0.5"
dataset: "react-router-scip-8.5.5"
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
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | 789 | 789 | 789 | 789 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | 545 | 545 | 545 | 545 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexFile"] | 206 | 206 | 206 | 206 | 64 | 128 | 64 |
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
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/router | 32 | 7 | 3.9351467895186407 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | RouteManifestEntry | 64 | 135 | 2.790063733817994 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexTypeAlias","_SemanticCodeIndexTypeAlias"] | RouteObject | 64 | 152 | 2.6731063801467503 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | invariant | 64 | 135 | 2.576687522285477 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | Path | 64 | 151 | 2.3800036369661357 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router/lib/types | 32 | 7 | 2.340923683926796 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev/config | 32 | 5 | 2.1792242188991566 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexInterface"] | RouterContext | 64 | 149 | 2.0754937383289693 |
| ["SCIP","SemanticCodeIndexModule"] | packages/react-router-dev/vite | 32 | 5 | 1.9854798865653345 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | color | 64 | 130 | 1.826056364356127 |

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


