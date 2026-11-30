---
title: "Overview Report"
generated: "2026-11-30"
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

---

## 2. General

### 2.1 Node label combinations

Shows how many nodes carry each combination of labels and their share of the total node count.

| nodeLabels | nodesWithThatLabels | nodesWithThatLabelsPercent |
| --- | --- | --- |
| ["Git","Update","Change"] | 331998 | 50.323314083033964 |
| ["Git","Change","Create"] | 125936 | 19.089021266275598 |
| ["Git","Change","Delete"] | 76228 | 11.554423779424916 |
| ["Git","Change","Rename"] | 29095 | 4.41013748048444 |
| ["File","Git"] | 19826 | 3.0051687811680536 |
| ["Git","Commit"] | 19382 | 2.9378685219711094 |
| ["Java","ByteCode","Parameter"] | 11199 | 1.6975126187985996 |
| ["Java","ByteCode","Member","Method"] | 10315 | 1.563518409046125 |
| ["Java","ByteCode","Bound"] | 7584 | 1.1495611841207767 |
| ["Java","ByteCode","ParameterizedType","Bound"] | 5871 | 0.889909508435269 |

[Full data](./Node_label_combination_count.csv)


![Overview_General_Node_Label_Combination_Count_High](./Overview_General_Node_Label_Combination_Count_High.svg)

![Overview_General_Node_Label_Combination_Count_Low](./Overview_General_Node_Label_Combination_Count_Low.svg)

---

### 2.2 Node labels

Shows the number of nodes carrying each individual label, sorted by count descending.

| nodeLabel | nodesWithThatLabel | nodesWithThatLabelPercent |
| --- | --- | --- |
| Git | 604814 | 91.6759886620284 |
| Change | 564860 | 85.61987479726555 |
| Update | 331998 | 50.323314083033964 |
| Create | 125936 | 19.089021266275598 |
| Delete | 76228 | 11.554423779424916 |
| Java | 48393 | 7.335273520985858 |
| ByteCode | 48164 | 7.300562351264911 |
| Rename | 29095 | 4.41013748048444 |
| File | 23378 | 3.5435708547436073 |
| Commit | 19382 | 2.9378685219711094 |

[Full data](./Node_label_count.csv)



---

### 2.3 Relationship types

Shows the number of relationships for each type and their share of the total relationship count.

| relationshipType | nodesWithThatRelationshipType | nodesWithThatRelationshipTypePercent |
| --- | --- | --- |
| CONTAINS_CHANGE | 564860 | 27.34916104417379 |
| MODIFIES | 564860 | 27.34916104417379 |
| UPDATES | 331998 | 16.07454372471694 |
| CREATES | 156634 | 7.583841112829935 |
| DELETES | 105323 | 5.099486047260412 |
| COMMITTED | 38764 | 1.8768595381445894 |
| RENAMES | 29095 | 1.4087098406334957 |
| INVOKES | 27035 | 1.3089696010148328 |
| DEPENDS_ON | 25741 | 1.246317236904857 |
| HAS_PARENT | 23604 | 1.1428488426985062 |

[Full data](./Relationship_type_count.csv)


![Overview_General_Relationship_Type_Count_High](./Overview_General_Relationship_Type_Count_High.svg)

![Overview_General_Relationship_Type_Count_Low](./Overview_General_Relationship_Type_Count_Low.svg)

---

### 2.4 Node labels and their relationships

Shows which node labels are connected by each relationship type, with count and percentage share.
| sourceLabels | relationshipType | targetLabels | relationshipCount |
| --- | --- | --- | --- |
| ["Git","Commit"] | CONTAINS_CHANGE | ["Git","Update","Change"] | 331998 |
| ["Git","Update","Change"] | MODIFIES | ["Git"] | 331998 |
| ["Git","Update","Change"] | UPDATES | ["Git"] | 331998 |
| ["Git","Commit"] | CONTAINS_CHANGE | ["Git","Change","Create"] | 125936 |
| ["Git","Change","Create"] | MODIFIES | ["Git"] | 125936 |
| ["Git","Change","Create"] | CREATES | ["Git"] | 125936 |
| ["Git","Change","Delete"] | MODIFIES | ["Git"] | 76228 |
| ["Git","Commit"] | CONTAINS_CHANGE | ["Git","Change","Delete"] | 76228 |
| ["Git","Change","Delete"] | DELETES | ["Git"] | 76228 |
| ["Git","Commit"] | CONTAINS_CHANGE | ["Git","Change","Rename"] | 29095 |

[Full data](./Node_labels_and_their_relationships.csv)

---

### 2.5 Graph density

Statistical measures of the graph structure: node count, relationship count, and density metric.



---

### 2.6 Dependency node labels

Shows node labels present on dependency nodes — nodes that represent external dependencies not scanned as artifacts.

| sourceLabels | targetLabels | numberOfNodes | percentageOfTotalNodes |
| --- | --- | --- | --- |
| StronglyConnectedComponent,TypeMembers | StronglyConnectedComponent,TypeMembers | 4865 | 0.74 |
| StronglyConnectedComponent,PackageMembers | StronglyConnectedComponent,PackageMembers | 498 | 0.08 |
| Type,File,Java,ByteCode,Interface | Type,File,Java,ByteCode,JavaType,ExternalAnnotation,ExternalType | 143 | 0.02 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,JavaType | 44 | 0.01 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,JavaType | 34 | 0.01 |
| Type,File,Java,ByteCode,Class,InternalJavaType,ConnectedInternalJavaType | Type,File,Java,ByteCode,ResolvedDuplicateType | 33 | 0.01 |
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
| 659730 | 2065365 | 10 | 154 | 2109 | 6524 | 8197 |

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


