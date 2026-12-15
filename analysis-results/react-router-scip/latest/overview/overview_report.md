---
title: "Overview Report"
generated: "2026-12-15"
model_version: "v6.0.5"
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
| ["Git","Commit","Log"] | 11404 | 42.73882247123637 |
| ["File","Git","Log"] | 6852 | 25.679271446239177 |
| ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 2111 | 7.911404264887755 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 1849 | 6.929505677772364 |
| ["Git","Author","Log"] | 1395 | 5.228047820709815 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | 778 | 2.9157141250983774 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | 534 | 2.0012742195405315 |
| ["SCIP","File","SemanticCodeIndexInternalFile"] | 433 | 1.6227560619120789 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexFile"] | 422 | 1.581531312071356 |
| ["SemanticCodeIndexInternalSymbolMembers","WeaklyConnectedComponent"] | 224 | 0.8394858149383502 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 19652 | 73.64988944271633 |
| Log | 19651 | 73.64614173818536 |
| Commit | 11404 | 42.73882247123637 |
| File | 7285 | 27.302027508151255 |
| SCIP | 4908 | 18.39373383802421 |
| SemanticCodeIndexInternalSymbol | 2115 | 7.926395083011656 |
| SemanticCodeIndexExternalSymbol | 2111 | 7.911404264887755 |
| SemanticCodeIndexExternalType | 2111 | 7.911404264887755 |
| SemanticCodeIndexInternalSymbolMembers | 2073 | 7.7689914927107155 |
| StronglyConnectedComponent | 1885 | 7.064423040887456 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGED | 97888 | 49.12724462244171 |
| DEPENDS_ON | 27786 | 13.94501490559788 |
| HAS_PARENT | 12504 | 6.275407269113795 |
| AUTHORED | 11404 | 5.723348088369619 |
| HAS_COMMIT | 11404 | 5.723348088369619 |
| CONTAINS | 6928 | 3.476969094723318 |
| HAS_FILE | 6852 | 3.43882682405372 |
| RESOLVES_TO | 5336 | 2.6779888985917473 |
| IN_WEAKLY_CONNECTED_COMPONENT | 3829 | 1.9216678209722264 |
| CHANGED_TOGETHER_WITH | 3272 | 1.6421251267226755 |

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
| StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | 5317 | 19.93 |
| SCIP,File,SemanticCodeIndexInternalFile | SCIP,File,SemanticCodeIndexInternalFile | 468 | 1.75 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 274 | 1.03 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 270 | 1.01 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 267 | 1 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 261 | 0.98 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 150 | 0.56 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable,SemanticCodeIndexInternalType,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 134 | 0.5 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 123 | 0.46 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown,SemanticCodeIndexInternalType,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 121 | 0.45 |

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
| 26683 | 199254 | 124 | 124 | 546 | 598 | 0 | 2111 | 50718 |

[Full data](./Overview_size_for_Scip.csv)

### 5.2 SCIP overview charts


![Overview_Scip_TypeScript_Types_Per_Project_Normalized](./Overview_Scip_TypeScript_Types_Per_Project_Normalized.svg)

![Overview_Scip_Types_Per_Module_Stacked](./Overview_Scip_Types_Per_Module_Stacked.svg)

![Overview_Scip_Types_Per_Project_Stacked](./Overview_Scip_Types_Per_Project_Stacked.svg)
