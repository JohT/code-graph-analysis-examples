---
title: "Overview Report"
generated: "2026-12-07"
model_version: "v6.0.4"
dataset: "coredns-1.15.0"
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
| ["File","Git","Log"] | 20872 | 57.196097774854756 |
| ["Git","Commit","Log"] | 5168 | 14.162008111366875 |
| ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 2596 | 7.113887975446673 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 2428 | 6.653513098761373 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | 847 | 2.3210566699550585 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | 831 | 2.277211443604078 |
| ["SCIP","File","SemanticCodeIndexInternalFile"] | 737 | 2.019620738792064 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexInternalType","_SemanticCodeIndexFile"] | 727 | 1.992217472322701 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | 564 | 1.5455442288720815 |
| ["Git","Author","Log"] | 563 | 1.5428039022251452 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 26604 | 72.90365011509373 |
| Log | 26603 | 72.90090978844678 |
| File | 21609 | 59.215718513646834 |
| SCIP | 7283 | 19.95779896963718 |
| Commit | 5168 | 14.162008111366875 |
| SemanticCodeIndexInternalSymbol | 3790 | 10.385837991888632 |
| SemanticCodeIndexInternalSymbolMembers | 2605 | 7.1385509152691 |
| SemanticCodeIndexExternalSymbol | 2596 | 7.113887975446673 |
| SemanticCodeIndexExternalType | 2596 | 7.113887975446673 |
| StronglyConnectedComponent | 2428 | 6.653513098761373 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGED | 111504 | 47.16292408099043 |
| DEPENDS_ON | 37825 | 15.998866438544473 |
| HAS_FILE | 20872 | 8.82824429095308 |
| RESOLVES_TO | 20300 | 8.586305054922743 |
| CONTAINS | 11015 | 4.6590221763534005 |
| HAS_PARENT | 5207 | 2.202408395122302 |
| AUTHORED | 5168 | 2.185912538120234 |
| HAS_COMMIT | 5168 | 2.185912538120234 |
| IN_WEAKLY_CONNECTED_COMPONENT | 4859 | 2.0552145941807693 |
| BELONGS_TO | 3790 | 1.6030589240471529 |

[Full data](./Relationship_type_count.csv)


![Overview_General_Relationship_Type_Count_High](./Overview_General_Relationship_Type_Count_High.svg)

![Overview_General_Relationship_Type_Count_Low](./Overview_General_Relationship_Type_Count_Low.svg)

---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Git","Commit","Log"] | CONTAINS_CHANGED | ["Git","Log"] | 111504 |
| ["Git","Repository"] | HAS_FILE | ["Git","Log"] | 20872 |
| ["Git","Log"] | RESOLVES_TO | ["SCIP","SemanticCodeIndexInternalFile"] | 20300 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | DEPENDS_ON | ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 6345 |
| ["Git","Commit","Log"] | HAS_PARENT | ["Git","Commit","Log"] | 5207 |
| ["Git","Author","Log"] | AUTHORED | ["Git","Commit","Log"] | 5168 |
| ["Git","Repository"] | HAS_COMMIT | ["Git","Commit","Log"] | 5168 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | DEPENDS_ON | ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 5114 |
| ["SCIP","SemanticCodeIndexInternalFile"] | DEPENDS_ON | ["SCIP","SemanticCodeIndexInternalFile"] | 4034 |
| ["SCIP","SemanticCodeIndexArtifact"] | CONTAINS | ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 2596 |

[Full data](./Node_labels_and_their_relationships.csv)

---

### 2.5 Graph density

Statistical measures of the graph structure: node count, relationship count, and density metric.



---

### 2.6 Dependency node labels

Shows node labels present on dependency nodes — nodes that represent external dependencies not scanned as artifacts.

| sourceLabels | targetLabels | numberOfNodes | percentageOfTotalNodes |
| --- | --- | --- | --- |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 6345 | 17.39 |
| StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | 5114 | 14.01 |
| SCIP,File,SemanticCodeIndexInternalFile | SCIP,File,SemanticCodeIndexInternalFile | 4034 | 11.05 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 1228 | 3.37 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexTypeAlias,_SemanticCodeIndexTypeAlias | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 827 | 2.27 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexVariable,_SemanticCodeIndexVariable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 716 | 1.96 |
| SCIP,SemanticCodeIndexModule | SCIP,SemanticCodeIndexModule | 572 | 1.57 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexMethod,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 460 | 1.26 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexPackage | 333 | 0.91 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | 197 | 0.54 |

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
| 36492 | 236423 | 53 | 106 | 968 | 1457 | 210 | 2596 | 95161 |

[Full data](./Overview_size_for_Scip.csv)

### 5.2 SCIP overview charts


