---
title: "Internal Dependencies Report"
generated: "2026-12-15"
model_version: "v6.0.5"
dataset: "AxonFramework-5.4.2"
authors: ["JohT/code-graph-analysis-pipeline"]
---

# 🔗 Internal Dependencies Report

## 1. Executive Overview

Analyzes internal dependencies: packages, artifacts, modules, NPM packages within codebase.

**Topics**:

- **Internal structure** — interface segregation, widely used types, and usage ratios between modules
- **Path finding** — shortest and longest path distributions revealing dependency chain depth and complexity
- **Topological sort** — build ordering derived from the acyclic view of the dependency graph

> Cyclic analysis is in `cyclic-dependencies` domain. Rows sorted by priority (highest first).

## 📚 Table of Contents

1. [Executive Overview](#1-executive-overview)
1. [Java Internal Structure](#2-java-internal-structure)
1. [TypeScript Internal Structure](#3-typescript-internal-structure)
1. [SCIP Semantic Index Structure](#34-scip-semantic-index-structure)
1. [Path Finding](#4-path-finding)
1. [SCIP Semantic Index Path Finding](#44-scip-semantic-index-path-finding)
1. [Topological Sort](#5-topological-sort)
1. [Graph Visualizations](#6-graph-visualizations)
1. [SCIP Semantic Index Graphs](#64-scip-semantic-index-graphs)
1. [Glossary and Column Definitions](#7-glossary-and-column-definitions)
1. [Object Oriented Design Metrics](#8-object-oriented-design-metrics)
1. [SCIP Semantic Index OO Design Metrics](#84-scip-semantic-index-oo-design-metrics)
1. [Visibility Metrics](#9-visibility-metrics)
1. [Code Vocabulary](#10-code-vocabulary)

---

## 2. Java Internal Structure

### 2.1 Java Artifact Listing

Artifacts by size and connectivity. High incoming = shared library; high outgoing = aggregator/app-level.

| artifactName | packages | types | incomingDependencies | outgoingDependencies |
| --- | --- | --- | --- | --- |
| axon-messaging-5.4.2.jar | 65 | 686 | 6 | 2 |
| axon-eventsourcing-5.4.2.jar | 18 | 155 | 3 | 4 |
| axon-common-5.4.2.jar | 16 | 185 | 9 | 0 |
| axon-modelling-5.4.2.jar | 10 | 120 | 2 | 3 |
| axon-server-connector-5.4.2.jar | 10 | 95 | 1 | 5 |
| axoniq-spring-boot-autoconfigure-5.4.2.jar | 6 | 64 | 0 | 6 |
| axon-test-5.4.2.jar | 5 | 79 | 0 | 3 |
| axon-conversion-5.4.2.jar | 5 | 42 | 5 | 1 |
| axon-update-5.4.2.jar | 5 | 29 | 0 | 1 |
| axoniq-tracing-micrometer-5.4.2.jar | 3 | 15 | 1 | 2 |

[Full data](./Java_Artifact/List_all_Java_artifacts.csv)

### 2.2 Interface Segregation Principle Candidates

ISP (Robert C. Martin): Interfaces declaring many methods but callers use only a subset — extract focused sub-interfaces.

`usageRatio` (lower = stronger candidate), `callerCount` (high + low ratio = higher priority). `exampleCalledMethods` shows methods to extract.

| fullQualifiedTypeName | declaredMethodCount | distinctCalledMethodCount | usageRatio | callerCount | exampleCalledMethods |
| --- | --- | --- | --- | --- | --- |
| org.axonframework.messaging.core.MessageStream$Entry | 7 | 1 | 0.14 | 7 | ["message"] |
| org.axonframework.messaging.commandhandling.CommandBus | 6 | 1 | 0.17 | 7 | ["dispatch"] |
| org.axonframework.messaging.core.unitofwork.ProcessingContext | 32 | 1 | 0.03 | 6 | ["withResource"] |
| org.axonframework.messaging.core.unitofwork.ProcessingContext | 32 | 1 | 0.03 | 6 | ["computeResourceIfAbsent"] |
| org.axonframework.common.configuration.ComponentDefinition$ComponentCreator | 17 | 1 | 0.06 | 6 | ["createComponent"] |
| org.axonframework.messaging.eventhandling.EventMessage | 19 | 1 | 0.05 | 5 | ["identifier"] |
| org.axonframework.messaging.eventhandling.EventMessage | 19 | 2 | 0.11 | 4 | ["timestamp","identifier"] |
| org.axonframework.messaging.eventstreaming.EventCriterion | 13 | 1 | 0.08 | 4 | ["tags"] |
| org.axonframework.messaging.eventhandling.annotation.EventHandlingMember | 12 | 1 | 0.08 | 4 | ["eventName"] |
| org.axonframework.messaging.eventhandling.EventMessage | 19 | 1 | 0.05 | 3 | ["timestamp"] |

[Full data](./Java_Package/InterfaceSegregationCandidates.csv)

### 2.3 Widely Used Java Types

Types used by most packages (high ripple risk on changes). Sorted by usage count descending.

| fullQualifiedDependentTypeName | dependentTypeName | dependentTypeLabel | numberOfUsingPackages |
| --- | --- | --- | --- |
| org.axonframework.common.annotation.Internal | Internal | Annotation InternalJavaType | 84 |
| org.axonframework.messaging.core.unitofwork.ProcessingContext | ProcessingContext | Interface InternalJavaType | 80 |
| org.axonframework.common.infra.ComponentDescriptor | ComponentDescriptor | Interface InternalJavaType | 58 |
| org.axonframework.messaging.core.Message | Message | Interface InternalJavaType | 47 |
| org.axonframework.messaging.core.MessageStream | MessageStream | Interface GenericDeclaration | 44 |
| org.axonframework.messaging.eventhandling.EventMessage | EventMessage | Interface InternalJavaType | 40 |
| org.axonframework.messaging.core.QualifiedName | QualifiedName | Record InternalJavaType | 37 |
| org.axonframework.common.configuration.Configuration | Configuration | Interface InternalJavaType | 35 |
| org.axonframework.messaging.core.MessageType | MessageType | Record InternalJavaType | 34 |
| org.axonframework.messaging.core.MessageStream$Empty | MessageStream$Empty | Interface GenericDeclaration | 31 |

[Full data](./Java_Package/WidelyUsedTypes.csv)

### 2.4 Overly Broad Artifact Dependencies

Artifact dependencies where dependents use only a small `usedPackagesPercent`. Low % = optimization/removal candidate.

| artifactName | dependentArtifactName | dependentPackages | dependentArtifactPackages | packageUsagePercentage | dependentFullQualifiedPackageNames | dependentPackageNames |
| --- | --- | --- | --- | --- | --- | --- |
| axoniq-spring-boot-autoconfigure-5.4.2.jar | axon-eventsourcing-5.4.2.jar | 1 | 18 | 0.05555555555555555 | ["org.axonframework.eventsourcing.snapshot.api"] | ["api"] |
| axon-test-5.4.2.jar | axon-eventsourcing-5.4.2.jar | 1 | 18 | 0.05555555555555555 | ["org.axonframework.eventsourcing.eventstore"] | ["eventstore"] |
| axoniq-tracing-micrometer-5.4.2.jar | axon-messaging-5.4.2.jar | 4 | 65 | 0.06153846153846154 | ["org.axonframework.messaging.core","org.axonframework.messaging.core.unitofwork","org.axonframework.messaging.tracing","org.axonframework.messaging.tracing.attributes"] | ["core","unitofwork","tracing","attributes"] |
| axon-server-connector-5.4.2.jar | axon-modelling-5.4.2.jar | 1 | 10 | 0.1 | ["org.axonframework.modelling"] | ["modelling"] |
| axon-test-5.4.2.jar | axon-messaging-5.4.2.jar | 9 | 65 | 0.13846153846153847 | ["org.axonframework.messaging.monitoring","org.axonframework.messaging.commandhandling","org.axonframework.messaging.eventhandling","org.axonframework.messaging.eventhandling.processing.streaming.token","org.axonframework.messaging.eventstreaming","org.axonframework.messaging.core","org.axonframework.messaging.core.annotation","org.axonframework.messaging.core.conversion","org.axonframework.messaging.core.unitofwork"] | ["monitoring","commandhandling","eventhandling","token","eventstreaming","core","annotation","conversion","unitofwork"] |
| axoniq-spring-boot-autoconfigure-5.4.2.jar | axon-messaging-5.4.2.jar | 9 | 65 | 0.13846153846153847 | ["org.axonframework.messaging.eventhandling.conversion","org.axonframework.messaging.eventhandling.processing","org.axonframework.messaging.eventhandling.processing.streaming","org.axonframework.messaging.eventhandling.processing.streaming.pooled","org.axonframework.messaging.eventhandling.processing.subscribing","org.axonframework.messaging.core","org.axonframework.messaging.core.conversion","org.axonframework.messaging.core.unitofwork.transaction.jdbc","org.axonframework.messaging.core.unitofwork.transaction.jpa"] | ["conversion","processing","streaming","pooled","subscribing","core","jdbc","jpa"] |
| axon-server-connector-5.4.2.jar | axon-eventsourcing-5.4.2.jar | 3 | 18 | 0.16666666666666666 | ["org.axonframework.eventsourcing.snapshot.store","org.axonframework.eventsourcing.snapshot.api","org.axonframework.eventsourcing.eventstore"] | ["store","api","eventstore"] |
| axon-update-5.4.2.jar | axon-common-5.4.2.jar | 3 | 16 | 0.1875 | ["org.axonframework.common","org.axonframework.common.annotation","org.axonframework.common.configuration"] | ["common","annotation","configuration"] |
| axon-conversion-5.4.2.jar | axon-common-5.4.2.jar | 3 | 16 | 0.1875 | ["org.axonframework.common","org.axonframework.common.annotation","org.axonframework.common.infra"] | ["common","annotation","infra"] |
| axoniq-spring-boot-autoconfigure-5.4.2.jar | axon-common-5.4.2.jar | 3 | 16 | 0.1875 | ["org.axonframework.common","org.axonframework.common.annotation","org.axonframework.common.configuration"] | ["common","annotation","configuration"] |

[Full data](./Java_Artifact/ArtifactPackageUsage.csv)

### 2.5 Class Usage Across Artifacts

Classes used across artifacts — extraction candidates. High reuse = type grown beyond original boundary.

> Rows are sorted by priority — most reused classes across artifacts first.

| artifactName | dependentArtifactName | fullPackageName | fullDependentPackageName | dependentTypes | dependentPackageTypes | typeUsagePercentage | dependentTypeNameExamples |
| --- | --- | --- | --- | --- | --- | --- | --- |
| axon-eventsourcing-5.4.2.jar | axon-messaging-5.4.2.jar | org.axonframework.eventsourcing.snapshot.inmemory | org.axonframework.messaging.core | 1 | 95 | 0.0105 | ["org.axonframework.messaging.core.QualifiedName"] |
| axon-eventsourcing-5.4.2.jar | axon-messaging-5.4.2.jar | org.axonframework.eventsourcing.snapshot.store | org.axonframework.messaging.core | 1 | 95 | 0.0105 | ["org.axonframework.messaging.core.QualifiedName"] |
| axon-server-connector-5.4.2.jar | axon-messaging-5.4.2.jar | io.axoniq.framework.axonserver.connector.snapshot | org.axonframework.messaging.core | 1 | 95 | 0.0105 | ["org.axonframework.messaging.core.QualifiedName"] |
| axon-eventsourcing-5.4.2.jar | axon-messaging-5.4.2.jar | org.axonframework.eventsourcing.snapshot.store.tracing | org.axonframework.messaging.core | 1 | 95 | 0.0105 | ["org.axonframework.messaging.core.QualifiedName"] |
| axon-test-5.4.2.jar | axon-messaging-5.4.2.jar | org.axonframework.test.matchers | org.axonframework.messaging.core | 1 | 95 | 0.0105 | ["org.axonframework.messaging.core.Message"] |
| axon-eventsourcing-5.4.2.jar | axon-messaging-5.4.2.jar | org.axonframework.eventsourcing.eventstore.tracing.attributes | org.axonframework.messaging.core | 1 | 95 | 0.0105 | ["org.axonframework.messaging.core.Message"] |
| axon-eventsourcing-5.4.2.jar | axon-messaging-5.4.2.jar | org.axonframework.eventsourcing.eventstore.tracing | org.axonframework.messaging.core | 1 | 95 | 0.0105 | ["org.axonframework.messaging.core.MessageStream"] |
| axon-eventsourcing-5.4.2.jar | axon-messaging-5.4.2.jar | org.axonframework.eventsourcing | org.axonframework.messaging.core | 1 | 95 | 0.0105 | ["org.axonframework.messaging.core.Context$ResourceKey"] |
| axon-modelling-5.4.2.jar | axon-messaging-5.4.2.jar | org.axonframework.modelling.repository | org.axonframework.messaging.core | 1 | 95 | 0.0105 | ["org.axonframework.messaging.core.Context$ResourceKey"] |
| axoniq-tracing-micrometer-5.4.2.jar | axon-messaging-5.4.2.jar | io.axoniq.framework.tracing.micrometer.propagator | org.axonframework.messaging.core | 1 | 95 | 0.0105 | ["org.axonframework.messaging.core.Metadata"] |

[Full data](./Java_Artifact/ClassesPerPackageUsageAcrossArtifacts.csv)

### 2.6 File Distance Distribution

**File distance** = min directory changes to reach dependency. High distance = misalignment between architecture and folder structure. Distance 0 = same directory.

| directoryDistance | numberOfDependencies | percentageOfDependencies | numberOfDependencyUsers | numberOfDependencyProviders | examples |
| --- | --- | --- | --- | --- | --- |
| 0 | 5008 | 65.47 | 1219 | 1239 | ["/axoniq-spring-boot-autoconfigure-5.4.2.jar uses /axon-messaging-5.4.2.jar","/axon-eventsourcing-5.4.2.jar uses /axon-messaging-5.4.2.jar","/axon-server-connector-5.4.2.jar uses /axon-messaging-5.4.2.jar","/axon-test-5.4.2.jar uses /axon-messaging-5.4.2.jar"] |
| 4 | 2641 | 34.53 | 772 | 322 | ["/org/axonframework/test/util uses /org/axonframework/messaging/monitoring","/io/axoniq/framework/axonserver/connector/command uses /org/axonframework/messaging/commandhandling","/org/axonframework/test/util uses /org/axonframework/messaging/commandhandling","/org/axonframework/modelling/entity uses /org/axonframework/messaging/commandhandling"] |

[Full data](./Distance_distribution_between_dependent_files.csv)

---

## 3. TypeScript Internal Structure

### 3.1 TypeScript Module Listing

Modules by element count and dependency connectivity. Reveals central and complex modules.

⚠️ _No data available — TypeScript not detected in this codebase._

### 3.2 Widely Used TypeScript Elements

Elements imported by most modules (high ripple risk). Shared utilities or core domain concepts.

⚠️ _No data available — TypeScript not detected in this codebase._

### 3.3 Module Element Usage by Dependent Modules

Low `usedElementsPercent` = public API wider than needed. Candidates for narrower interface.

⚠️ _No data available — TypeScript not detected in this codebase._

---

## 3.4 SCIP Semantic Index Structure

SCIP (Semantic Code Intelligence Protocol) indexes represent language-agnostic dependency graphs for TypeScript, Go, Rust, and other supported languages. Modules map to source directories; artifacts to package identifiers.

### 3.4.1 SCIP Module Listing

Modules by type count and dependency connectivity. High incoming = widely imported; high outgoing = broad consumer.



### 3.4.2 SCIP Artifact Listing

Artifacts (package + version) by dependency count. `isExternal = true` = no internal source types.



### 3.4.3 SCIP Internal Types

SCIP internal types are numerous and fine-grained — a live table would be impractical. Topological sort results (build order and level) are available in the CSV files below. Type-level visualization is intentionally omitted; use the module-level graphs for structural overview.



---

## 4. Path Finding

Reveals dependency chain **depth and complexity**.

**All Pairs Shortest Path (APSP)**: Graph diameter = longest shortest path. Metric of structural depth.

**Longest Path**: Max directed path in DAG. Critical for build ordering. Requires acyclic graph — run after cyclic-dependencies domain.

### 4.1 Java Package Path Finding

Intra-artifact pairs highlighted; intermediate paths may cross artifact boundaries.

#### 4.1.1 All Pairs Shortest Path

Graph diameter = longest shortest path. Higher = deeper transitive dependencies.

| distance | pairCount | sourceNodeCount | targetNodeCount | examples |
| --- | --- | --- | --- | --- |
| 5 | 117 | 28 | 26 | ["/org/axonframework/messaging/eventhandling/conversion ->/org/axonframework/messaging/commandhandling/gateway","/org/axonframework/messaging/eventhandling/processing/streaming ->/org/axonframework/messaging/commandhandling/gateway"] |
| 4 | 750 | 101 | 53 | ["/org/axonframework/messaging/tracing/annotation ->/org/axonframework/messaging/monitoring/interception","/org/axonframework/messaging/tracing/attributes/configuration ->/org/axonframework/messaging/monitoring/interception"] |
| 3 | 1287 | 118 | 70 | ["/io/axoniq/framework/axonserver/connector/configuration ->/org/axonframework/messaging/monitoring","/org/axonframework/messaging/tracing/configuration ->/org/axonframework/messaging/monitoring/interception"] |
| 2 | 1226 | 127 | 92 | ["/org/axonframework/messaging/core/timeout ->/org/axonframework/messaging/monitoring","/org/axonframework/messaging/eventhandling/configuration ->/org/axonframework/messaging/monitoring/interception"] |
| 1 | 965 | 137 | 114 | ["/org/axonframework/messaging/monitoring/interception ->/org/axonframework/messaging/monitoring","/org/axonframework/messaging/monitoring/configuration ->/org/axonframework/messaging/monitoring"] |

[Full data per project](./Java_Package/Package_all_pairs_shortest_paths_distribution_per_project.csv)


![Java_Package_AllPairsShortestPath_Bar](./Java_Package/Java_Package_AllPairsShortestPath_Bar.svg)

![Java_Package_AllPairsShortestPath_Pie](./Java_Package/Java_Package_AllPairsShortestPath_Pie.svg)

![Java_Package_AllPairsShortestPath_StackedBar_Log](./Java_Package/Java_Package_AllPairsShortestPath_StackedBar_Log.svg)

![Java_Package_AllPairsShortestPath_StackedBar_Normalised](./Java_Package/Java_Package_AllPairsShortestPath_StackedBar_Normalised.svg)

![Java_Package_GraphDiameter_per_Project](./Java_Package/Java_Package_GraphDiameter_per_Project.svg)

#### 4.1.2 Longest Path

Deepest sequential dependency chain. Worst-case build depth if non-parallelized.

| distance | pathsCount |
| --- | --- |
| 6 | 1 |
| 5 | 7 |
| 4 | 14 |
| 3 | 23 |
| 2 | 27 |
| 1 | 24 |
| 0 | 28 |

[Full data per project](./Java_Package/Package_longest_paths_distribution.csv)


![Java_Package_LongestPath_Bar](./Java_Package/Java_Package_LongestPath_Bar.svg)

![Java_Package_LongestPath_Pie](./Java_Package/Java_Package_LongestPath_Pie.svg)

![Java_Package_LongestPath_StackedBar_Log](./Java_Package/Java_Package_LongestPath_StackedBar_Log.svg)

![Java_Package_LongestPath_StackedBar_Normalised](./Java_Package/Java_Package_LongestPath_StackedBar_Normalised.svg)

![Java_Package_MaxLongestPath_per_Project](./Java_Package/Java_Package_MaxLongestPath_per_Project.svg)

### 4.2 Java Artifact Path Finding

Coarsest view — artifact (JAR) level. Build parallelism and max sequential depth.

#### 4.2.1 All Pairs Shortest Path

Artifact-level graph diameter. Cycles rare at this level.

| distance | pairCount | sourceNodeCount | targetNodeCount | examples |
| --- | --- | --- | --- | --- |
| 2 | 4 | 3 | 2 | ["/axoniq-tracing-micrometer-5.4.2.jar ->/axon-conversion-5.4.2.jar","/axon-test-5.4.2.jar ->/axon-conversion-5.4.2.jar"] |
| 1 | 27 | 9 | 7 | ["/axoniq-tracing-micrometer-5.4.2.jar ->/axon-messaging-5.4.2.jar","/axon-modelling-5.4.2.jar ->/axon-messaging-5.4.2.jar"] |

[Full data per project](./Java_Artifact/Artifact_all_pairs_shortest_paths_distribution_per_project.csv)


![Java_Artifact_AllPairsShortestPath_Bar](./Java_Artifact/Java_Artifact_AllPairsShortestPath_Bar.svg)

![Java_Artifact_AllPairsShortestPath_Pie](./Java_Artifact/Java_Artifact_AllPairsShortestPath_Pie.svg)

#### 4.2.2 Longest Path

Critical path for sequential artifact building.

| distance | pathsCount |
| --- | --- |
| 6 | 1 |
| 5 | 1 |
| 4 | 1 |
| 3 | 1 |
| 2 | 1 |
| 1 | 2 |
| 0 | 3 |

[Full data per project](./Java_Artifact/Artifact_longest_paths_distribution.csv)


![Java_Artifact_LongestPath_Bar](./Java_Artifact/Java_Artifact_LongestPath_Bar.svg)

![Java_Artifact_LongestPath_Pie](./Java_Artifact/Java_Artifact_LongestPath_Pie.svg)

### 4.3 TypeScript Module Path Finding

TypeScript module dependency chains. Comparable to Java Package view.

#### 4.3.1 All Pairs Shortest Path

Graph diameter = longest shortest path among module pairs. Higher = deeper transitive imports.

⚠️ _No data available — TypeScript not detected in this codebase._



#### 4.3.2 Longest Path

Deepest sequential TypeScript import chain.

⚠️ _No data available — TypeScript not detected in this codebase._



---

## 4.4 SCIP Semantic Index Path Finding

SCIP graphs may contain cycles; path finding runs on the SCC condensed DAG. Each SCC component represents either a single module or a cycle. Longest paths operate on the component graph.

### 4.4.1 SCIP Module Path Finding

#### 4.4.1.1 All Pairs Shortest Path

Graph diameter over SCIP modules. Higher = deeper transitive dependency chains.





#### 4.4.1.2 SCC Longest Path

Longest path through the condensed module DAG. Pre-computed from CSV — SCC projection is ephemeral.





### 4.4.2 SCIP Artifact Path Finding

#### 4.4.2.1 All Pairs Shortest Path

Artifact-level graph diameter.





#### 4.4.2.2 SCC Longest Path

Longest path through the condensed artifact DAG.





---

## 5. Topological Sort

Assigns **build level** to each node: Level 0 (no dependencies) → Level N (depends on level N−1).

**Critical path** = max level = min sequential build steps with full parallelism. Highest-level node = most central.

### 5.1 Critical Path Lengths

Max build level per abstraction. Higher = deeper sequential chain.

| abstractionLevel | nodeCount | maxBuildLevel |
| --- | --- | --- |
| Java Artifact | 10 | 6 |
| Java Package | 142 | 11 |

Full topological sort results (node-level build order and level assignments) are in the abstraction-level CSV files under each subdirectory of `reports/internal-dependencies/`.

---

## 6. Graph Visualizations

Directed graphs: node color = build level (darker = higher level = more transitive deps above).

### 6.1 Java Artifact Graphs

**Build levels**: Full artifact hierarchy. **Longest paths**: Isolated chain + contributor view.


![Java Artifact Build Levels](./Java_Artifact/Graph_Visualizations/JavaArtifactBuildLevels.svg)


![Java Artifact Longest Paths (Isolated)](./Java_Artifact/Graph_Visualizations/JavaArtifactLongestPathsIsolated.svg)


![Java Artifact Longest Paths (with contributors)](./Java_Artifact/Graph_Visualizations/JavaArtifactLongestPaths.svg)


### 6.2 TypeScript Module Graphs

**Build levels**: Module layering view. **Longest paths**: Isolated chain + contributor view.

⚠️ _No data available — TypeScript not detected in this codebase._

### 6.3 NPM Package Graphs

Build levels and longest paths for NPM packages (prod + dev dependencies).

⚠️ _No data available — TypeScript not detected in this codebase._

---

## 6.4 SCIP Semantic Index Graphs

SCC-based build level graphs and longest path visualizations for SCIP modules and artifacts.
Types are excluded: at the type granularity the graph becomes too large and detailed to be useful — use the module-level graphs for structural overview. Topological sort CSV data for types is available in the CSV report directories.

### 6.4.1 SCIP Module Graphs

**Build levels**: SCC component hierarchy. **Longest paths**: Isolated chain + contributor view (cycle nodes condensed).



---

## 7. Glossary and Column Definitions

| Term | Definition |
|------|-----------|
| `Graph Diameter` | Longest shortest path. Structural depth metric. |
| `Longest Path` | Max directed path in DAG; critical build path. |
| `File Distance` | Min directory changes to dependency. |
| `Build Level` | Topological sort level (0 = no deps). |
| `usedTypesPercent` | % of package types actually used by dependents. Low = ISP violation. |
| `usedPackagesPercent` | % of artifact packages used by dependents. Low = wide API. |
| `usedElementsPercent` | % of module elements imported by dependents. |
| `Instability` | Outgoing / (incoming + outgoing) deps. 0 = stable; 1 = unstable. |
| `Abstractness` | (Abstract types) / (total types). 0 = concrete; 1 = abstract. |
| `Distance from Main Sequence` | Gap from ideal balance `A + I = 1`. High = pain or uselessness. |
| `Zone of Pain` | Concrete + stable = hard to change/remove. |
| `Zone of Uselessness` | Abstract + unstable = unused abstractions. |

---

## 8. Object-Oriented Design Metrics

Measures conformance to Stable Abstractions Principle(Robert C. Martin): stable components should be abstract; concrete ones unstable.

**Scatter chart**: Abstractness vs. Instability. Green diagonal = Main Sequence (`A + I = 1`). Far off = problem zone.

**Problem zones**: Zone of Pain (concrete + stable) | Zone of Uselessness (abstract + unstable).

**Bar charts**: Top connected packages/modules.

### 8.1 Java Packages (without sub-packages)


![Java Package Main Sequence](./Java_Package/Java_Package_MainSequence.svg)



![Java Package Incoming Dependencies](./Java_Package/Java_Package_IncomingDependencies_Bar.svg)



![Java Package Outgoing Dependencies](./Java_Package/Java_Package_OutgoingDependencies_Bar.svg)


### 8.2 Java Packages (including sub-packages)


![Java Package (Including Sub-packages) Main Sequence](./Java_Package/Java_Package_IncludingSubpackages_MainSequence.svg)



![Java Package (Including Sub-packages) Incoming Dependencies](./Java_Package/Java_Package_IncludingSubpackages_IncomingDependencies_Bar.svg)



![Java Package (Including Sub-packages) Outgoing Dependencies](./Java_Package/Java_Package_IncludingSubpackages_OutgoingDependencies_Bar.svg)


### 8.3 TypeScript Modules

⚠️ _No data available — TypeScript not detected in this codebase._

⚠️ _No data available — TypeScript not detected in this codebase._

⚠️ _No data available — TypeScript not detected in this codebase._

---

## 8.4 SCIP Semantic Index OO Design Metrics

Same principle as Java/TypeScript. Abstractness = abstract types / total types per module. Instability = outgoing / (incoming + outgoing) module dependencies. Visibility metrics are omitted for SCIP (not applicable).

### 8.4.1 SCIP Semantic Index Modules







---

## 9. Visibility Metrics

Measures public vs. internal API exposure. High visibility = exposed more than necessary; low = tightly encapsulated.

**Percentile plots** (p25, p50, p75) vs. size (log scale): large artifacts vs. small visibility patterns.

**Scatter charts**: Artifact/project median visibility vs. size • Package/module individual visibility vs. size.

### 9.1 Java Visibility

#### 9.1.1 Artifact-Level Visibility Percentiles


![Java Artifact Visibility Percentiles](./Java_Artifact/Java_Artifact_VisibilityPercentiles.svg)


#### 9.1.2 Artifact-Level Relative Visibility


![Java Artifact Relative Visibility](./Java_Artifact/Java_Artifact_RelativeVisibility.svg)


#### 9.1.3 Package-Level Relative Visibility


![Java Package Relative Visibility](./Java_Package/Java_Package_RelativeVisibility.svg)


### 9.2 TypeScript Visibility

#### 9.2.1 Project-Level Visibility Percentiles

⚠️ _No data available — TypeScript not detected in this codebase._

#### 9.2.2 Project-Level Relative Visibility

⚠️ _No data available — TypeScript not detected in this codebase._

#### 9.2.3 Module-Level Relative Visibility

⚠️ _No data available — TypeScript not detected in this codebase._

---

## 10. Code Vocabulary

**Word cloud**: Vocabulary from all code element names (filtered for generic words). Reveals domain concepts and naming patterns.


![Code Names Wordcloud](./CodeNamesWordcloud.svg)

