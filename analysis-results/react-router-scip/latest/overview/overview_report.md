---
title: "Overview Report"
generated: "2026-12-05"
model_version: "v6.0.2"
dataset: "react-router-scip-8.5.3"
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
| ["Git","Commit","Log"] | 11404 | 43.10064628292831 |
| ["File","Git","Log"] | 6852 | 25.89667032011792 |
| ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 2111 | 7.978381647076609 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 1849 | 6.9881703768094035 |
| ["Git","Author","Log"] | 1395 | 5.272308099323482 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | 778 | 2.9403983521675046 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | 534 | 2.0182168638270532 |
| ["SCIP","File","SemanticCodeIndexInternalFile"] | 433 | 1.6364941985713743 |
| ["SemanticCodeIndexInternalSymbolMembers","WeaklyConnectedComponent"] | 224 | 0.8465928417551684 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexFile"] | 198 | 0.7483276011943006 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 19652 | 74.27340413469898 |
| Log | 19651 | 74.26962470236971 |
| Commit | 11404 | 43.10064628292831 |
| File | 7285 | 27.53316451868929 |
| SCIP | 4684 | 17.702861030273255 |
| SemanticCodeIndexExternalSymbol | 2111 | 7.978381647076609 |
| SemanticCodeIndexExternalType | 2111 | 7.978381647076609 |
| SemanticCodeIndexInternalSymbolMembers | 2073 | 7.834763218564572 |
| SemanticCodeIndexInternalSymbol | 1891 | 7.1469065346384975 |
| StronglyConnectedComponent | 1885 | 7.124229940662913 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGED | 97888 | 49.349156575484734 |
| DEPENDS_ON | 27786 | 14.008005727018825 |
| HAS_PARENT | 12504 | 6.303753818852781 |
| AUTHORED | 11404 | 5.7492009397150605 |
| HAS_COMMIT | 11404 | 5.7492009397150605 |
| HAS_FILE | 6852 | 3.4543602980469656 |
| CONTAINS | 6480 | 3.2668205971022095 |
| RESOLVES_TO | 5336 | 2.6900856027989795 |
| IN_WEAKLY_CONNECTED_COMPONENT | 3829 | 1.9303481583803024 |
| CHANGED_TOGETHER_WITH | 3272 | 1.6495427459442018 |

[Full data](./Relationship_type_count.csv)



---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Git","Commit","Log"] | CONTAINS_CHANGED | ["Git","Log"] | 97888 |
| ["Git","Commit","Log"] | HAS_PARENT | ["Git","Commit","Log"] | 12504 |
| ["Git","Author","Log"] | AUTHORED | ["Git","Commit","Log"] | 11404 |
| ["Git","Repository"] | HAS_COMMIT | ["Git","Commit","Log"] | 11404 |
| ["Git","Repository"] | HAS_FILE | ["Git","Log"] | 6852 |
| ["Git","Log"] | RESOLVES_TO | ["SCIP","SemanticCodeIndexInternalFile"] | 5336 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | DEPENDS_ON | ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 5317 |
| ["Git","Log"] | CHANGED_TOGETHER_WITH | ["Git","Log"] | 3272 |
| ["SCIP","SemanticCodeIndexArtifact"] | CONTAINS | ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 2111 |
| ["Git","Log"] | HAS_NEW_NAME | ["Git","Log"] | 1924 |

[Full data](./Node_labels_and_their_relationships.csv)

---

### 2.5 Graph density

Statistical measures of the graph structure: node count, relationship count, and density metric.



---

### 2.6 Dependency node labels

Shows node labels present on dependency nodes — nodes that represent external dependencies not scanned as artifacts.

| sourceLabels | targetLabels | numberOfNodes | percentageOfTotalNodes |
| --- | --- | --- | --- |
| StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | 5317 | 20.1 |
| SCIP,File,SemanticCodeIndexInternalFile | SCIP,File,SemanticCodeIndexInternalFile | 468 | 1.77 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 270 | 1.02 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 267 | 1.01 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 214 | 0.81 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 206 | 0.78 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 155 | 0.59 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 152 | 0.57 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 149 | 0.56 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 134 | 0.51 |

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
| 26459 | 198358 | 124 | 124 | 322 | 598 | 0 | 2111 | 50718 |

[Full data](./Overview_size_for_Scip.csv)

### 5.2 SCIP overview charts


![Overview_Scip_TypeScript_Types_Per_Project_Normalized](./Overview_Scip_TypeScript_Types_Per_Project_Normalized.svg)

![Overview_Scip_Types_Per_Module_Stacked](./Overview_Scip_Types_Per_Module_Stacked.svg)

![Overview_Scip_Types_Per_Project_Stacked](./Overview_Scip_Types_Per_Project_Stacked.svg)
