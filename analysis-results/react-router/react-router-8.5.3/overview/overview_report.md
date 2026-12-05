---
title: "Overview Report"
generated: "2026-12-05"
model_version: "v6.0.2"
dataset: "react-router-8.5.3"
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
| ["Git","Update","Change"] | 66130 | 29.93757158443228 |
| ["Type","TS","NotIdentified"] | 54262 | 24.564834557908128 |
| ["Git","Change","Create"] | 18710 | 8.4701642876868 |
| ["Commit","Git"] | 11410 | 5.165396821085322 |
| ["Git","Change","Delete"] | 11348 | 5.1373289330128165 |
| ["Type","TS","Declared"] | 11178 | 5.060368594749494 |
| ["Type","TS","Primitive"] | 10189 | 4.612640509205815 |
| ["File","Git"] | 6852 | 3.101954339884016 |
| ["Type","TS","Union"] | 5611 | 2.5401438705617654 |
| ["Type","TS","Literal"] | 3510 | 1.589004631201532 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 120417 | 54.513723839143836 |
| Change | 99453 | 45.023156007659814 |
| TS | 96660 | 43.758742920780655 |
| Type | 90152 | 40.812520088911825 |
| Update | 66130 | 29.93757158443228 |
| NotIdentified | 54262 | 24.564834557908128 |
| Create | 18710 | 8.4701642876868 |
| Declared | 11455 | 5.185768675331495 |
| Commit | 11410 | 5.165396821085322 |
| Delete | 11348 | 5.1373289330128165 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGE | 99453 | 20.555062965420174 |
| MODIFIES | 99453 | 20.555062965420174 |
| CONTAINS | 74157 | 15.32685594528736 |
| UPDATES | 66130 | 13.66782614806226 |
| COMMITTED | 22820 | 4.716464429136258 |
| CREATES | 21975 | 4.541818835682265 |
| DELETES | 14532 | 3.003490845057323 |
| HAS_PARENT | 12518 | 2.5872349572273308 |
| DEPENDS_ON | 11466 | 2.3698063604065003 |
| HAS_COMMIT | 11410 | 2.358232214568129 |

[Full data](./Relationship_type_count.csv)


![Overview_General_Relationship_Type_Count_High](./Overview_General_Relationship_Type_Count_High.svg)

![Overview_General_Relationship_Type_Count_Low](./Overview_General_Relationship_Type_Count_Low.svg)

---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Git","Update","Change"] | UPDATES | ["Git"] | 66130 |
| ["Git","Update","Change"] | MODIFIES | ["Git"] | 66130 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Update","Change"] | 66130 |
| ["TS","Union"] | CONTAINS | ["TS","NotIdentified"] | 53956 |
| ["Git","Change","Create"] | MODIFIES | ["Git"] | 18710 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Change","Create"] | 18710 |
| ["Git","Change","Create"] | CREATES | ["Git"] | 18710 |
| ["Commit","Git"] | HAS_PARENT | ["Commit","Git"] | 12518 |
| ["Repository","Git"] | HAS_COMMIT | ["Commit","Git"] | 11410 |
| ["Committer","Person","Git","Author"] | COMMITTED | ["Commit","Git"] | 11410 |

[Full data](./Node_labels_and_their_relationships.csv)

---

### 2.5 Graph density

Statistical measures of the graph structure: node count, relationship count, and density metric.



---

### 2.6 Dependency node labels

Shows node labels present on dependency nodes — nodes that represent external dependencies not scanned as artifacts.

| sourceLabels | targetLabels | numberOfNodes | percentageOfTotalNodes |
| --- | --- | --- | --- |
| TS,Function | TS,ExternalDeclaration | 1284 | 0.58 |
| TS,Function | TS,Function | 892 | 0.4 |
| TS,Function | TS,ExternalModule | 491 | 0.22 |
| TS,Variable | TS,ExternalDeclaration | 433 | 0.2 |
| TS,Function | TS,Property | 386 | 0.17 |
| TS,Function | TS,Interface | 378 | 0.17 |
| TS,Function | TS,TypeAlias | 336 | 0.15 |
| TS,Function | TS,Variable | 326 | 0.15 |
| File,TS,Local,Module | TS,ExternalDeclaration | 310 | 0.14 |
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
| 220893 | 483837 | 10 | 166 | 1429 | 1638 | 367 | 143 | 18 | 144 |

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


