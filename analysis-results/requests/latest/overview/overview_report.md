---
title: "Overview Report"
generated: "2026-12-01"
model_version: "v6.0.0"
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
| ["Git","Commit","Log"] | 6444 | 74.1627344918863 |
| ["Git","Author","Log"] | 821 | 9.448728277132005 |
| ["File","Git","Log"] | 465 | 5.351593969386581 |
| ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 310 | 3.567729312924387 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 295 | 3.395097249395788 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | 282 | 3.245482794337668 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexClass"] | 41 | 0.47186097364483826 |
| ["SCIP","File","SemanticCodeIndexInternalFile"] | 19 | 0.2186672804695592 |
| ["SCIP","SemanticCodeIndexArtifact"] | 6 | 0.06905282541143976 |
| ["SemanticCodeIndexInternalSymbolMembers","WeaklyConnectedComponent"] | 2 | 0.023017608470479917 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 7731 | 88.97456554264012 |
| Log | 7730 | 88.96305673840487 |
| Commit | 6444 | 74.1627344918863 |
| Author | 821 | 9.448728277132005 |
| SCIP | 661 | 7.607319599493613 |
| File | 484 | 5.57026124985614 |
| SemanticCodeIndexInternalSymbol | 324 | 3.728852572217747 |
| SemanticCodeIndexExternalSymbol | 310 | 3.567729312924387 |
| SemanticCodeIndexExternalType | 310 | 3.567729312924387 |
| SemanticCodeIndexInternalSymbolMembers | 297 | 3.4181148578662675 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGED | 18279 | 38.760363875400245 |
| HAS_PARENT | 8037 | 17.042346105727432 |
| AUTHORED | 6444 | 13.66441188320363 |
| HAS_COMMIT | 6444 | 13.66441188320363 |
| DEPENDS_ON | 3180 | 6.743145528955237 |
| CONTAINS | 979 | 2.075955809071439 |
| HAS_AUTHOR | 821 | 1.740919018639072 |
| SIMILAR | 633 | 1.3422676477448632 |
| IN_WEAKLY_CONNECTED_COMPONENT | 613 | 1.2998579274369686 |
| HAS_FILE | 465 | 0.9860259971585487 |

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
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | IN_WEAKLY_CONNECTED_COMPONENT | ["SemanticCodeIndexInternalSymbolMembers","WeaklyConnectedComponent"] | 295 |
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
| StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | 883 | 10.16 |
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
| 8689 | 47159 | 6 | 1 | 42 | 0 | 0 | 310 | 3240 |

[Full data](./Overview_size_for_Scip.csv)

### 5.2 SCIP overview charts


