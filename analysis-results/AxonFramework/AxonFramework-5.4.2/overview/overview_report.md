---
title: "Overview Report"
generated: "2026-12-01"
model_version: "v6.0.0"
dataset: "AxonFramework-5.4.2"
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
| ["Git","Update","Change"] | 331998 | 50.24304462577787 |
| ["Git","Change","Create"] | 125936 | 19.058572846800164 |
| ["Git","Change","Delete"] | 76228 | 11.535993607593404 |
| ["Git","Change","Rename"] | 29095 | 4.403102980701712 |
| ["File","Git"] | 19826 | 3.00037531175089 |
| ["Commit","Git"] | 19382 | 2.9331824015109325 |
| ["Java","ByteCode","Parameter"] | 11199 | 1.6948049589578442 |
| ["Java","ByteCode","Member","Method"] | 10301 | 1.558905784643696 |
| ["Java","ByteCode","Bound"] | 7584 | 1.1477275478825153 |
| ["Java","ByteCode","ParameterizedType","Bound"] | 5871 | 0.8884900360783553 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 604814 | 91.52975858979636 |
| Change | 564860 | 85.48330468050074 |
| Update | 331998 | 50.24304462577787 |
| Create | 125936 | 19.058572846800164 |
| Delete | 76228 | 11.535993607593404 |
| Java | 49446 | 7.482929368749848 |
| ByteCode | 49217 | 7.4482735659459065 |
| Rename | 29095 | 4.403102980701712 |
| File | 23390 | 3.539734618271629 |
| Commit | 19382 | 2.9331824015109325 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGE | 564860 | 27.438569731885448 |
| MODIFIES | 564860 | 27.438569731885448 |
| UPDATES | 331998 | 16.12709392388646 |
| CREATES | 156634 | 7.608633876330676 |
| DELETES | 105323 | 5.116157065239832 |
| COMMITTED | 38764 | 1.882995285711163 |
| RENAMES | 29095 | 1.413315133571517 |
| INVOKES | 27066 | 1.3147546796785248 |
| DEPENDS_ON | 26128 | 1.2691905073021688 |
| HAS_PARENT | 23604 | 1.146584994425918 |

[Full data](./Relationship_type_count.csv)


![Overview_General_Relationship_Type_Count_High](./Overview_General_Relationship_Type_Count_High.svg)

![Overview_General_Relationship_Type_Count_Low](./Overview_General_Relationship_Type_Count_Low.svg)

---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Git","Update","Change"] | MODIFIES | ["Git"] | 331998 |
| ["Git","Update","Change"] | UPDATES | ["Git"] | 331998 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Update","Change"] | 331998 |
| ["Git","Change","Create"] | MODIFIES | ["Git"] | 125936 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Change","Create"] | 125936 |
| ["Git","Change","Create"] | CREATES | ["Git"] | 125936 |
| ["Git","Change","Delete"] | MODIFIES | ["Git"] | 76228 |
| ["Commit","Git"] | CONTAINS_CHANGE | ["Git","Change","Delete"] | 76228 |
| ["Git","Change","Delete"] | DELETES | ["Git"] | 76228 |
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
| StronglyConnectedComponent,TypeMembers | StronglyConnectedComponent,TypeMembers | 4866 | 0.74 |
| StronglyConnectedComponent,PackageMembers | StronglyConnectedComponent,PackageMembers | 498 | 0.08 |
| Type,File,Java,ByteCode,Interface | Type,File,Java,ByteCode,ExternalAnnotation,ExternalType,JavaType | 143 | 0.02 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,JavaType | 44 | 0.01 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,JavaType | 34 | 0.01 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,ResolvedDuplicateType | 33 | 0 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,JavaType | 30 | 0 |
| Type,File,Java,ByteCode,GenericDeclaration,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,ResolvedDuplicateType | 29 | 0 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,ExternalType | 28 | 0 |
| StronglyConnectedComponent,ArtifactMembers | StronglyConnectedComponent,ArtifactMembers | 27 | 0 |

[Full data](./Dependency_node_labels.csv)

---

## 3. Java

### 3.1 Artifact size

Overview of scanned Java artifacts: number of packages, types, methods, and lines of code.

| nodeCount | relationshipCount | artifactCount | packageCount | typeCount | methodCount | memberCount |
| --- | --- | --- | --- | --- | --- | --- |
| 660784 | 2058635 | 10 | 154 | 2111 | 6524 | 8197 |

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


