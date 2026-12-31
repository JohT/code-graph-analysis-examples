---
title: "Internal Dependencies Report"
generated: "2026-12-31"
model_version: "v6.1.0"
dataset: "react-router-scip-8.5.5"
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



### 2.2 Interface Segregation Principle Candidates

ISP (Robert C. Martin): Interfaces declaring many methods but callers use only a subset — extract focused sub-interfaces.

`usageRatio` (lower = stronger candidate), `callerCount` (high + low ratio = higher priority). `exampleCalledMethods` shows methods to extract.



### 2.3 Widely Used Java Types

Types used by most packages (high ripple risk on changes). Sorted by usage count descending.



### 2.4 Overly Broad Artifact Dependencies

Artifact dependencies where dependents use only a small `usedPackagesPercent`. Low % = optimization/removal candidate.



### 2.5 Class Usage Across Artifacts

Classes used across artifacts — extraction candidates. High reuse = type grown beyond original boundary.

> Rows are sorted by priority — most reused classes across artifacts first.



### 2.6 File Distance Distribution

**File distance** = min directory changes to reach dependency. High distance = misalignment between architecture and folder structure. Distance 0 = same directory.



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

| projectName | moduleFqn | moduleName | numberOfTypes | numberOfFunctions | incomingDependencies | outgoingDependencies | isTest |
| --- | --- | --- | --- | --- | --- | --- | --- |
| react-router-8.5.5 | packages/react-router/lib/router | router | 0 | 0 | 750 | 21 | false |
| react-router-8.5.5 | packages/react-router-dev/config | config | 0 | 0 | 280 | 15 | false |
| react-router-8.5.5 | scripts/utils | utils | 0 | 0 | 181 | 0 | false |
| react-router-8.5.5 | packages/react-router/lib/server-runtime | server-runtime | 0 | 0 | 150 | 324 | false |
| react-router-8.5.5 | packages/react-router/lib/dom/ssr | ssr | 0 | 0 | 149 | 220 | false |
| react-router-8.5.5 | packages/react-router-dev/vite | vite | 0 | 0 | 114 | 282 | false |
| react-router-8.5.5 | packages/react-router-dev | react-router-dev | 0 | 0 | 97 | 22 | false |
| react-router-8.5.5 | packages/react-router/lib/rsc | rsc | 0 | 0 | 45 | 187 | false |
| react-router-8.5.5 | packages/react-router/lib | lib | 0 | 0 | 39 | 56 | false |
| react-router-8.5.5 | packages/react-router-dev/vite/plugins | plugins | 0 | 0 | 39 | 3 | false |

[Full data](./SCIP_Semantic_Index_Module/List_all_SCIP_modules.csv)

### 3.4.2 SCIP Artifact Listing

Artifacts (package + version) by dependency count. `isExternal = true` = no internal source types.

| projectName | artifactName | version | incomingDependencies | outgoingDependencies | isExternal |
| --- | --- | --- | --- | --- | --- |
| react-router-8.5.5 | architect | 8.5.5 | 1 | 0 | false |
| react-router-8.5.5 | create-react-router | 8.5.5 | 1 | 0 | false |
| react-router-8.5.5 | express | 8.5.5 | 1 | 0 | false |
| react-router-8.5.5 | fs-routes | 8.5.5 | 1 | 0 | false |
| react-router-8.5.5 | node | 8.5.5 | 1 | 0 | false |
| react-router-8.5.5 | react-router | 8.5.5 | 1 | 0 | false |
| react-router-8.5.5 | remix-routes-option-adapter | 8.5.5 | 1 | 0 | false |
| react-router-8.5.5 | cloudflare | 8.5.5 | 0 | 7 | false |
| null | aws-lambda | 8.10.161 | 0 | 0 | true |
| null | babel-dead-code-elimination | 1.0.12 | 0 | 0 | true |

[Full data](./SCIP_Semantic_Index_Artifact/List_all_SCIP_artifacts.csv)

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

⚠️ _No data available — Java not detected in this codebase._



#### 4.1.2 Longest Path

Deepest sequential dependency chain. Worst-case build depth if non-parallelized.

⚠️ _No data available — Java not detected in this codebase._



### 4.2 Java Artifact Path Finding

