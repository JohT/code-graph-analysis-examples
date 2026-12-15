---
title: "Overview Report"
generated: "2026-12-15"
model_version: "v6.0.5"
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
| ["Git","Update","Change"] | 66130 | 29.93743605530254 |
| ["Type","TS","NotIdentified"] | 54262 | 24.564723351471745 |
| ["Git","Change","Create"] | 18710 | 8.470125942759877 |
| ["Commit","Git"] | 11410 | 5.165373437033147 |
| ["Git","Change","Delete"] | 11348 | 5.137305676025605 |
| ["Type","TS","Declared"] | 11178 | 5.060345686166215 |
| ["Type","TS","Primitive"] | 10189 | 4.6126196275136495 |
| ["File","Git"] | 6852 | 3.101940297156102 |
| ["Type","TS","Union"] | 5611 | 2.5401323711825583 |
| ["Type","TS","Literal"] | 3510 | 1.5889974376850433 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 120417 | 54.513477052341855 |
| Change | 99453 | 45.022952185211004 |
| TS | 96660 | 43.75854482240351 |
| Type | 90152 | 40.81233532825699 |
| Update | 66130 | 29.93743605530254 |
| NotIdentified | 54262 | 24.564723351471745 |
| Create | 18710 | 8.470125942759877 |
| Declared | 11455 | 5.18574519905475 |
| Commit | 11410 | 5.165373437033147 |
| Delete | 11348 | 5.137305676025605 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGE | 99453 | 20.555402838606202 |
| MODIFIES | 99453 | 20.555402838606202 |
| CONTAINS | 74157 | 15.327109371286134 |
| UPDATES | 66130 | 13.66805214238915 |
| COMMITTED | 22820 | 4.716542414778775 |
| CREATES | 21975 | 4.541893933600508 |
| DELETES | 14532 | 3.0035405070799808 |
| HAS_PARENT | 12518 | 2.587277736555684 |
| DEPENDS_ON | 11460 | 2.3686054370449066 |
| HAS_COMMIT | 11410 | 2.3582712073893877 |

[Full data](./Relationship_type_count.csv)


![Overview_General_Relationship_Type_Count_High](./Overview_General_Relationship_Type_Count_High.svg)

![Overview_General_Relationship_Type_Count_Low](./Overview_General_Relationship_Type_Count_Low.svg)

---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Git","Update","Change"] | UPDATES | ["Git"] | 66130 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Update","Change"] | 66130 |
| ["Git","Update","Change"] | MODIFIES | ["Git"] | 66130 |
| ["TS","Union"] | CONTAINS | ["TS","NotIdentified"] | 53956 |
| ["Git","Change","Create"] | MODIFIES | ["Git"] | 18710 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Change","Create"] | 18710 |
| ["Git","Change","Create"] | CREATES | ["Git"] | 18710 |
| ["Commit","Git"] | HAS_PARENT | ["Commit","Git"] | 12518 |
| ["Author","Person","Git","Committer"] | COMMITTED | ["Commit","Git"] | 11410 |
| ["Repository","Git"] | HAS_COMMIT | ["Commit","Git"] | 11410 |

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
| 220894 | 483829 | 10 | 166 | 1429 | 1638 | 367 | 143 | 18 | 144 |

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


