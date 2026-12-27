---
title: "Overview Report"
generated: "2026-12-27"
model_version: "v6.0.7"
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
| ["Git","Update","Change"] | 66425 | 29.94342642053779 |
| ["Type","TS","NotIdentified"] | 54265 | 24.46187481686839 |
| ["Git","Change","Create"] | 18790 | 8.470259427051637 |
| ["Commit","Git"] | 11491 | 5.179976108368833 |
| ["Git","Change","Delete"] | 11405 | 5.141208555908671 |
| ["Type","TS","Declared"] | 11217 | 5.056460883088782 |
| ["Type","TS","Primitive"] | 10265 | 4.627313093064665 |
| ["File","Git"] | 6940 | 3.128451326436315 |
| ["Type","TS","Union"] | 5631 | 2.5383731151531546 |
| ["Type","TS","Literal"] | 3531 | 1.5917235783352492 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 121066 | 54.57479658304596 |
| Change | 99894 | 45.030766109946576 |
| TS | 96950 | 43.70365361642662 |
| Type | 90334 | 40.7212567899565 |
| Update | 66425 | 29.94342642053779 |
| NotIdentified | 54265 | 24.46187481686839 |
| Create | 18790 | 8.470259427051637 |
| Declared | 11494 | 5.181328464850001 |
| Commit | 11491 | 5.179976108368833 |
| Delete | 11405 | 5.141208555908671 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGE | 99894 | 20.548908929335482 |
| MODIFIES | 99894 | 20.548908929335482 |
| CONTAINS | 74208 | 15.265115360563472 |
| UPDATES | 66425 | 13.664096698811838 |
| COMMITTED | 22982 | 4.727561465293092 |
| CREATES | 22064 | 4.538722311819109 |
| DELETES | 14598 | 3.0029128130862652 |
| HAS_PARENT | 12599 | 2.591704242504032 |
| DEPENDS_ON | 11634 | 2.3931968535036043 |
| HAS_COMMIT | 11491 | 2.363780732646546 |

[Full data](./Relationship_type_count.csv)


![Overview_General_Relationship_Type_Count_High](./Overview_General_Relationship_Type_Count_High.svg)

![Overview_General_Relationship_Type_Count_Low](./Overview_General_Relationship_Type_Count_Low.svg)

---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Git","Update","Change"] | MODIFIES | ["Git"] | 66425 |
| ["Git","Update","Change"] | UPDATES | ["Git"] | 66425 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Update","Change"] | 66425 |
| ["TS","Union"] | CONTAINS | ["TS","NotIdentified"] | 53956 |
| ["Git","Change","Create"] | MODIFIES | ["Git"] | 18790 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Change","Create"] | 18790 |
| ["Git","Change","Create"] | CREATES | ["Git"] | 18790 |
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
| 221835 | 486128 | 10 | 167 | 1453 | 1642 | 368 | 143 | 19 | 149 |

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