Coarsest view — artifact (JAR) level. Build parallelism and max sequential depth.

#### 4.2.1 All Pairs Shortest Path

Artifact-level graph diameter. Cycles rare at this level.

⚠️ _No data available — Java not detected in this codebase._



#### 4.2.2 Longest Path

Critical path for sequential artifact building.

⚠️ _No data available — Java not detected in this codebase._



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

| distance | pairCount | sourceNodeCount | targetNodeCount | examples |
| --- | --- | --- | --- | --- |
| 5 | 1 | 1 | 1 | [] |
| 4 | 10 | 5 | 4 | [] |
| 3 | 22 | 11 | 11 | [] |
| 2 | 88 | 22 | 27 | [] |
| 1 | 96 | 39 | 44 | [] |

[Full data per project](./SCIP_Semantic_Index_Module/SemanticCodeIndexModule_all_pairs_shortest_paths_distribution_per_project.csv)


![SCIP_Semantic_Index_Module_AllPairsShortestPath_Bar](./SCIP_Semantic_Index_Module/SCIP_Semantic_Index_Module_AllPairsShortestPath_Bar.svg)

![SCIP_Semantic_Index_Module_AllPairsShortestPath_Pie](./SCIP_Semantic_Index_Module/SCIP_Semantic_Index_Module_AllPairsShortestPath_Pie.svg)

![SCIP_Semantic_Index_Module_AllPairsShortestPath_StackedBar_Log](./SCIP_Semantic_Index_Module/SCIP_Semantic_Index_Module_AllPairsShortestPath_StackedBar_Log.svg)

![SCIP_Semantic_Index_Module_AllPairsShortestPath_StackedBar_Normalised](./SCIP_Semantic_Index_Module/SCIP_Semantic_Index_Module_AllPairsShortestPath_StackedBar_Normalised.svg)

![SCIP_Semantic_Index_Module_GraphDiameter_per_Project](./SCIP_Semantic_Index_Module/SCIP_Semantic_Index_Module_GraphDiameter_per_Project.svg)

#### 4.4.1.2 SCC Longest Path

Longest path through the condensed module DAG. Pre-computed from CSV — SCC projection is ephemeral.




![SCIP_Semantic_Index_Module_LongestPath_Bar](./SCIP_Semantic_Index_Module/SCIP_Semantic_Index_Module_LongestPath_Bar.svg)

![SCIP_Semantic_Index_Module_LongestPath_Pie](./SCIP_Semantic_Index_Module/SCIP_Semantic_Index_Module_LongestPath_Pie.svg)

![SCIP_Semantic_Index_Module_LongestPath_StackedBar_Log](./SCIP_Semantic_Index_Module/SCIP_Semantic_Index_Module_LongestPath_StackedBar_Log.svg)

![SCIP_Semantic_Index_Module_LongestPath_StackedBar_Normalised](./SCIP_Semantic_Index_Module/SCIP_Semantic_Index_Module_LongestPath_StackedBar_Normalised.svg)

![SCIP_Semantic_Index_Module_MaxLongestPath_per_Project](./SCIP_Semantic_Index_Module/SCIP_Semantic_Index_Module_MaxLongestPath_per_Project.svg)

### 4.4.2 SCIP Artifact Path Finding

#### 4.4.2.1 All Pairs Shortest Path

Artifact-level graph diameter.

| distance | pairCount | sourceNodeCount | targetNodeCount | examples |
| --- | --- | --- | --- | --- |
| 1 | 6 | 1 | 6 | ["@react-router/cloudflare ->create-react-router","@react-router/cloudflare ->@react-router/express"] |

[Full data per project](./SCIP_Semantic_Index_Artifact/SemanticCodeIndexArtifact_all_pairs_shortest_paths_distribution_per_project.csv)


![SCIP_Semantic_Index_Artifact_AllPairsShortestPath_Bar](./SCIP_Semantic_Index_Artifact/SCIP_Semantic_Index_Artifact_AllPairsShortestPath_Bar.svg)

![SCIP_Semantic_Index_Artifact_AllPairsShortestPath_Pie](./SCIP_Semantic_Index_Artifact/SCIP_Semantic_Index_Artifact_AllPairsShortestPath_Pie.svg)

