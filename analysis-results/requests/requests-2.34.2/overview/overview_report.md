---
title: "Overview Report"
generated: "2026-12-06"
model_version: "v6.0.4"
dataset: "requests-2.34.2"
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
| ["Git","Commit","Log"] | 6444 | 73.98392652123995 |
| ["Git","Author","Log"] | 821 | 9.425947187141217 |
| ["File","Git","Log"] | 465 | 5.3386911595866815 |
| ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 310 | 3.5591274397244548 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 297 | 3.409873708381171 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | 282 | 3.2376578645235363 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | 41 | 0.4707233065442021 |
| ["SCIP","File","SemanticCodeIndexInternalFile"] | 19 | 0.21814006888633755 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexFile"] | 18 | 0.20665901262916186 |
| ["SCIP","SemanticCodeIndexArtifact"] | 6 | 0.06888633754305395 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 7731 | 88.76004592422503 |
| Log | 7730 | 88.74856486796784 |
| Commit | 6444 | 73.98392652123995 |
| Author | 821 | 9.425947187141217 |
| SCIP | 678 | 7.784156142365098 |
| File | 484 | 5.556831228473019 |
| SemanticCodeIndexInternalSymbol | 341 | 3.9150401836969 |
| SemanticCodeIndexExternalSymbol | 310 | 3.5591274397244548 |
| SemanticCodeIndexExternalType | 310 | 3.5591274397244548 |
| SemanticCodeIndexInternalSymbolMembers | 301 | 3.455797933409874 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGED | 18279 | 38.67507352474451 |
| HAS_PARENT | 8037 | 17.004845227768023 |
| AUTHORED | 6444 | 13.634343990013328 |
| HAS_COMMIT | 6444 | 13.634343990013328 |
| DEPENDS_ON | 3210 | 6.7917821551742374 |
| CONTAINS | 1013 | 2.143325645854051 |
| HAS_AUTHOR | 821 | 1.7370882085352177 |
| SIMILAR | 633 | 1.3393140511605273 |
| IN_WEAKLY_CONNECTED_COMPONENT | 617 | 1.305460931383958 |
| HAS_FILE | 465 | 0.9838562935065486 |

[Full data](./Relationship_type_count.csv)


![Overview_General_Relationship_Type_Count_High](./Overview_General_Relationship_Type_Count_High.svg)

![Overview_General_Relationship_Type_Count_Low](./Overview_General_Relationship_Type_Count_Low.svg)

---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Git","Commit","Log"] | CONTAINS_CHANGED | ["Git","Log"] | 18279 |
| ["Git","Commit","Log"] | HAS_PARENT | ["Git","Commit","Log"] | 8037 |
| ["Git","Author","Log"] | AUTHORED | ["Git","Commit","Log"] | 6444 |
| ["Git","Repository"] | HAS_COMMIT | ["Git","Commit","Log"] | 6444 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | DEPENDS_ON | ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 883 |
| ["Git","Repository"] | HAS_AUTHOR | ["Git","Author","Log"] | 821 |
| ["Git","Repository"] | HAS_FILE | ["Git","Log"] | 465 |
| ["SCIP","SemanticCodeIndexArtifact"] | CONTAINS | ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 310 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | IN_WEAKLY_CONNECTED_COMPONENT | ["SemanticCodeIndexInternalSymbolMembers","WeaklyConnectedComponent"] | 297 |
| ["Git","Log"] | HAS_NEW_NAME | ["Git","Log"] | 111 |

[Full data](./Node_labels_and_their_relationships.csv)

---

### 2.5 Graph density

Statistical measures of the graph structure: node count, relationship count, and density metric.



---

### 2.6 Dependency node labels

Shows node labels present on dependency nodes — nodes that represent external dependencies not scanned as artifacts.

| sourceLabels | targetLabels | numberOfNodes | percentageOfTotalNodes |
| --- | --- | --- | --- |
| StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | 883 | 10.14 |
| SCIP,File,SemanticCodeIndexInternalFile | SCIP,File,SemanticCodeIndexInternalFile | 67 | 0.77 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 34 | 0.39 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 33 | 0.38 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 31 | 0.36 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexInternalType,_SemanticCodeIndexClass | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 26 | 0.3 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 23 | 0.26 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 22 | 0.25 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 20 | 0.23 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexInternalType,_SemanticCodeIndexClass | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 19 | 0.22 |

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
| 8710 | 47263 | 6 | 1 | 59 | 0 | 0 | 310 | 3277 |

[Full data](./Overview_size_for_Scip.csv)

### 5.2 SCIP overview charts


