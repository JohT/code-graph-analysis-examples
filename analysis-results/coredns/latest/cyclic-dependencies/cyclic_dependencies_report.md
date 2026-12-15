---
title: "Cyclic Dependencies Report"
generated: "2026-12-15"
model_version: "v6.0.5"
dataset: "coredns-1.15.0"
authors: ["JohT/code-graph-analysis-pipeline"]
---

# ♻️ Cyclic Dependencies Report

## 1. Executive Overview

Analyzes **cyclic dependencies**: mutual cycles between Java packages, artifacts, and TypeScript modules.

**Cycle group**: Set of code units that depend on each other (A → B → A, directly or transitively). Prevents modular decomposition.

**Key metric**: `forwardToBackwardBalance` = ratio of forward to backward dependencies. Near 1.0 = easy fix (few backward deps to remove); near 0.0 = hard (many backward deps). Backward dependencies are removal candidates.

**Priority**: Rows sorted by `forwardToBackwardBalance` descending — highest priority first.

## 📚 Table of Contents

1. [Executive Overview](#1-executive-overview)
1. [Java Cyclic Dependencies](#2-java-cyclic-dependencies)
1. [TypeScript Cyclic Dependencies](#3-typescript-cyclic-dependencies)
1. [SCIP Semantic Index Cyclic Dependencies](#4-scip-semantic-index-cyclic-dependencies)
1. [Glossary](#5-glossary)

---

## 2. Java Cyclic Dependencies

### 2.1 Java Package Cyclic Dependencies (Overview)

`numberForward`: dependencies in cycle majority direction. `numberBackward`: against majority (removal candidates).

✅ _No cyclic dependencies detected — the dependency graph is acyclic for this abstraction level._

### 2.2 Java Package Cyclic Dependencies (Breakdown)

Individual dependency pairs per cycle group: concrete types involved.

✅ _No cyclic dependencies detected — the dependency graph is acyclic for this abstraction level._

### 2.3 Java Package Cyclic Dependencies (Backward Only)

Backward dependencies only — primary candidates for removal/reversal to break cycles.

✅ _No cyclic dependencies detected — the dependency graph is acyclic for this abstraction level._

### 2.4 Java Artifact Cyclic Dependencies

Artifact (JAR) level cycles — coarsest and most critical abstraction.

✅ _No cyclic dependencies detected — the dependency graph is acyclic for this abstraction level._

### 2.5 Java Package Cyclic Dependencies (Graph Visualizations)

Top cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by package. [Source GraphViz files](./graphviz/) available for editing.



### 2.6 Java Package Minimum Feedback Arc Set (MFAS) Analysis

Identify minimal edge set whose removal breaks all cycles. Blue = DAG edges (keep). Red = feedback arcs (remove candidates).



---

## 3. TypeScript Cyclic Dependencies

### 3.1 TypeScript Module Cyclic Dependencies (Overview)

TypeScript module cycles. Sorted by `forwardToBackwardBalance` descending (easiest fixes first).

⚠️ _No data available — TypeScript not detected in this codebase._

### 3.2 TypeScript Module Cyclic Dependencies (Breakdown)

Individual TypeScript module dependency pairs per cycle group.

⚠️ _No data available — TypeScript not detected in this codebase._

### 3.3 TypeScript Module Cyclic Dependencies (Backward Only)

Backward TypeScript dependencies — highest-value cycle breakers.

⚠️ _No data available — TypeScript not detected in this codebase._

### 3.4 TypeScript Module Cyclic Dependencies (Graph Visualizations)

Top TypeScript cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by module.



---

## 4. SCIP Semantic Index Cyclic Dependencies

### 4.1 SCIP Module Cyclic Dependencies (Overview)

SCIP Semantic Index module cycles. Sorted by `forwardToBackwardBalance` descending (easiest fixes first).

| projectName | moduleName | dependentProjectName | dependentModuleName | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward | someForwardDependencies | backwardDependencies |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| coredns-1.15.0 | plugin/forward | coredns-1.15.0 | core/dnsserver | false | 0.875 | 15 | 1 | ["splitZone->Root","splitZone->Config#AddPlugin()","TestSplitZone->Config#Handlers()","splitZone->Config#Handler()","mockResponseWriter#WriteMsg()->Config#Handler()","mockResponseWriter#WriteMsg()->Config","TestSplitZone->Config","mockResponseWriter#WriteMsg()->NewServer","TestSplitZone->NewServer"] | ["stopEmbeddedInstance->forward"] |
| coredns-1.15.0 | plugin/bind | coredns-1.15.0 | core/dnsserver | false | 0.5 | 6 | 2 | ["setup->GetConfig","TestSetup->GetConfig","setup->ListenHosts","TestSetup->ListenHosts","setup->dnsserver","TestSetup->dnsserver"] | ["stopEmbeddedInstance->bind","Example_embedding->bind"] |
| coredns-1.15.0 | plugin/whoami | coredns-1.15.0 | core/dnsserver | false | 0.2 | 3 | 2 | ["setup->Config#AddPlugin()","setup->GetConfig","setup->dnsserver"] | ["stopEmbeddedInstance->whoami","Example_embedding->whoami"] |

[Full data](./SCIP_Semantic_Index_Module/Cyclic_Dependencies_for_SCIP_Module.csv)

### 4.2 SCIP Module Cyclic Dependencies (Breakdown)

Individual SCIP module dependency pairs per cycle group.

| projectName | moduleName | dependentProjectName | dependentModuleName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| coredns-1.15.0 | plugin/forward | coredns-1.15.0 | core/dnsserver | forward<-stopEmbeddedInstance | false | 0.875 | 15 | 1 |
| coredns-1.15.0 | plugin/forward | coredns-1.15.0 | core/dnsserver | splitZone->Root | false | 0.875 | 15 | 1 |
| coredns-1.15.0 | plugin/forward | coredns-1.15.0 | core/dnsserver | splitZone->Config#AddPlugin() | false | 0.875 | 15 | 1 |
| coredns-1.15.0 | plugin/forward | coredns-1.15.0 | core/dnsserver | TestSplitZone->Config#Handlers() | false | 0.875 | 15 | 1 |
| coredns-1.15.0 | plugin/forward | coredns-1.15.0 | core/dnsserver | splitZone->Config#Handler() | false | 0.875 | 15 | 1 |
| coredns-1.15.0 | plugin/forward | coredns-1.15.0 | core/dnsserver | mockResponseWriter#WriteMsg()->Config#Handler() | false | 0.875 | 15 | 1 |
| coredns-1.15.0 | plugin/forward | coredns-1.15.0 | core/dnsserver | mockResponseWriter#WriteMsg()->Config | false | 0.875 | 15 | 1 |
| coredns-1.15.0 | plugin/forward | coredns-1.15.0 | core/dnsserver | TestSplitZone->Config | false | 0.875 | 15 | 1 |
| coredns-1.15.0 | plugin/forward | coredns-1.15.0 | core/dnsserver | mockResponseWriter#WriteMsg()->NewServer | false | 0.875 | 15 | 1 |
| coredns-1.15.0 | plugin/forward | coredns-1.15.0 | core/dnsserver | TestSplitZone->NewServer | false | 0.875 | 15 | 1 |

[Full data](./SCIP_Semantic_Index_Module/Cyclic_Dependencies_Breakdown_for_SCIP_Module.csv)

### 4.3 SCIP Module Cyclic Dependencies (Backward Only)

Backward SCIP module dependencies — highest-value cycle breakers.

| projectName | moduleName | dependentProjectName | dependentModuleName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| coredns-1.15.0 | plugin/forward | coredns-1.15.0 | core/dnsserver | forward<-stopEmbeddedInstance | false | 0.875 | 15 | 1 |
| coredns-1.15.0 | plugin/bind | coredns-1.15.0 | core/dnsserver | bind<-stopEmbeddedInstance | false | 0.5 | 6 | 2 |
| coredns-1.15.0 | plugin/bind | coredns-1.15.0 | core/dnsserver | bind<-Example_embedding | false | 0.5 | 6 | 2 |
| coredns-1.15.0 | plugin/whoami | coredns-1.15.0 | core/dnsserver | whoami<-stopEmbeddedInstance | false | 0.2 | 3 | 2 |
| coredns-1.15.0 | plugin/whoami | coredns-1.15.0 | core/dnsserver | whoami<-Example_embedding | false | 0.2 | 3 | 2 |

[Full data](./SCIP_Semantic_Index_Module/Cyclic_Dependencies_Breakdown_Backward_Only_for_SCIP_Module.csv)

### 4.4 SCIP Module Cyclic Dependencies (Graph Visualizations)

Top SCIP module cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by module. [Source GraphViz files](./graphviz/) available for editing.

#### Graph Visualizations

##### Cycle 1: `plugin/forward` ↔ `core/dnsserver`

![Cycle 1](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleCyclicDependencies1.svg)

##### Cycle 2: `plugin/bind` ↔ `core/dnsserver`

![Cycle 2](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleCyclicDependencies2.svg)

##### Cycle 3: `plugin/whoami` ↔ `core/dnsserver`

![Cycle 3](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleCyclicDependencies3.svg)


### 4.5 SCIP Module Minimum Feedback Arc Set (MFAS) Analysis

Identify minimal edge set whose removal breaks all cycles. Blue = DAG edges (keep). Red = feedback arcs (remove candidates).



### 4.6 SCIP Directory Cyclic Dependencies (Overview)

SCIP Semantic Index directory cycles — cyclic dependencies between directories and their contained files. Sorted by `forwardToBackwardBalance` descending (easiest fixes first).

| directoryName | dependentDirectoryName | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward | someForwardDependencies | backwardDependencies |
| --- | --- | --- | --- | --- | --- | --- | --- |
| plugin/forward | core/dnsserver | false | 0.8333333333333334 | 11 | 1 | ["forward_test.go->config.go","forward_test.go->tsig_test.go","forward_test.go->register.go","forward_test.go->server.go","setup.go->register.go","setup.go->config.go","setup.go->tsig_test.go","setup_test.go->server.go","setup_test.go->tsig_test.go"] | ["setup_test.go<-embedding_test.go"] |
| plugin/bind | core/dnsserver | false | 0.3333333333333333 | 4 | 2 | ["setup.go->config.go","setup.go->tsig_test.go","setup_test.go->tsig_test.go","setup_test.go->config.go"] | ["setup_test.go<-embedding_test.go","setup_test.go<-example_test.go"] |
| plugin/whoami | core/dnsserver | false | 0.2 | 3 | 2 | ["setup.go->config.go","setup.go->tsig_test.go","setup.go->register.go"] | ["whoami_test.go<-embedding_test.go","whoami_test.go<-example_test.go"] |

[Full data](./SCIP_Semantic_Index_Directory/Cyclic_Dependencies_for_SCIP_Directory.csv)

### 4.7 SCIP Directory Cyclic Dependencies (Breakdown)

Individual SCIP directory dependency pairs per cycle group: concrete files involved.

| directoryName | dependentDirectoryName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- |
| plugin/forward | core/dnsserver | setup_test.go<-embedding_test.go | false | 0.8333333333333334 | 11 | 1 |
| plugin/forward | core/dnsserver | forward_test.go->config.go | false | 0.8333333333333334 | 11 | 1 |
| plugin/forward | core/dnsserver | forward_test.go->tsig_test.go | false | 0.8333333333333334 | 11 | 1 |
| plugin/forward | core/dnsserver | forward_test.go->register.go | false | 0.8333333333333334 | 11 | 1 |
| plugin/forward | core/dnsserver | forward_test.go->server.go | false | 0.8333333333333334 | 11 | 1 |
| plugin/forward | core/dnsserver | setup.go->register.go | false | 0.8333333333333334 | 11 | 1 |
| plugin/forward | core/dnsserver | setup.go->config.go | false | 0.8333333333333334 | 11 | 1 |
| plugin/forward | core/dnsserver | setup.go->tsig_test.go | false | 0.8333333333333334 | 11 | 1 |
| plugin/forward | core/dnsserver | setup_test.go->server.go | false | 0.8333333333333334 | 11 | 1 |
| plugin/forward | core/dnsserver | setup_test.go->tsig_test.go | false | 0.8333333333333334 | 11 | 1 |

[Full data](./SCIP_Semantic_Index_Directory/Cyclic_Dependencies_Breakdown_for_SCIP_Directory.csv)

### 4.8 SCIP Directory Cyclic Dependencies (Backward Only)

Backward SCIP directory dependencies — highest-value cycle breakers. Removal targets to untangle directory-level cycles.

| directoryName | dependentDirectoryName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- |
| plugin/forward | core/dnsserver | setup_test.go<-embedding_test.go | false | 0.8333333333333334 | 11 | 1 |
| plugin/bind | core/dnsserver | setup_test.go<-embedding_test.go | false | 0.3333333333333333 | 4 | 2 |
| plugin/bind | core/dnsserver | setup_test.go<-example_test.go | false | 0.3333333333333333 | 4 | 2 |
| plugin/whoami | core/dnsserver | whoami_test.go<-embedding_test.go | false | 0.2 | 3 | 2 |
| plugin/whoami | core/dnsserver | whoami_test.go<-example_test.go | false | 0.2 | 3 | 2 |

[Full data](./SCIP_Semantic_Index_Directory/Cyclic_Dependencies_Breakdown_Backward_Only_for_SCIP_Directory.csv)

### 4.9 SCIP Directory Cyclic Dependencies (Graph Visualizations)

Top SCIP directory cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by directory.

#### Graph Visualizations

##### Cycle 1: `plugin/forward` ↔ `core/dnsserver`

![Cycle 1](./SCIP_Semantic_Index_Directory/Graph_Visualizations/ScipDirectoryCyclicDependencies1.svg)

##### Cycle 2: `plugin/bind` ↔ `core/dnsserver`

![Cycle 2](./SCIP_Semantic_Index_Directory/Graph_Visualizations/ScipDirectoryCyclicDependencies2.svg)

##### Cycle 3: `plugin/whoami` ↔ `core/dnsserver`

![Cycle 3](./SCIP_Semantic_Index_Directory/Graph_Visualizations/ScipDirectoryCyclicDependencies3.svg)


### 4.10 SCIP Artifact Cyclic Dependencies

SCIP artifact-level cycles — coarsest and most critical abstraction.

⚠️ _No data available — no SCIP Semantic Index data detected._

---

## 5. Glossary

| Term | Definition |
|------|-----------|
| **cycle group** | Set of code units that mutually depend on each other (directly or transitively). |
| **forwardToBackwardBalance** | Ratio of forward:backward dependencies. ~1.0 = easy fix; ~0.0 = hard. |
| **numberForward** | Forward dependencies in cycle majority direction. |
| **numberBackward** | Backward dependencies — removal candidates. |
| **forward dependency** | Dependency in cycle group majority direction. |
| **backward dependency** | Dependency against majority flow — highest-value removal candidate. |
| **SCIP module** | Directory-level code unit in a SCIP Semantic Index (`SemanticCodeIndexModule`). Equivalent to a Java package. |
| **SCIP directory** | File-level grouping within a SCIP Semantic Index based on file system paths (`SemanticCodeIndexInternalFile` with `directory` property). |
| **SCIP artifact** | Package-level code unit in a SCIP Semantic Index (`SemanticCodeIndexArtifact`). Equivalent to a Java artifact (JAR). |
| **Minimum Feedback Arc Set (MFAS)** | Minimal edge set whose removal breaks all cycles. Blue edges = DAG (keep). Red edges = feedback arcs (remove). |
| **DAG edge** | Edge in acyclic subgraph (direction preserved after cycle-breaking). |
| **feedback arc** | Edge whose removal contributes to cycle-breaking; identifies problematic reverse dependencies. |
