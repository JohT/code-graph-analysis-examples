---
title: "Overview Report"
generated: "2026-12-27"
model_version: "v6.0.7"
dataset: "hyperfine-2.0.0"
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
| ["Git","Commit","Log"] | 1211 | 40.29950083194676 |
| ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 697 | 23.19467554076539 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 289 | 9.61730449251248 |
| ["File","Git","Log"] | 151 | 5.02495840266223 |
| ["Git","Author","Log"] | 142 | 4.7254575707154745 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | 105 | 3.494176372712146 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | 98 | 3.2612312811980035 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | 49 | 1.6306156405990018 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexFile"] | 43 | 1.4309484193011648 |
| ["SCIP","File","SemanticCodeIndexInternalFile"] | 43 | 1.4309484193011648 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 1505 | 50.08319467554077 |
| Log | 1504 | 50.04991680532446 |
| Commit | 1211 | 40.29950083194676 |
| SCIP | 1202 | 40.0 |
| SemanticCodeIndexExternalSymbol | 697 | 23.19467554076539 |
| SemanticCodeIndexExternalType | 697 | 23.19467554076539 |
| SemanticCodeIndexInternalSymbol | 416 | 13.843594009983363 |
| SemanticCodeIndexInternalSymbolMembers | 294 | 9.78369384359401 |
| StronglyConnectedComponent | 292 | 9.717138103161398 |
| File | 194 | 6.455906821963395 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| DEPENDS_ON | 5002 | 30.311477396679194 |
| CONTAINS_CHANGED | 3168 | 19.197673009332203 |
| CONTAINS | 1578 | 9.56247727548176 |
| HAS_PARENT | 1249 | 7.568779541873711 |
| AUTHORED | 1211 | 7.338504423706217 |
| HAS_COMMIT | 1211 | 7.338504423706217 |
| IN_WEAKLY_CONNECTED_COMPONENT | 637 | 3.8601381650709006 |
| SIMILAR | 562 | 3.405647800266634 |
| BELONGS_TO | 416 | 2.520906556780996 |
| SOURCE_FILE | 416 | 2.520906556780996 |

[Full data](./Relationship_type_count.csv)


![Overview_General_Relationship_Type_Count_High](./Overview_General_Relationship_Type_Count_High.svg)

![Overview_General_Relationship_Type_Count_Low](./Overview_General_Relationship_Type_Count_Low.svg)

---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Git","Commit","Log"] | CONTAINS_CHANGED | ["Git","Log"] | 3168 |
| ["Git","Commit","Log"] | HAS_PARENT | ["Git","Commit","Log"] | 1249 |
| ["Git","Author","Log"] | AUTHORED | ["Git","Commit","Log"] | 1211 |
| ["Git","Repository"] | HAS_COMMIT | ["Git","Commit","Log"] | 1211 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | DEPENDS_ON | ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 916 |
| ["SCIP","SemanticCodeIndexArtifact"] | CONTAINS | ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 697 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | IN_WEAKLY_CONNECTED_COMPONENT | ["SemanticCodeIndexInternalSymbolMembers","WeaklyConnectedComponent"] | 289 |
| ["Git","Log"] | CHANGED_TOGETHER_WITH | ["Git","Log"] | 241 |
| ["SCIP","SemanticCodeIndexInternalFile"] | DEPENDS_ON | ["SCIP","SemanticCodeIndexInternalFile"] | 174 |
| ["Git","Repository"] | HAS_FILE | ["Git","Log"] | 151 |

[Full data](./Node_labels_and_their_relationships.csv)

---

### 2.5 Graph density

Statistical measures of the graph structure: node count, relationship count, and density metric.



---

### 2.6 Dependency node labels

Shows node labels present on dependency nodes — nodes that represent external dependencies not scanned as artifacts.

| sourceLabels | targetLabels | numberOfNodes | percentageOfTotalNodes |
| --- | --- | --- | --- |
| StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | 916 | 30.48 |
| SCIP,File,SemanticCodeIndexInternalFile | SCIP,File,SemanticCodeIndexInternalFile | 174 | 5.79 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 106 | 3.53 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 75 | 2.5 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 66 | 2.2 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexMethod,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 65 | 2.16 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexMethod,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 59 | 1.96 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 54 | 1.8 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 51 | 1.7 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexMethod,SemanticCodeIndexInternalExecutable,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 49 | 1.63 |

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
| 3005 | 16502 | 35 | 10 | 86 | 147 | 3 | 697 | 8580 |

[Full data](./Overview_size_for_Scip.csv)

### 5.2 SCIP overview charts


