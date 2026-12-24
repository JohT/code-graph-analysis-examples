---
title: "Node Embeddings Report"
generated: "2026-12-24"
model_version: "v6.0.6"
dataset: "react-router-8.5.5"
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
| ["TS","Local","Module"] | 138 | 138 | 138 | 138 | 32 | 32 | 32 |

---

## 3. Embeddings with Community and Centrality

Sample of nodes showing FastRP embedding dimension count alongside Leiden community id and PageRank centrality.
Useful to verify that the embedding pipeline ran end-to-end and that the properties are co-located on the same nodes.

| nodeLabels | nodeName | embeddingDimensions | communityLeidenId | pageRankScore |
| --- | --- | --- | --- | --- |
| ["TS","Local","Module"] | ./index.ts | 32 | 4 | 9.071972413826275 |
| ["TS","Local","Module"] | ./index-react-server.ts | 32 | 3 | 6.078188361376878 |
| ["TS","Local","Module"] | ./config/routes.ts | 32 | 19 | 4.382253952019088 |
| ["TS","Local","Module"] | ./routes.ts | 32 | 19 | 3.9335120524908773 |
| ["TS","Local","Module"] | ./lib/router/utils.ts | 32 | 3 | 3.6343455629592345 |
| ["TS","Local","Module"] | ./lib/rsc/server.rsc.ts | 32 | 2 | 3.430246047920536 |
| ["TS","Local","Module"] | ./lib/router/router.ts | 32 | 3 | 1.932731612150721 |
| ["TS","Local","Module"] | ./lib/router/history.ts | 32 | 4 | 1.7057590744699571 |
| ["TS","Local","Module"] | ./utils.ts | 32 | 18 | 1.2538037408536684 |
| ["TS","Local","Module"] | ./config/is-react-router-repo.ts | 32 | 19 | 1.1570457473941609 |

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


![Module_Embeddings_FastRP_UMAP2D_Scatter](./Module_Embeddings_FastRP_UMAP2D_Scatter.svg)

![Module_Embeddings_HashGNN_UMAP2D_Scatter](./Module_Embeddings_HashGNN_UMAP2D_Scatter.svg)

![Module_Embeddings_Node2Vec_UMAP2D_Scatter](./Module_Embeddings_Node2Vec_UMAP2D_Scatter.svg)
