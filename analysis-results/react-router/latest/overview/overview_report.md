---
title: "Overview Report"
generated: "2026-11-30"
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

---

## 2. General

### 2.1 Node label combinations

Shows how many nodes carry each combination of labels and their share of the total node count.

| nodeLabels | nodesWithThatLabels | nodesWithThatLabelsPercent |
| --- | --- | --- |
| ["Git","Update","Change"] | 59708 | 28.523247870597285 |
| ["Type","TS","NotIdentified"] | 54187 | 25.8857980901061 |
| ["Git","Change","Create"] | 17563 | 8.390061672661957 |
| ["Git","Commit"] | 11018 | 5.263434465033845 |
| ["Type","TS","Declared"] | 10799 | 5.1588154645035855 |
| ["Git","Change","Delete"] | 9812 | 4.68731339362063 |
| ["Type","TS","Primitive"] | 9750 | 4.657695229086949 |
| ["File","Git"] | 6477 | 3.094142769107299 |
| ["Type","TS","Union"] | 5476 | 2.6159527255877055 |
| ["Type","TS","Literal"] | 3407 | 1.6275659123588957 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 110185 | 52.636733211994404 |
| TS | 94724 | 45.25082285949047 |
| Change | 90095 | 43.03949247841935 |
| Type | 88679 | 42.363051817456565 |
| Update | 59708 | 28.523247870597285 |
| NotIdentified | 54187 | 25.8857980901061 |
| Create | 17563 | 8.390061672661957 |
| Declared | 11044 | 5.275854985644744 |
| Commit | 11018 | 5.263434465033845 |
| Delete | 9812 | 4.68731339362063 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGE | 90095 | 19.990503429193968 |
| MODIFIES | 90095 | 19.990503429193968 |
| CONTAINS | 73605 | 16.331661078925823 |
| UPDATES | 59708 | 13.248160039406331 |
| COMMITTED | 22036 | 4.889402670133951 |
| CREATES | 20575 | 4.565232344255129 |
| DELETES | 12744 | 2.8276705222448295 |
| HAS_PARENT | 12109 | 2.6867751376226177 |
| HAS_COMMIT | 11018 | 2.4447013350669753 |
| DEPENDS_ON | 10573 | 2.345963624583693 |

[Full data](./Relationship_type_count.csv)


![Overview_General_Relationship_Type_Count_High](./Overview_General_Relationship_Type_Count_High.svg)

![Overview_General_Relationship_Type_Count_Low](./Overview_General_Relationship_Type_Count_Low.svg)

---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Git","Update","Change"] | UPDATES | ["Git"] | 59708 |
| ["Git","Update","Change"] | MODIFIES | ["Git"] | 59708 |
| ["Git","Commit"] | CONTAINS_CHANGE | ["Git","Update","Change"] | 59708 |
| ["TS","Union"] | CONTAINS | ["TS","NotIdentified"] | 53911 |
| ["Git","Change","Create"] | MODIFIES | ["Git"] | 17563 |
| ["Git","Change","Create"] | CREATES | ["Git"] | 17563 |
| ["Git","Commit"] | CONTAINS_CHANGE | ["Git","Change","Create"] | 17563 |
| ["Git","Commit"] | HAS_PARENT | ["Git","Commit"] | 12109 |
| ["Repository","Git"] | HAS_COMMIT | ["Git","Commit"] | 11018 |
| ["Author","Person","Git","Committer"] | COMMITTED | ["Git","Commit"] | 11018 |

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
| 209331 | 450689 | 11 | 161 | 1343 | 1558 | 341 | 142 | 14 | 128 |

[Full data](./Overview_size_for_Typescript.csv)

### 4.2 TypeScript overview charts


![Overview_Typescript_Elements_Per_Module_Stacked](./Overview_Typescript_Elements_Per_Module_Stacked.svg)

![Overview_Typescript_Function_Elements_Per_Module_Normalized](./Overview_Typescript_Function_Elements_Per_Module_Normalized.svg)

![Overview_Typescript_Interface_Elements_Per_Module_Normalized](./Overview_Typescript_Interface_Elements_Per_Module_Normalized.svg)

![Overview_Typescript_TypeAlias_Elements_Per_Module_Normalized](./Overview_Typescript_TypeAlias_Elements_Per_Module_Normalized.svg)

![Overview_Typescript_Variable_Elements_Per_Module_Normalized](./Overview_Typescript_Variable_Elements_Per_Module_Normalized.svg)
