---
title: "Overview Report"
generated: "2026-12-21"
model_version: "v6.0.5"
dataset: "react-router-scip-8.5.5"
authors: ["JohT/code-graph-analysis-pipeline"]
---

# Overview Report

## 1. Overview

High-level summary of graph database contents: general graph structure (node labels, relationships), Java artifacts, and TypeScript modules.

## 📚 Table of Contents

1. [Overview](#1-overview)
1. [General](#2-general)
1. [Java](#3-java)
1. [TypeScript](#4-typescript)
1. [SCIP](#5-scip)

---

## 2. General

### 2.1 Node label combinations

Shows how many nodes carry each combination of labels and their share of the total node count.

| nodeLabels | nodesWithThatLabels | nodesWithThatLabelsPercent |
| --- | --- | --- |
| ["Git","Commit","Log"] | 11485 | 42.5480680176342 |
| ["File","Git","Log"] | 6940 | 25.71036935501797 |
| ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 2140 | 7.927981328492573 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 1881 | 6.968473307894639 |
| ["Git","Author","Log"] | 1414 | 5.238395139480606 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | 792 | 2.93409402437669 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | 545 | 2.019041973845071 |
| ["SCIP","File","SemanticCodeIndexInternalFile"] | 447 | 1.6559848849701777 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexFile"] | 436 | 1.6152335790760568 |
| ["SemanticCodeIndexInternalSymbolMembers","WeaklyConnectedComponent"] | 232 | 0.8594820879487274 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 19840 | 73.50053717630497 |
| Log | 19839 | 73.49683251213277 |
| Commit | 11485 | 42.5480680176342 |
| File | 7387 | 27.366354239988144 |
| SCIP | 4990 | 18.486274219242027 |
| SemanticCodeIndexInternalSymbol | 2154 | 7.979846626903271 |
| SemanticCodeIndexExternalSymbol | 2140 | 7.927981328492573 |
| SemanticCodeIndexExternalType | 2140 | 7.927981328492573 |
| SemanticCodeIndexInternalSymbolMembers | 2113 | 7.827955395843366 |
| StronglyConnectedComponent | 1917 | 7.10184121809358 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGED | 98329 | 48.86058714793982 |
| DEPENDS_ON | 28582 | 14.20265945817018 |
| HAS_PARENT | 12585 | 6.253602591878515 |
| AUTHORED | 11485 | 5.707002444793385 |
| HAS_COMMIT | 11485 | 5.707002444793385 |
| CONTAINS | 7049 | 3.5027131243664402 |
| HAS_FILE | 6940 | 3.4485500188825506 |
| RESOLVES_TO | 5356 | 2.661445807079963 |
| IN_WEAKLY_CONNECTED_COMPONENT | 3893 | 1.9344676114567392 |
| CHANGED_TOGETHER_WITH | 3312 | 1.6457633519508659 |

[Full data](./Relationship_type_count.csv)



---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Git","Commit","Log"] | CONTAINS_CHANGED | ["Git","Log"] | 98329 |
| ["Git","Commit","Log"] | HAS_PARENT | ["Git","Commit","Log"] | 12585 |
| ["Git","Author","Log"] | AUTHORED | ["Git","Commit","Log"] | 11485 |
| ["Git","Repository"] | HAS_COMMIT | ["Git","Commit","Log"] | 11485 |
| ["Git","Repository"] | HAS_FILE | ["Git","Log"] | 6940 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | DEPENDS_ON | ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 5405 |
| ["Git","Log"] | RESOLVES_TO | ["SCIP","SemanticCodeIndexInternalFile"] | 5356 |
| ["Git","Log"] | CHANGED_TOGETHER_WITH | ["Git","Log"] | 3312 |
| ["SCIP","SemanticCodeIndexArtifact"] | CONTAINS | ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 2140 |
| ["Git","Log"] | HAS_NEW_NAME | ["Git","Log"] | 1933 |

[Full data](./Node_labels_and_their_relationships.csv)

---

### 2.5 Graph density

Statistical measures of the graph structure: node count, relationship count, and density metric.



---

### 2.6 Dependency node labels

Shows node labels present on dependency nodes — nodes that represent external dependencies not scanned as artifacts.

| sourceLabels | targetLabels | numberOfNodes | percentageOfTotalNodes |
| --- | --- | --- | --- |
| StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | 5405 | 20.02 |
| SCIP,File,SemanticCodeIndexInternalFile | SCIP,File,SemanticCodeIndexInternalFile | 475 | 1.76 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 270 | 1 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 267 | 0.99 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 240 | 0.89 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 197 | 0.73 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 191 | 0.71 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 177 | 0.66 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 175 | 0.65 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 162 | 0.6 |

[Full data](./Dependency_node_labels.csv)

---

## 3. Java

### 3.1 Artifact size

Overview of scanned Java artifacts: number of packages, types, methods, and lines of code.

> No overview data available.
> Please run the analysis pipeline first to scan and import code artifacts into the graph database (e.g., `analyze.sh`), then start Neo4j and re-run the overview reports.

### 3.2 Java overview charts



---

## 4. TypeScript

### 4.1 Module size

Overview of scanned TypeScript modules: number of exported language elements per module.

> No overview data available.
> Please run the analysis pipeline first to scan and import code artifacts into the graph database (e.g., `analyze.sh`), then start Neo4j and re-run the overview reports.

### 4.2 TypeScript overview charts



---

## 5. SCIP

### 5.1 Artifact size

Overview of SCIP-indexed code: number of artifacts, modules, internal types, external types, and total reference count.

| nodeCount | relationshipCount | artifactCount | moduleCount | internalTypeCount | functionCount | variableCount | externalTypeCount | totalReferenceCount |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 26993 | 201244 | 124 | 124 | 560 | 609 | 0 | 2140 | 52504 |

[Full data](./Overview_size_for_Scip.csv)

### 5.2 SCIP overview charts


![Overview_Scip_TypeScript_Types_Per_Project_Normalized](./Overview_Scip_TypeScript_Types_Per_Project_Normalized.svg)

![Overview_Scip_Types_Per_Module_Stacked](./Overview_Scip_Types_Per_Module_Stacked.svg)

![Overview_Scip_Types_Per_Project_Stacked](./Overview_Scip_Types_Per_Project_Stacked.svg)
