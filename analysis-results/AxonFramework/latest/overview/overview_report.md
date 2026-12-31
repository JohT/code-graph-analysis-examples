---
title: "Overview Report"
generated: "2026-12-31"
model_version: "v6.1.0"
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
| ["Git","Update","Change"] | 332203 | 50.209329601170424 |
| ["Git","Change","Create"] | 125962 | 19.037960449552322 |
| ["Git","Change","Delete"] | 76229 | 11.521289651711818 |
| ["Git","Change","Rename"] | 29095 | 4.397433029641676 |
| ["File","Git"] | 19838 | 2.9983253631906366 |
| ["Commit","Git"] | 19443 | 2.9386248632178416 |
| ["Java","ByteCode","Parameter"] | 11342 | 1.7142356220036397 |
| ["Java","ByteCode","Member","Method"] | 10358 | 1.5655133638435637 |
| ["Java","ByteCode","Bound"] | 7693 | 1.1627239146600246 |
| ["Java","ByteCode","Bound","ParameterizedType"] | 5942 | 0.8980768881983446 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 605121 | 91.45829428870255 |
| Change | 565092 | 85.4082909636114 |
| Update | 332203 | 50.209329601170424 |
| Create | 125962 | 19.037960449552322 |
| Delete | 76229 | 11.521289651711818 |
| Java | 49988 | 7.555211626936866 |
| ByteCode | 49759 | 7.52060045100327 |
| Rename | 29095 | 4.397433029641676 |
| File | 23420 | 3.5397106566148153 |
| Commit | 19443 | 2.9386248632178416 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGE | 565092 | 27.412608037814508 |
| MODIFIES | 565092 | 27.412608037814508 |
| UPDATES | 332203 | 16.115164659889174 |
| CREATES | 156660 | 7.5995752465156485 |
| DELETES | 105324 | 5.109266330039667 |
| COMMITTED | 38886 | 1.886359524039369 |
| RENAMES | 29095 | 1.4113981986299808 |
| INVOKES | 27382 | 1.3283005834296662 |
| DEPENDS_ON | 26331 | 1.2773165825099166 |
| HAS_PARENT | 23683 | 1.1488621253876554 |

[Full data](./Relationship_type_count.csv)


![Overview_General_Relationship_Type_Count_High](./Overview_General_Relationship_Type_Count_High.svg)

![Overview_General_Relationship_Type_Count_Low](./Overview_General_Relationship_Type_Count_Low.svg)

---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Git","Update","Change"] | MODIFIES | ["Git"] | 332203 |
| ["Git","Update","Change"] | UPDATES | ["Git"] | 332203 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Update","Change"] | 332203 |
| ["Git","Change","Create"] | MODIFIES | ["Git"] | 125962 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Change","Create"] | 125962 |
| ["Git","Change","Create"] | CREATES | ["Git"] | 125962 |
| ["Git","Change","Delete"] | MODIFIES | ["Git"] | 76229 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Change","Delete"] | 76229 |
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
| Type,File,Java,ByteCode,Interface | Type,File,Java,ByteCode,ExternalAnnotation,ExternalType,JavaType | 143 | 0.02 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,JavaType | 44 | 0.01 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,JavaType | 34 | 0.01 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,ResolvedDuplicateType | 33 | 0.0 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,JavaType | 30 | 0.0 |
| Type,File,Java,ByteCode,GenericDeclaration,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,ResolvedDuplicateType | 30 | 0.0 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,ResolvedDuplicateType | 29 | 0.0 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,ExternalType | 28 | 0.0 |

[Full data](./Dependency_node_labels.csv)

---

## 3. Java

### 3.1 Artifact size

Overview of scanned Java artifacts: number of packages, types, methods, and lines of code.

| nodeCount | relationshipCount | artifactCount | packageCount | typeCount | methodCount | memberCount |
| --- | --- | --- | --- | --- | --- | --- |
| 661636 | 2061431 | 10 | 154 | 2125 | 6606 | 8290 |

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


