---
title: "Overview Report"
generated: "2026-12-21"
model_version: "v6.0.5"
dataset: "AxonFramework-5.4.3"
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
| ["Git","Update","Change"] | 332203 | 50.20644607465308 |
| ["Git","Change","Create"] | 125962 | 19.036867097694635 |
| ["Git","Change","Delete"] | 76229 | 11.52062798296442 |
| ["Git","Change","Rename"] | 29095 | 4.397180484649541 |
| ["File","Git"] | 19838 | 2.9981531690832646 |
| ["Commit","Git"] | 19443 | 2.9384560977157936 |
| ["Java","ByteCode","Parameter"] | 11342 | 1.7141371732907746 |
| ["Java","ByteCode","Member","Method"] | 10392 | 1.5705619383563507 |
| ["Java","ByteCode","Bound"] | 7693 | 1.16265713931634 |
| ["Java","ByteCode","ParameterizedType","Bound"] | 5942 | 0.8980253115582598 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 605121 | 91.45304183026687 |
| Change | 565092 | 85.40338595743523 |
| Update | 332203 | 50.20644607465308 |
| Create | 125962 | 19.036867097694635 |
| Delete | 76229 | 11.52062798296442 |
| Java | 50026 | 7.560520739820515 |
| ByteCode | 49797 | 7.525911551610006 |
| Rename | 29095 | 4.397180484649541 |
| File | 23420 | 3.539507370699166 |
| Commit | 19443 | 2.9384560977157936 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGE | 565092 | 27.410866129662846 |
| MODIFIES | 565092 | 27.410866129662846 |
| UPDATES | 332203 | 16.114140637050937 |
| CREATES | 156660 | 7.599092338721804 |
| DELETES | 105324 | 5.108941666561568 |
| COMMITTED | 38886 | 1.886239657114363 |
| RENAMES | 29095 | 1.4113085126714597 |
| INVOKES | 27452 | 1.3316116614489402 |
| DEPENDS_ON | 26331 | 1.277235416640392 |
| HAS_PARENT | 23683 | 1.1487891220346513 |

[Full data](./Relationship_type_count.csv)


![Overview_General_Relationship_Type_Count_High](./Overview_General_Relationship_Type_Count_High.svg)

![Overview_General_Relationship_Type_Count_Low](./Overview_General_Relationship_Type_Count_Low.svg)

---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Update","Change"] | 332203 |
| ["Git","Update","Change"] | MODIFIES | ["Git"] | 332203 |
| ["Git","Update","Change"] | UPDATES | ["Git"] | 332203 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Change","Create"] | 125962 |
| ["Git","Change","Create"] | MODIFIES | ["Git"] | 125962 |
| ["Git","Change","Create"] | CREATES | ["Git"] | 125962 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Change","Delete"] | 76229 |
| ["Git","Change","Delete"] | MODIFIES | ["Git"] | 76229 |
| ["Git","Change","Delete"] | DELETES | ["Git"] | 76229 |
| ["Git","Change","Rename"] | MODIFIES | ["Git"] | 29095 |

[Full data](./Node_labels_and_their_relationships.csv)

---

### 2.5 Graph density

Statistical measures of the graph structure: node count, relationship count, and density metric.



---

### 2.6 Dependency node labels

Shows node labels present on dependency nodes — nodes that represent external dependencies not scanned as artifacts.

| sourceLabels | targetLabels | numberOfNodes | percentageOfTotalNodes |
| --- | --- | --- | --- |
| StronglyConnectedComponent,TypeMembers | StronglyConnectedComponent,TypeMembers | 4900 | 0.74 |
| StronglyConnectedComponent,PackageMembers | StronglyConnectedComponent,PackageMembers | 499 | 0.08 |
| Type,File,Java,ByteCode,Interface | Type,File,Java,ByteCode,ExternalType,ExternalAnnotation,JavaType | 143 | 0.02 |
| Type,File,Java,Class,ByteCode,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,JavaType | 44 | 0.01 |
| Type,File,Java,Class,ByteCode,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,JavaType | 34 | 0.01 |
| Type,File,Java,Class,ByteCode,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,ResolvedDuplicateType | 33 | 0 |
| Type,File,Java,Class,ByteCode,GenericDeclaration,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,ResolvedDuplicateType | 30 | 0 |
| Type,File,Java,Class,ByteCode,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,JavaType | 30 | 0 |
| Type,File,Java,Class,ByteCode,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,ResolvedDuplicateType | 29 | 0 |
| Type,File,Java,Class,ByteCode,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,ExternalType | 28 | 0 |

[Full data](./Dependency_node_labels.csv)

---

## 3. Java

### 3.1 Artifact size

Overview of scanned Java artifacts: number of packages, types, methods, and lines of code.

| nodeCount | relationshipCount | artifactCount | packageCount | typeCount | methodCount | memberCount |
| --- | --- | --- | --- | --- | --- | --- |
| 661674 | 2061562 | 10 | 154 | 2125 | 6606 | 8290 |

[Full data](./Overview_size.csv)

### 3.2 Java overview charts


![Overview_Java_Annotation_Types_Per_Artifact_Normalized](./Overview_Java_Annotation_Types_Per_Artifact_Normalized.svg)

![Overview_Java_Class_Types_Per_Artifact_Normalized](./Overview_Java_Class_Types_Per_Artifact_Normalized.svg)

![Overview_Java_Enum_Types_Per_Artifact_Normalized](./Overview_Java_Enum_Types_Per_Artifact_Normalized.svg)

![Overview_Java_Interface_Types_Per_Artifact_Normalized](./Overview_Java_Interface_Types_Per_Artifact_Normalized.svg)

![Overview_Java_Packages_Per_Artifact](./Overview_Java_Packages_Per_Artifact.svg)

![Overview_Java_Types_Per_Artifact_Stacked](./Overview_Java_Types_Per_Artifact_Stacked.svg)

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

> No overview data available.
> Please run the analysis pipeline first to scan and import code artifacts into the graph database (e.g., `analyze.sh`), then start Neo4j and re-run the overview reports.

### 5.2 SCIP overview charts


