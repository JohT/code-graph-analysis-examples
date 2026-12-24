---
title: "Overview Report"
generated: "2026-12-24"
model_version: "v6.0.6"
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
| ["Git","Update","Change"] | 332203 | 50.2065219526866 |
| ["Git","Change","Create"] | 125962 | 19.036895868503024 |
| ["Git","Change","Delete"] | 76229 | 11.520645394326202 |
| ["Git","Change","Rename"] | 29095 | 4.397187130198754 |
| ["File","Git"] | 19838 | 2.998157700253751 |
| ["Commit","Git"] | 19443 | 2.9384605386648692 |
| ["Java","ByteCode","Parameter"] | 11342 | 1.7141397639015041 |
| ["Java","ByteCode","Member","Method"] | 10392 | 1.5705643119788777 |
| ["Java","ByteCode","Bound"] | 7693 | 1.1626588964639635 |
| ["Java","ByteCode","ParameterizedType","Bound"] | 5942 | 0.8980266687623645 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 605121 | 91.45318004512804 |
| Change | 565092 | 85.40351502932717 |
| Update | 332203 | 50.2065219526866 |
| Create | 125962 | 19.036895868503024 |
| Delete | 76229 | 11.520645394326202 |
| Java | 50025 | 7.560381034136197 |
| ByteCode | 49796 | 7.525771793620112 |
| Rename | 29095 | 4.397187130198754 |
| File | 23420 | 3.53951272002938 |
| Commit | 19443 | 2.9384605386648692 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGE | 565092 | 27.410879425833144 |
| MODIFIES | 565092 | 27.410879425833144 |
| UPDATES | 332203 | 16.114148453526237 |
| CREATES | 156660 | 7.599096024808386 |
| DELETES | 105324 | 5.1089441447524475 |
| COMMITTED | 38886 | 1.8862405720713575 |
| RENAMES | 29095 | 1.4113091972539256 |
| INVOKES | 27452 | 1.3316123073729083 |
| DEPENDS_ON | 26331 | 1.2772360361881119 |
| HAS_PARENT | 23683 | 1.1487896792770138 |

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
| 661673 | 2061561 | 10 | 154 | 2125 | 6606 | 8290 |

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