#### 4.4.2.2 SCC Longest Path

Longest path through the condensed artifact DAG.




![SCIP_Semantic_Index_Artifact_LongestPath_Bar](./SCIP_Semantic_Index_Artifact/SCIP_Semantic_Index_Artifact_LongestPath_Bar.svg)

![SCIP_Semantic_Index_Artifact_LongestPath_Pie](./SCIP_Semantic_Index_Artifact/SCIP_Semantic_Index_Artifact_LongestPath_Pie.svg)

---

## 5. Topological Sort

Assigns **build level** to each node: Level 0 (no dependencies) → Level N (depends on level N−1).

**Critical path** = max level = min sequential build steps with full parallelism. Highest-level node = most central.

### 5.1 Critical Path Lengths

Max build level per abstraction. Higher = deeper sequential chain.

| abstractionLevel | nodeCount | maxBuildLevel |
| --- | --- | --- |
| SCIP Artifact | 7 | 1 |
| SCIP Module | 59 | 2 |

Full topological sort results (node-level build order and level assignments) are in the abstraction-level CSV files under each subdirectory of `reports/internal-dependencies/`.

---

## 6. Graph Visualizations

Directed graphs: node color = build level (darker = higher level = more transitive deps above).

### 6.1 Java Artifact Graphs

**Build levels**: Full artifact hierarchy. **Longest paths**: Isolated chain + contributor view.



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


![SCIP Module Build Levels](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleBuildLevels.svg)


![SCIP Module Longest Paths (Isolated)](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleLongestPathsIsolated.svg)


![SCIP Module Longest Paths (with contributors)](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleLongestPaths.svg)


![SCIP Artifact Build Levels](./SCIP_Semantic_Index_Artifact/Graph_Visualizations/ScipArtifactBuildLevels.svg)


![SCIP Artifact Longest Paths (Isolated)](./SCIP_Semantic_Index_Artifact/Graph_Visualizations/ScipArtifactLongestPathsIsolated.svg)


![SCIP Artifact Longest Paths (with contributors)](./SCIP_Semantic_Index_Artifact/Graph_Visualizations/ScipArtifactLongestPaths.svg)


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

⚠️ _No data available — Java not detected in this codebase._

⚠️ _No data available — Java not detected in this codebase._

⚠️ _No data available — Java not detected in this codebase._

### 8.2 Java Packages (including sub-packages)

⚠️ _No data available — Java not detected in this codebase._

⚠️ _No data available — Java not detected in this codebase._

⚠️ _No data available — Java not detected in this codebase._

### 8.3 TypeScript Modules

⚠️ _No data available — TypeScript not detected in this codebase._

⚠️ _No data available — TypeScript not detected in this codebase._

⚠️ _No data available — TypeScript not detected in this codebase._

---

## 8.4 SCIP Semantic Index OO Design Metrics

Same principle as Java/TypeScript. Abstractness = abstract types / total types per module. Instability = outgoing / (incoming + outgoing) module dependencies. Visibility metrics are omitted for SCIP (not applicable).

### 8.4.1 SCIP Semantic Index Modules


![SCIP Module Main Sequence](./SCIP_Semantic_Index_Module/SCIP_Module_MainSequence.svg)



![SCIP Module Incoming Dependencies](./SCIP_Semantic_Index_Module/SCIP_Module_IncomingDependencies_Bar.svg)



![SCIP Module Outgoing Dependencies](./SCIP_Semantic_Index_Module/SCIP_Module_OutgoingDependencies_Bar.svg)


---

## 9. Visibility Metrics

Measures public vs. internal API exposure. High visibility = exposed more than necessary; low = tightly encapsulated.

**Percentile plots** (p25, p50, p75) vs. size (log scale): large artifacts vs. small visibility patterns.

**Scatter charts**: Artifact/project median visibility vs. size • Package/module individual visibility vs. size.

### 9.1 Java Visibility

#### 9.1.1 Artifact-Level Visibility Percentiles

⚠️ _No data available — Java not detected in this codebase._

#### 9.1.2 Artifact-Level Relative Visibility

⚠️ _No data available — Java not detected in this codebase._

#### 9.1.3 Package-Level Relative Visibility

⚠️ _No data available — Java not detected in this codebase._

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

