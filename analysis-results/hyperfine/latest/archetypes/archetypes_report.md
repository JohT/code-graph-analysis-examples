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
| 1201 | 12 | 10 | 0 |

### 1.2 Overview of Analyzed Structures

| Abstraction Level | Units | Authorities | Bottlenecks | Hubs |
| --- | --- | --- | --- | --- |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexStruct | 30 | 4 | 1 | 0 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexEnum | 13 | 3 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexUnknown | 105 | 2 | 5 | 0 |
| SCIP,SemanticCodeIndexModule | 10 | 2 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexTypeAlias,_SemanticCodeIndexTypeAlias | 32 | 1 | 0 | 0 |
| SCIP,SemanticCodeIndexExternalSymbol,SemanticCodeIndexExternalType | 697 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexMethod,SemanticCodeIndexInternalExecutable | 98 | 0 | 3 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexFunction,_SemanticCodeIndexFunction,SemanticCodeIndexInternalExecutable | 49 | 0 | 1 | 0 |
| SCIP,SemanticCodeIndexInternalType,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexFile | 43 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalFile | 43 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexEnumMember | 42 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexArtifact | 35 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,SemanticCodeIndexVariable,_SemanticCodeIndexVariable | 3 | 0 | 0 | 0 |
| SCIP,SemanticCodeIndexInternalSymbol,_SemanticCodeIndexMacro | 1 | 0 | 0 | 0 |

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
| Authority | 10 | 10 | Command, Metric, MetricSelection |
| Bottleneck | 10 | 10 | hyperfine, run, benchmark |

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
| Authority | 2 | 2 | src, src/benchmark |

#### Graph Visualizations

#### Graph Visualizations

##### TopAuthority Graph Visualizations

![TopAuthority 1](./SCIP_SemanticCodeIndexModule/GraphVisualizations/TopAuthority1.svg)

![TopAuthority 2](./SCIP_SemanticCodeIndexModule/GraphVisualizations/TopAuthority2.svg)

--

