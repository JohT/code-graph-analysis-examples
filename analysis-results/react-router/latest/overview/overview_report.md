---
title: "Overview Report"
generated: "2026-12-21"
model_version: "v6.0.5"
dataset: "react-router-8.5.5"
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
| ["Git","Update","Change"] | 66425 | 29.943291440523627 |
| ["Type","TS","NotIdentified"] | 54265 | 24.46176454678231 |
| ["Git","Change","Create"] | 18790 | 8.470221244522982 |
| ["Commit","Git"] | 11491 | 5.1799527578932185 |
| ["Git","Change","Delete"] | 11405 | 5.141185380190771 |
| ["Type","TS","Declared"] | 11217 | 5.056438089399376 |
| ["Type","TS","Primitive"] | 10265 | 4.627292233902523 |
| ["File","Git"] | 6940 | 3.1284372238951295 |
| ["Type","TS","Union"] | 5631 | 2.538361672586956 |
| ["Type","TS","Literal"] | 3531 | 1.5917164031086026 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 121066 | 54.574550568888725 |
| Change | 99894 | 45.0305631187003 |
| TS | 96950 | 43.70345660758398 |
| Type | 90334 | 40.72107322526551 |
| Update | 66425 | 29.943291440523627 |
| NotIdentified | 54265 | 24.46176454678231 |
| Create | 18790 | 8.470221244522982 |
| Declared | 11494 | 5.181305108278187 |
| Commit | 11491 | 5.1799527578932185 |
| Delete | 11405 | 5.141185380190771 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGE | 99894 | 20.54924709948161 |
| MODIFIES | 99894 | 20.54924709948161 |
| CONTAINS | 74208 | 15.265366576154035 |
| UPDATES | 66425 | 13.664321566691351 |
| COMMITTED | 22982 | 4.727639266024849 |
| CREATES | 22064 | 4.538797004854769 |
| DELETES | 14598 | 3.002962231547766 |
| HAS_PARENT | 12599 | 2.5917468937710852 |
| DEPENDS_ON | 11628 | 2.392001974821032 |
| HAS_COMMIT | 11491 | 2.3638196330124246 |

[Full data](./Relationship_type_count.csv)


![Overview_General_Relationship_Type_Count_High](./Overview_General_Relationship_Type_Count_High.svg)

![Overview_General_Relationship_Type_Count_Low](./Overview_General_Relationship_Type_Count_Low.svg)

---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Update","Change"] | 66425 |
| ["Git","Update","Change"] | MODIFIES | ["Git"] | 66425 |
| ["Git","Update","Change"] | UPDATES | ["Git"] | 66425 |
| ["TS","Union"] | CONTAINS | ["TS","NotIdentified"] | 53956 |
| ["Git","Change","Create"] | MODIFIES | ["Git"] | 18790 |
| ["Git","Change","Create"] | CREATES | ["Git"] | 18790 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Change","Create"] | 18790 |
| ["Commit","Git"] | HAS_PARENT | ["Commit","Git"] | 12599 |
| ["Author","Person","Git","Committer"] | COMMITTED | ["Commit","Git"] | 11491 |
| ["Repository","Git"] | HAS_COMMIT | ["Commit","Git"] | 11491 |

[Full data](./Node_labels_and_their_relationships.csv)

---

### 2.5 Graph density

Statistical measures of the graph structure: node count, relationship count, and density metric.



---

### 2.6 Dependency node labels

Shows node labels present on dependency nodes — nodes that represent external dependencies not scanned as artifacts.

| sourceLabels | targetLabels | numberOfNodes | percentageOfTotalNodes |
| --- | --- | --- | --- |
| TS,Function | TS,ExternalDeclaration | 1304 | 0.59 |
| TS,Function | TS,Function | 924 | 0.42 |
| TS,Function | TS,ExternalModule | 498 | 0.22 |
| TS,Variable | TS,ExternalDeclaration | 434 | 0.2 |
| TS,Function | TS,Property | 395 | 0.18 |
| TS,Function | TS,Interface | 382 | 0.17 |
| TS,Function | TS,TypeAlias | 345 | 0.16 |
| TS,Function | TS,Variable | 341 | 0.15 |
| File,TS,Local,Module | TS,ExternalDeclaration | 312 | 0.14 |
| TS,TypeAlias | TS,TypeAlias | 197 | 0.09 |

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

| nodeCount | relationshipCount | projectCount | moduleCount | functionCount | objectCount | typeAliasCount | interfaceCount | classCount | methodCount |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 221836 | 486120 | 10 | 167 | 1453 | 1642 | 368 | 143 | 19 | 149 |

[Full data](./Overview_size_for_Typescript.csv)

### 4.2 TypeScript overview charts


![Overview_Typescript_Elements_Per_Module_Stacked](./Overview_Typescript_Elements_Per_Module_Stacked.svg)

![Overview_Typescript_Function_Elements_Per_Module_Normalized](./Overview_Typescript_Function_Elements_Per_Module_Normalized.svg)

![Overview_Typescript_Interface_Elements_Per_Module_Normalized](./Overview_Typescript_Interface_Elements_Per_Module_Normalized.svg)

![Overview_Typescript_TypeAlias_Elements_Per_Module_Normalized](./Overview_Typescript_TypeAlias_Elements_Per_Module_Normalized.svg)

![Overview_Typescript_Variable_Elements_Per_Module_Normalized](./Overview_Typescript_Variable_Elements_Per_Module_Normalized.svg)

---

## 5. SCIP

### 5.1 Artifact size

Overview of SCIP-indexed code: number of artifacts, modules, internal types, external types, and total reference count.

> No overview data available.
> Please run the analysis pipeline first to scan and import code artifacts into the graph database (e.g., `analyze.sh`), then start Neo4j and re-run the overview reports.

### 5.2 SCIP overview charts


