---
title: "Overview Report"
generated: "2026-12-01"
model_version: "v6.0.0"
dataset: "react-router-7.18.7"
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
| ["Git","Update","Change"] | 59708 | 28.522157839676314 |
| ["Type","TS","NotIdentified"] | 54187 | 25.884808850715824 |
| ["Git","Change","Create"] | 17563 | 8.389741042041855 |
| ["Commit","Git"] | 11018 | 5.263233320117131 |
| ["Type","TS","Declared"] | 10799 | 5.158618317657006 |
| ["Git","Change","Delete"] | 9812 | 4.687134265473706 |
| ["Type","TS","Primitive"] | 9750 | 4.6575172328137615 |
| ["File","Git"] | 6477 | 3.0940245248138187 |
| ["Type","TS","Union"] | 5476 | 2.6158527555782727 |
| ["Type","TS","Literal"] | 3407 | 1.6275037140714341 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 110185 | 52.63472167154711 |
| TS | 94724 | 45.24909357549238 |
| Change | 90095 | 43.037847701574954 |
| Type | 88679 | 42.36143289114785 |
| Update | 59708 | 28.522157839676314 |
| NotIdentified | 54187 | 25.884808850715824 |
| Create | 17563 | 8.389741042041855 |
| Declared | 11044 | 5.2756533660713005 |
| Commit | 11018 | 5.263233320117131 |
| Delete | 9812 | 4.687134265473706 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGE | 90095 | 20.031393893309676 |
| MODIFIES | 90095 | 20.031393893309676 |
| CONTAINS | 73605 | 16.365067401265986 |
| UPDATES | 59708 | 13.275259077437529 |
| COMMITTED | 22036 | 4.899403916232555 |
| CREATES | 20575 | 4.574570501746452 |
| DELETES | 12744 | 2.833454506646745 |
| HAS_PARENT | 12109 | 2.6922709212951537 |
| HAS_COMMIT | 11018 | 2.4497019581162776 |
| DEPENDS_ON | 10584 | 2.353207980096449 |

[Full data](./Relationship_type_count.csv)


![Overview_General_Relationship_Type_Count_High](./Overview_General_Relationship_Type_Count_High.svg)

![Overview_General_Relationship_Type_Count_Low](./Overview_General_Relationship_Type_Count_Low.svg)

---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Git","Update","Change"] | MODIFIES | ["Git"] | 59708 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Update","Change"] | 59708 |
| ["Git","Update","Change"] | UPDATES | ["Git"] | 59708 |
| ["TS","Union"] | CONTAINS | ["TS","NotIdentified"] | 53911 |
| ["Git","Change","Create"] | MODIFIES | ["Git"] | 17563 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Change","Create"] | 17563 |
| ["Git","Change","Create"] | CREATES | ["Git"] | 17563 |
| ["Commit","Git"] | HAS_PARENT | ["Commit","Git"] | 12109 |
| ["Author","Person","Git","Committer"] | COMMITTED | ["Commit","Git"] | 11018 |
| ["Repository","Git"] | HAS_COMMIT | ["Commit","Git"] | 11018 |

[Full data](./Node_labels_and_their_relationships.csv)

---

### 2.5 Graph density

Statistical measures of the graph structure: node count, relationship count, and density metric.



---

### 2.6 Dependency node labels

Shows node labels present on dependency nodes — nodes that represent external dependencies not scanned as artifacts.

| sourceLabels | targetLabels | numberOfNodes | percentageOfTotalNodes |
| --- | --- | --- | --- |
| TS,Function | TS,ExternalDeclaration | 1189 | 0.57 |
| TS,Function | TS,Function | 846 | 0.4 |
| TS,Function | TS,ExternalModule | 446 | 0.21 |
| TS,Function | TS,Property | 384 | 0.18 |
| TS,Variable | TS,ExternalDeclaration | 383 | 0.18 |
| TS,Function | TS,Interface | 376 | 0.18 |
| File,TS,Local,Module | TS,ExternalDeclaration | 310 | 0.15 |
| TS,Function | TS,TypeAlias | 309 | 0.15 |
| TS,Function | TS,Variable | 301 | 0.14 |
| TS,TypeAlias | TS,TypeAlias | 188 | 0.09 |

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
| 209339 | 449769 | 11 | 161 | 1343 | 1558 | 341 | 142 | 14 | 128 |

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


