---
title: "Node Embeddings Report"
generated: "2026-12-15"
model_version: "v6.0.5"
dataset: "coredns-1.15.0"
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
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | 781 | 781 | 781 | 781 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | 547 | 547 | 547 | 547 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | 482 | 482 | 482 | 482 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexStruct"] | 196 | 196 | 196 | 196 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexVariable","_SemanticCodeIndexVariable"] | 167 | 167 | 167 | 167 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexTypeAlias","_SemanticCodeIndexTypeAlias"] | 161 | 161 | 161 | 161 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexAbstractMethod","SemanticCodeIndexInternalExecutable"] | 62 | 62 | 62 | 62 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexInterface"] | 26 | 26 | 26 | 26 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexPackage"] | 8 | 8 | 8 | 8 | 64 | 128 | 64 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexFile"] | 1 | 1 | 1 | 1 | 64 | 128 | 64 |

---

## 3. Embeddings with Community and Centrality

Sample of nodes showing FastRP embedding dimension count alongside Leiden community id and PageRank centrality.
Useful to verify that the embedding pipeline ran end-to-end and that the properties are co-located on the same nodes.

| nodeLabels | nodeName | embeddingDimensions | communityLeidenId | pageRankScore |
| --- | --- | --- | --- | --- |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexVariable","_SemanticCodeIndexVariable"] | Namespace | 64 | 50 | 1.9595276087469085 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexInterface"] | Handler | 64 | 3 | 1.172728435237956 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | Error | 64 | 3 | 1.1163824615751126 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexStruct"] | Request | 64 | 55 | 1.1067137335989758 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | GetConfig | 64 | 3 | 0.7497824751849287 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | Register | 64 | 3 | 0.6253420798785334 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | Req | 64 | 55 | 0.5955001319811943 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | NextOrFailure | 64 | 3 | 0.5161508299344671 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexPackage"] | transport | 64 | 1 | 0.4710096049311104 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexStruct"] | Zone | 64 | 17 | 0.46126801221303354 |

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


