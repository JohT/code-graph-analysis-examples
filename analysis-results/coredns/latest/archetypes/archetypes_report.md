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
| 7282 | 10 | 10 | 10 |

### 1.2 Overview of Analyzed Structures

| Abstraction Level | Units | Authorities | Bottlenecks | Hubs |
| --- | --- | --- | --- | --- |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | 831 | 5 | 5 | 5 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexInternalType,_SemanticCodeIndexStruct | 214 | 3 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexVariable,_SemanticCodeIndexVariable | 210 | 1 | 3 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexTypeAlias,_SemanticCodeIndexTypeAlias | 205 | 1 | 1 | 4 |
| SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 2596 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | 847 | 0 | 1 | 1 |
| SCIP,SemanticCodeIndexInternalFile | 737 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexInternalType,_SemanticCodeIndexFile | 727 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexMethod,SemanticCodeIndexInternalExecutable | 564 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexModule | 106 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexPackage | 103 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexAbstractMethod,SemanticCodeIndexInternalExecutable | 62 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexArtifact | 53 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexInternalType,_SemanticCodeIndexInterface | 27 | 0 | 0 | 0 |

### 1.3 Overview Charts

#### Treemap Charts

![SCIPTreemap1ArchetypesOverviewPerDirectory](./SCIPTreemap1ArchetypesOverviewPerDirectory.svg)

![SCIPTreemap2ArchetypeAuthorityPerDirectory](./SCIPTreemap2ArchetypeAuthorityPerDirectory.svg)

![SCIPTreemap3ArchetypeBottleneckPerDirectory](./SCIPTreemap3ArchetypeBottleneckPerDirectory.svg)

![SCIPTreemap4ArchetypeHubPerDirectory](./SCIPTreemap4ArchetypeHubPerDirectory.svg)

---

## 2. Deep Dives by Abstraction Level

### 2.1 SCIP SemanticCodeIndexInternalSymbol

#### Archetype Distribution

| Archetype | Count | Max. Rank | Examples |
| --- | --- | --- | --- |
| Authority | 10 | 10 | Namespace, Join, Warningf |
| Bottleneck | 10 | 10 | splitZone, log, pluginName |
| Hub | 8 | 10 | zones, Type, wildcardFunc |

#### Graph Visualizations

#### Graph Visualizations

##### TopHub Graph Visualizations

![TopHub 1](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopHub1.svg)

![TopHub 2](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopHub2.svg)

![TopHub 3](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopHub3.svg)

![TopHub 4](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopHub4.svg)

![TopHub 5](./SCIP_SemanticCodeIndexInternalSymbol/GraphVisualizations/TopHub5.svg)

---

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

