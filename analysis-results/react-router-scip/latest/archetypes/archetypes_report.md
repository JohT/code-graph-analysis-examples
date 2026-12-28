# 📊 Archetypes Report

## 1. Executive Overview

This report classifies code units into structural archetypes based on graph-based features.
The goal is to identify code that plays a distinctive structural role — such as being a widely-referenced authority, a critical bottleneck, or a highly-connected hub — using centrality and clustering metrics.

## 📚 Table of Contents

1. [Executive Overview](#1-executive-overview)
1. [Deep Dives by Abstraction Level](#2-deep-dives-by-abstraction-level)

---

### 1.1 Archetypes in total

| Analyzed Units | Authorities | Bottlenecks | Hubs |
| --- | --- | --- | --- |
| 5177 | 25 | 27 | 7 |

### 1.2 Overview of Analyzed Structures

| Abstraction Level | Units | Authorities | Bottlenecks | Hubs |
| --- | --- | --- | --- | --- |
| SCIP,SemanticCodeIndexModule | 124 | 9 | 10 | 0 |
| SCIP,SemanticCodeIndexArtifact | 112 | 6 | 7 | 7 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexInterface | 106 | 4 | 1 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | 547 | 2 | 1 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexTypeAlias,_SemanticCodeIndexTypeAlias | 201 | 2 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexProperty | 443 | 1 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexClass | 15 | 1 | 0 | 0 |
| SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 2310 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | 677 | 0 | 8 | 0 |
| SCIP,SemanticCodeIndexInternalFile | 447 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexVariable,_SemanticCodeIndexVariable | 107 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexMethod,SemanticCodeIndexInternalExecutable | 64 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexConstructor,SemanticCodeIndexInternalExecutable | 9 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexEnumMember | 9 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexEnum | 3 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexGetter,SemanticCodeIndexInternalExecutable | 3 | 0 | 0 | 0 |

### 1.3 Overview Charts

#### Treemap Charts

![SCIPTreemap1ArchetypesOverviewPerDirectory](./SCIPTreemap1ArchetypesOverviewPerDirectory.svg)

![SCIPTreemap2ArchetypeAuthorityPerDirectory](./SCIPTreemap2ArchetypeAuthorityPerDirectory.svg)

![SCIPTreemap3ArchetypeBottleneckPerDirectory](./SCIPTreemap3ArchetypeBottleneckPerDirectory.svg)

![SCIPTreemap4ArchetypeHubPerDirectory](./SCIPTreemap4ArchetypeHubPerDirectory.svg)

---

## 2. Deep Dives by Abstraction Level

### 2.3 SCIP SemanticCodeIndexArtifact

#### Archetype Distribution

| Archetype | Count | Max. Rank | Examples |
| --- | --- | --- | --- |
| Authority | 6 | 6 | create-react-router 8.5.5, @react-router/express 8.5.5, @react-router/fs-routes 8.5.5 |
| Bottleneck | 7 | 7 | create-react-router 8.5.5, @react-router/cloudflare 8.5.5, @react-router/express 8.5.5 |
| Hub | 7 | 7 | @react-router/cloudflare 8.5.5, create-react-router 8.5.5, @react-router/express 8.5.5 |

#### Graph Visualizations

#### Graph Visualizations

##### TopHub Graph Visualizations

![TopHub 1](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopHub1.svg)

![TopHub 2](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopHub2.svg)

![TopHub 3](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopHub3.svg)

![TopHub 4](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopHub4.svg)

![TopHub 5](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopHub5.svg)

---

##### TopBottleneck Graph Visualizations

![TopBottleneck 1](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopBottleneck1.svg)

![TopBottleneck 2](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopBottleneck2.svg)

![TopBottleneck 3](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopBottleneck3.svg)

![TopBottleneck 4](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopBottleneck4.svg)

![TopBottleneck 5](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopBottleneck5.svg)

---

##### TopAuthority Graph Visualizations

![TopAuthority 1](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopAuthority1.svg)

![TopAuthority 2](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopAuthority2.svg)

![TopAuthority 3](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopAuthority3.svg)

![TopAuthority 4](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopAuthority4.svg)

![TopAuthority 5](./SCIP_SemanticCodeIndexArtifact/GraphVisualizations/TopAuthority5.svg)

--

### 2.1 SCIP SemanticCodeIndexInternalSymbol

#### Archetype Distribution

| Archetype | Count | Max. Rank | Examples |
| --- | --- | --- | --- |
| Authority | 10 | 10 | RouteManifestEntry, invariant, Path |
| Bottleneck | 10 | 10 | router.ts, instrumentation.ts, server.ts |

#### Graph Visualizations

#### Graph Visualizations

##### TopBottleneck Graph Visualizations

![TopBottleneck 1](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopBottleneck1.svg)

![TopBottleneck 2](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopBottleneck2.svg)

![TopBottleneck 3](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopBottleneck3.svg)

![TopBottleneck 4](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopBottleneck4.svg)

![TopBottleneck 5](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopBottleneck5.svg)

---

##### TopAuthority Graph Visualizations

![TopAuthority 1](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopAuthority1.svg)

![TopAuthority 2](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopAuthority2.svg)

![TopAuthority 3](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopAuthority3.svg)

![TopAuthority 4](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopAuthority4.svg)

![TopAuthority 5](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopAuthority5.svg)

--

### 2.2 SCIP SemanticCodeIndexModule

#### Archetype Distribution

| Archetype | Count | Max. Rank | Examples |
| --- | --- | --- | --- |
| Authority | 9 | 9 | packages/react-router-dev/vite, packages/react-router/lib/dom/ssr, packages/react-router-dev |
| Bottleneck | 10 | 10 | packages/react-router/lib/types, packages/react-router, packages/react-router/lib/server-runtime |

#### Graph Visualizations

#### Graph Visualizations

##### TopBottleneck Graph Visualizations

![TopBottleneck 1](./SCIP_SemanticCodeIndexModule/GraphVisualizations/TopBottleneck1.svg)

![TopBottleneck 2](./SCIP_SemanticCodeIndexModule/GraphVisualizations/TopBottleneck2.svg)

![TopBottleneck 3](./SCIP_SemanticCodeIndexModule/GraphVisualizations/TopBottleneck3.svg)

![TopBottleneck 4](./SCIP_SemanticCodeIndexModule/GraphVisualizations/TopBottleneck4.svg)

![TopBottleneck 5](./SCIP_SemanticCodeIndexModule/GraphVisualizations/TopBottleneck5.svg)

---

##### TopAuthority Graph Visualizations

![TopAuthority 1](./SCIP_SemanticCodeIndexModule/GraphVisualizations/TopAuthority1.svg)

![TopAuthority 2](./SCIP_SemanticCodeIndexModule/GraphVisualizations/TopAuthority2.svg)

![TopAuthority 3](./SCIP_SemanticCodeIndexModule/GraphVisualizations/TopAuthority3.svg)

![TopAuthority 4](./SCIP_SemanticCodeIndexModule/GraphVisualizations/TopAuthority4.svg)

![TopAuthority 5](./SCIP_SemanticCodeIndexModule/GraphVisualizations/TopAuthority5.svg)

--

