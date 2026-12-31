---
title: "Overview Report"
generated: "2026-12-31"
model_version: "v6.1.0"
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
| ["Git","Commit","Log"] | 11485 | 42.20874678427049 |
| ["File","Git","Log"] | 6940 | 25.505328923190003 |
| ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 2310 | 8.489525909592063 |
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 1910 | 7.019478133039324 |
| ["Git","Author","Log"] | 1414 | 5.196618890113928 |
| ["SCIP","SemanticCodeIndexInternalType","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexFile"] | 677 | 2.488055861815509 |
| ["SCIP","SemanticCodeIndexInternalSymbol","SemanticCodeIndexFunction","_SemanticCodeIndexFunction","SemanticCodeIndexInternalExecutable"] | 547 | 2.010290334435869 |
| ["SCIP","File","SemanticCodeIndexInternalFile"] | 447 | 1.6427783902976847 |
| ["SCIP","SemanticCodeIndexInternalSymbol","_SemanticCodeIndexProperty"] | 443 | 1.6280779125321572 |
| ["SemanticCodeIndexInternalSymbolMembers","WeaklyConnectedComponent"] | 223 | 0.8195516354281513 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 19840 | 72.9143697170158 |
| Log | 19839 | 72.91069459757442 |
| Commit | 11485 | 42.20874678427049 |
| File | 7387 | 27.148107313487692 |
| SCIP | 5178 | 19.02976846747519 |
| SemanticCodeIndexExternalSymbol | 2310 | 8.489525909592063 |
| SemanticCodeIndexExternalType | 2310 | 8.489525909592063 |
| SemanticCodeIndexInternalSymbol | 2184 | 8.026460859977949 |
| SemanticCodeIndexInternalSymbolMembers | 2133 | 7.839029768467475 |
| StronglyConnectedComponent | 1957 | 7.192208746784271 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGED | 98329 | 48.599290254342 |
| DEPENDS_ON | 29238 | 14.450935618753894 |
| HAS_PARENT | 12585 | 6.220159544497495 |
| AUTHORED | 11485 | 5.676482508426995 |
| HAS_COMMIT | 11485 | 5.676482508426995 |
| CONTAINS | 7279 | 3.5976592232337907 |
| HAS_FILE | 6940 | 3.4301078457538825 |
| RESOLVES_TO | 5356 | 2.647212913812362 |
| IN_WEAKLY_CONNECTED_COMPONENT | 3974 | 1.964156855767425 |
| CHANGED_TOGETHER_WITH | 3312 | 1.6369621304231783 |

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
| ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | DEPENDS_ON | ["StronglyConnectedComponent","SemanticCodeIndexInternalSymbolMembers"] | 5492 |
| ["Git","Log"] | RESOLVES_TO | ["SCIP","SemanticCodeIndexInternalFile"] | 5356 |
| ["Git","Log"] | CHANGED_TOGETHER_WITH | ["Git","Log"] | 3312 |
| ["SCIP","SemanticCodeIndexArtifact"] | CONTAINS | ["SCIP","SemanticCodeIndexExternalSymbol","SemanticCodeIndexExternalType"] | 2310 |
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
| StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | StronglyConnectedComponent,SemanticCodeIndexInternalSymbolMembers | 5492 | 20.18 |
| SCIP,File,SemanticCodeIndexInternalFile | SCIP,File,SemanticCodeIndexInternalFile | 483 | 1.78 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexVariable,_SemanticCodeIndexVariable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 305 | 1.12 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 270 | 0.99 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 228 | 0.84 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 222 | 0.82 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 215 | 0.79 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 163 | 0.6 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 153 | 0.56 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 148 | 0.54 |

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
| 27210 | 202326 | 112 | 124 | 801 | 623 | 107 | 2310 | 52881 |

[Full data](./Overview_size_for_Scip.csv)

### 5.2 SCIP overview charts


![Overview_Scip_TypeScript_Types_Per_Project_Normalized](./Overview_Scip_TypeScript_Types_Per_Project_Normalized.svg)

![Overview_Scip_Types_Per_Module_Stacked](./Overview_Scip_Types_Per_Module_Stacked.svg)

![Overview_Scip_Types_Per_Project_Stacked](./Overview_Scip_Types_Per_Project_Stacked.svg)
