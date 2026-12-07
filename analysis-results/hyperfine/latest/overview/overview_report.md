---
title: "Overview Report"
generated: "2026-12-07"
model_version: "v6.0.4"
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
| ["Git","Commit","Log"] | 1211 | 40.33977348434377 |
| ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 697 | 23.217854763491005 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 288 | 9.593604263824117 |
| ["File","Git","Log"] | 151 | 5.02998001332445 |
| ["Git","Author","Log"] | 142 | 4.730179880079946 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexUnknown"] | 105 | 3.4976682211858763 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexMethod","SemanticCodeIndexInternalExecutable"] | 98 | 3.264490339773484 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | 48 | 1.5989340439706863 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexFile"] | 43 | 1.4323784143904064 |
| ["SCIP","File","SemanticCodeIndexInternalFile"] | 43 | 1.4323784143904064 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 1505 | 50.13324450366422 |
| Log | 1504 | 50.099933377748165 |
| Commit | 1211 | 40.33977348434377 |
| SCIP | 1201 | 40.006662225183206 |
| SemanticCodeIndexExternalSymbol | 697 | 23.217854763491005 |
| SemanticCodeIndexExternalType | 697 | 23.217854763491005 |
| SemanticCodeIndexInternalSymbol | 415 | 13.824117255163223 |
| SemanticCodeIndexInternalSymbolMembers | 292 | 9.726848767488342 |
| StronglyConnectedComponent | 291 | 9.693537641572284 |
| File | 194 | 6.4623584277148565 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| DEPENDS_ON | 4998 | 30.303765233735525 |
| CONTAINS_CHANGED | 3168 | 19.208148911659492 |
| CONTAINS | 1578 | 9.5676953859213 |
| HAS_PARENT | 1249 | 7.572909719274843 |
| AUTHORED | 1211 | 7.34250894318802 |
| HAS_COMMIT | 1211 | 7.34250894318802 |
| IN_WEAKLY_CONNECTED_COMPONENT | 635 | 3.8501182319772025 |
| SIMILAR | 562 | 3.4075062147577757 |
| BELONGS_TO | 415 | 2.516219002000849 |
| SOURCE_FILE | 415 | 2.516219002000849 |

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
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | IN_WEAKLY_CONNECTED_COMPONENT | ["SemanticCodeIndexInternalSymbolMembers","WeaklyConnectedComponent"] | 288 |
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
| StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | 916 | 30.51 |
| SCIP,File,SemanticCodeIndexInternalFile | SCIP,File,SemanticCodeIndexInternalFile | 174 | 5.8 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 106 | 3.53 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 75 | 2.5 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 66 | 2.2 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexMethod,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 65 | 2.17 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexMethod,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 59 | 1.97 |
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
| 3002 | 16493 | 35 | 10 | 86 | 146 | 3 | 697 | 8580 |

[Full data](./Overview_size_for_Scip.csv)

### 5.2 SCIP overview charts


