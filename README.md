# Code Graph Analysis Pipeline Examples

This repository provides examples of how to analyze code across multiple languages using a fully automated GitHub Actions workflow pipeline with the [code-graph-analysis-pipeline](https://github.com/JohT/code-graph-analysis-pipeline).

The process involves three steps:

1. **Extract**: Prepare your code as either TypeScript/JavaScript source, Java artifacts, or a [SCIP](https://github.com/scip-code/scip) index (for Python, Rust, Go, TypeScript, and other languages), then upload it using [actions/upload-artifact](https://github.com/actions/upload-artifact). Optionally include Git history.

1. **Analyze**: Use the shared workflow [JohT/code-graph-analysis-pipeline/.github/workflows/public-analyze-code-graph.yml](https://github.com/JohT/code-graph-analysis-pipeline/blob/main/.github/workflows/public-analyze-code-graph.yml) to analyze the uploaded sources, then upload the results.

1. **Use**: Download the analysis results with [actions/download-artifact](https://github.com/actions/download-artifact) and consume them as needed.

<!-- TOC ignore:true -->
## Included Analysis Examples

| | | |
|---|---|---|
| ☕ **Java**<br>[AxonFramework](analysis-results/AxonFramework/latest/)<br>[:gear: workflow](.github/workflows/java-code-analysis.yml) [:book: how-to](#coffee-java-artifacts-pipeline) | 🐭 **Go**<br>[CoreDNS](analysis-results/coredns/latest/)<br>[:gear: workflow](.github/workflows/go-scip-code-analysis.yml) [:book: how-to](#go-via-scip) | ⚡ **Rust**<br>[Hyperfine](analysis-results/hyperfine/latest/)<br>[:gear: workflow](.github/workflows/rust-scip-code-analysis.yml) [:book: how-to](#rust-via-scip) |
| 🔵 **TypeScript**<br>[React Router](analysis-results/react-router/latest/)<br>[:gear: workflow](.github/workflows/typescript-code-analysis.yml) [:book: how-to](#rocket-typescript-code-pipeline) | 🔵 **TypeScript (SCIP)**<br>[React Router via SCIP](analysis-results/react-router-scip/latest/)<br>[:gear: workflow](.github/workflows/typescript-scip-code-analysis.yml) [:book: how-to](#typescript-via-scip) | 🐍 **Python**<br>[Requests](analysis-results/requests/latest/)<br>[:gear: workflow](.github/workflows/python-code-analysis.yml) [:book: how-to](#python-via-scip) |

<!-- TOC ignore:true -->
## Analysis Types

Explore different types of code analysis available. Click on any image to learn more. Find even more examples in the included [analysis results](#bar_chart-analysis-results) section.

| | | |
|---|---|---|
| [![External Dependencies](./analysis-results/AxonFramework/latest/external-dependencies/Java_Top_external_packages_by_packages_above_threshold.svg)](#external-dependencies-of-java-packages) | [![Node Embeddings](./analysis-results/AxonFramework/latest/node-embeddings/Package_Embeddings_FastRP_UMAP2D_Scatter.svg)](#communities-and-node-embeddings-of-java-packages) | [![Design Metrics](./analysis-results/AxonFramework/latest/internal-dependencies/Java_Package/Java_Package_IncludingSubpackages_MainSequence.svg)](#object-oriented-design-metrics-for-java-packages) |
| [![Path Finding](./analysis-results/AxonFramework/latest/internal-dependencies/Java_Artifact/Graph_Visualizations/JavaArtifactLongestPaths.svg)](#java-artifact-dependencies-including-longest-paths) | [![Visibility Metrics](./analysis-results/AxonFramework/latest/internal-dependencies/Java_Package/Java_Package_RelativeVisibility.svg)](#visibility-of-java-types) | [![Word Cloud](./analysis-results/AxonFramework/latest/internal-dependencies/CodeNamesWordcloud.svg)](#word-cloud-of-code-names) |

> [!NOTE]
> Since this repository is quite large, clone only the parts you need by, for example, limiting the history depth:
> ```bash
> git clone --depth 1 https://github.com/JohT/code-graph-analysis-examples.git
> ```

## Table of Contents
<!-- TOC -->

- [Table of Contents](#table-of-contents)
- [:rocket: TypeScript Code Pipeline](#rocket-typescript-code-pipeline)
- [:coffee: Java Artifacts Pipeline](#coffee-java-artifacts-pipeline)
- [:globe_with_meridians: SCIP Index Pipeline](#globe_with_meridians-scip-index-pipeline)
    - [Python via SCIP](#python-via-scip)
    - [TypeScript via SCIP](#typescript-via-scip)
    - [Rust via SCIP](#rust-via-scip)
    - [Go via SCIP](#go-via-scip)
    - [Other Languages](#other-languages)
- [:bookmark_tabs: CSV Report Reference](#bookmark_tabs-csv-report-reference)
- [:notebook: Jupyter Notebook Report Reference](#notebook-jupyter-notebook-report-reference)
- [:framed_picture: Image Reference](#framed_picture-image-reference)
- [:recycle: Update Analysis Workflow with Renovate](#recycle-update-analysis-workflow-with-renovate)
- [:page_facing_up: License](#page_facing_up-license)
- [:bar_chart: Analysis Results](#bar_chart-analysis-results)
    - [External Dependencies of Java Packages](#external-dependencies-of-java-packages)
    - [Java Artifact Dependencies including Longest Paths](#java-artifact-dependencies-including-longest-paths)
    - [All Pairs Shortest Paths of Java Packages per Artifact](#all-pairs-shortest-paths-of-java-packages-per-artifact)
    - [Resolvable Cyclic Dependency of Java Packages](#resolvable-cyclic-dependency-of-java-packages)
    - [Break Cyclic Dependencies of Java Packages powered by Minimum Feedback Arc Set](#break-cyclic-dependencies-of-java-packages-powered-by-minimum-feedback-arc-set)
    - [Object-Oriented Design Metrics for Java Packages](#object-oriented-design-metrics-for-java-packages)
    - [Effective Line Count of Java Methods](#effective-line-count-of-java-methods)
    - [Cyclomatic Complexity Distribution for Java Methods](#cyclomatic-complexity-distribution-for-java-methods)
    - [Visibility of Java Types](#visibility-of-java-types)
    - [Communities and Node Embeddings of Java Packages](#communities-and-node-embeddings-of-java-packages)
    - [Word Cloud of Code Names](#word-cloud-of-code-names)
    - [Number of distinct commit authors](#number-of-distinct-commit-authors)
    - [Main Authors with highest number of commits](#main-authors-with-highest-number-of-commits)
    - [Clustering coefficient vs. Page Rank](#clustering-coefficient-vs-page-rank)
    - [Java Types that are surprisingly central or popular](#java-types-that-are-surprisingly-central-or-popular)
    - [Largest Java Type Clusters](#largest-java-type-clusters)
    - [Java Type Anomalies](#java-type-anomalies)
    - [Java Archetypes Treemap](#java-archetypes-treemap)
    - [Java Type Top 1 Authority](#java-type-top-1-authority)
    - [Java Type Top 1 Bottleneck](#java-type-top-1-bottleneck)
    - [Java Type Top 1 Bridge](#java-type-top-1-bridge)
    - [Java Type Top 1 Hub](#java-type-top-1-hub)
    - [Java Type Top 1 Outlier](#java-type-top-1-outlier)

<!-- /TOC -->

## :rocket: TypeScript Code Pipeline

This example demonstrates how to analyze TypeScript code in a GitHub Actions workflow.

1. The first job, [prepare-code-to-analyze](https://github.com/JohT/code-graph-analysis-examples/blob/23143b34d8fc6e0ab7d80102d8de0b6e6a4ec98e/.github/workflows/typescript-code-analysis.yml#L40), in the workflow [typescript-code-analysis.yml](https://github.com/JohT/code-graph-analysis-examples/blob/23143b34d8fc6e0ab7d80102d8de0b6e6a4ec98e/.github/workflows/typescript-code-analysis.yml), shows how to extract TypeScript code from a repository and upload it for analysis.

2. The second job, [analyze-code-graph](https://github.com/JohT/code-graph-analysis-examples/blob/23143b34d8fc6e0ab7d80102d8de0b6e6a4ec98e/.github/workflows/typescript-code-analysis.yml#L89), calls the shared analysis workflow using the uploaded artifacts' names as parameters. Example:

  ```yaml
  name: Analyze Code Graph
  needs: [prepare-code-to-analyze]
  uses: JohT/code-graph-analysis-pipeline/.github/workflows/public-analyze-code-graph.yml
  with:
    analysis-name: ${{ needs.prepare-code-to-analyze.outputs.analysis-name }}
    sources-upload-name: ${{ needs.prepare-code-to-analyze.outputs.sources-upload-name }}
  ```

3. The third job, [commit-analysis-results](https://github.com/JohT/code-graph-analysis-examples/blob/23143b34d8fc6e0ab7d80102d8de0b6e6a4ec98e/.github/workflows/typescript-code-analysis.yml#L99), demonstrates how to download the analysis results and commit them back to the repository.

## :coffee: Java Artifacts Pipeline

Java artifacts are analyzed similarly to TypeScript code. The main difference is that Java artifacts are downloaded from a Maven repository instead of being part of the repository.

To include Git history in the analysis, check out the corresponding source repository and upload it as the source artifact, as in the TypeScript example. The Java source code isn't used in the analysis, so a bare Git clone is sufficient.

The first job, [prepare-code-to-analyze](https://github.com/JohT/code-graph-analysis-examples/blob/23143b34d8fc6e0ab7d80102d8de0b6e6a4ec98e/.github/workflows/java-code-analysis.yml#L40), in the workflow [java-code-analysis.yml](https://github.com/JohT/code-graph-analysis-examples/blob/23143b34d8fc6e0ab7d80102d8de0b6e6a4ec98e/.github/workflows/java-code-analysis.yml), shows how to prepare the Java artifacts and Git history for analysis.

The second and third jobs are the same as in the TypeScript example.

## :globe_with_meridians: SCIP Index Pipeline

[SCIP](https://github.com/scip-code/scip) (Semantic Code Intelligence Protocol) is a language-neutral intermediate representation that enables analysis of any language with a SCIP indexer.

**Key difference**: A **SCIP index must be generated before uploading**, because the analysis engine imports the protocol-neutral index rather than parsing language-specific source code directly.

### Python via SCIP

This example uses [scip-python](https://github.com/sourcegraph/scip-python) with the [psf/requests](https://github.com/psf/requests) library.

The workflow [python-code-analysis.yml](.github/workflows/python-code-analysis.yml) has three jobs:

1. **`generate-scip-index`**: 
   - Clones the repository and installs dependencies so external package symbols are resolved.
   - Generates a binary SCIP index with the language-specific indexer (e.g., `scip-python`).
   - Converts the binary to JSON and uploads it.

   Example:

   ```yaml
   - run: npx --yes "@sourcegraph/scip-python@0.6.8" index . --project-name=requests --output index.scip
   ```

2. **`analyze-code-graph`**: 
   - Calls the shared analysis workflow with the SCIP index artifact.
   - Passes `analysis-arguments: "--skip-jqassistant"` to bypass Java/TypeScript parsing.
   - Optionally includes Git history via `source-repository-history-only: 'true'`.

3. **`commit-analysis-results`**: Commits the results to `analysis-results/`.

### TypeScript via SCIP

TypeScript can also be indexed with [scip-typescript](https://github.com/sourcegraph/scip-typescript) instead of being scanned directly by jQAssistant. The workflow [typescript-scip-code-analysis.yml](.github/workflows/typescript-scip-code-analysis.yml) demonstrates this for [remix-run/react-router](https://github.com/remix-run/react-router) using pnpm workspaces. It adds an extra `add-analysis-info` job between the analysis and commit steps to inject an `analysis-info.txt` file into the results artifact before committing. The key difference from the [jQAssistant-based TypeScript analysis](#rocket-typescript-code-pipeline) is that jQAssistant scans TypeScript source code at analysis time, while the SCIP approach pre-generates a language-neutral index and skips jQAssistant entirely (`--skip-jqassistant`). Results are written to [analysis-results/react-router-scip/latest](./analysis-results/react-router-scip/latest).

### Rust via SCIP

Rust code is indexed with `rust-analyzer scip`, which ships as a standard [rustup](https://rustup.rs) component. The workflow [rust-scip-code-analysis.yml](.github/workflows/rust-scip-code-analysis.yml) demonstrates this for [sharkdp/hyperfine](https://github.com/sharkdp/hyperfine). It clones the repository, installs the stable Rust toolchain with the `rust-analyzer` component, runs `cargo fetch` to download dependencies, and then runs `rust-analyzer scip .` to generate the SCIP index. No third-party action or separate binary download is required. Results are written to [analysis-results/hyperfine/latest](./analysis-results/hyperfine/latest).

### Go via SCIP

Go code is indexed with [scip-go](https://github.com/scip-code/scip-go), installed via `go install`. The workflow [go-scip-code-analysis.yml](.github/workflows/go-scip-code-analysis.yml) demonstrates this for [coredns/coredns](https://github.com/coredns/coredns). It clones the repository, sets up Go using the project's `.go-version` file, downloads all Go modules with `go mod download`, and then runs `scip-go` to generate the SCIP index. Results are written to [analysis-results/coredns/latest](./analysis-results/coredns/latest).

### Other Languages

Any language with a SCIP indexer (Java, C++, and more) follows the same pattern—generate the index, upload it, and analysis proceeds identically.

## :bookmark_tabs: CSV Report Reference

[CSV_REPORTS.md](./analysis-results/CSV_REPORTS.md) lists all CSV Cypher query result reports inside the [analysis-results](./analysis-results) directory. It can be generated as described in [Generate CSV Report Reference](./COMMANDS.md#generate-csv-cypher-query-report-reference).

## :notebook: Jupyter Notebook Report Reference

[JUPYTER_REPORTS.md](./analysis-results/JUPYTER_REPORTS.md) lists all Jupyter Notebook reports inside the [analysis-results](./analysis-results) directory. It can be generated as described in [Generate Jupyter Notebook Report Reference](./COMMANDS.md#generate-jupyter-notebook-report-reference).

## :framed_picture: Image Reference

[IMAGES.md](./analysis-results/IMAGES.md) lists all PNG images inside the [analysis-results](./analysis-results) directory. It can be generated as described in [Generate Image Reference](./COMMANDS.md#generate-image-reference).

## :recycle: Update Analysis Workflow with Renovate

This repository uses [Renovate](https://docs.renovatebot.com) to automatically update the analysis workflow to the latest version. To enable this, add the following extension to your Renovate configuration:

```json
"extends": [
  "github>JohT/code-graph-analysis-pipeline//renovate-presets/code-graph-analysis-workflow-latest-digest.json5"
]
```

You can find the complete configuration in the [renovate.json](./renovate.json) file.

## :page_facing_up: License

This repository is licensed under the Apache License, Version 2.0. See [LICENSE](./LICENSE) for the full license text.

## :bar_chart: Analysis Results

Below are examples drawn from more than a hundred reports produced by the analysis. They illustrate results from analyzing [AxonFramework](https://github.com/AxonFramework/AxonFramework), a Java framework for evolutionary, message-driven microservices on the JVM. For the complete set of reports, see the [analysis-results](./analysis-results) directory.

### External Dependencies of Java Packages

<img src="./analysis-results/AxonFramework/latest/external-dependencies/Java_Top_external_packages_by_packages_above_threshold.svg" width="600" alt="External dependencies of Java packages">

### Java Artifact Dependencies including Longest Paths

<img src="./analysis-results/AxonFramework/latest/internal-dependencies/Java_Artifact/Graph_Visualizations/JavaArtifactLongestPaths.svg" width="600" alt="Longest path of Java artifacts">

### All Pairs Shortest Paths of Java Packages per Artifact

<img src="./analysis-results/AxonFramework/latest/internal-dependencies/Java_Package/Java_Package_AllPairsShortestPath_StackedBar_Log.svg" width="600" alt="All pairs shortest paths of Java packages per artifact">

### Resolvable Cyclic Dependency of Java Packages

<img src="./analysis-results/AxonFramework/latest/cyclic-dependencies/Java_Package/Graph_Visualizations/JavaPackageCyclicDependencies1.svg" width="600" alt="Resolvable cyclic dependencies of Java packages">

### Break Cyclic Dependencies of Java Packages powered by Minimum Feedback Arc Set

Shows how to resolve cyclic dependencies in a strongly connected component of Java packages using the Minimum Feedback Arc Set approach.

<img src="./analysis-results/AxonFramework/latest/cyclic-dependencies/Java_Package/Graph_Visualizations/Minimum_Feedback_Arc_Set_3_SCC_67.svg" width="600" alt="Break cyclic dependencies of Java packages powered by Minimum Feedback Arc Set">

### Object-Oriented Design Metrics for Java Packages

<img src="./analysis-results/AxonFramework/latest/internal-dependencies/Java_Package/Java_Package_IncludingSubpackages_MainSequence.svg" width="600" alt="Object-oriented design metrics for Java packages">

### Effective Line Count of Java Methods

<img src="./analysis-results/AxonFramework/latest/java/MethodMetrics_LineCountDistribution_Histogram.svg" width="600" alt="Effective line count of Java methods">

### Cyclomatic Complexity Distribution for Java Methods

<img src="./analysis-results/AxonFramework/latest/java/MethodMetrics_CyclomaticComplexityDistribution_Normalized.svg" width="600" alt="Cyclomatic complexity distribution for Java methods">

### Visibility of Java Types

<img src="./analysis-results/AxonFramework/latest/internal-dependencies/Java_Package/Java_Package_RelativeVisibility.svg" width="600" alt="Visibility of Java types">

### Communities and Node Embeddings of Java Packages

<img src="./analysis-results/AxonFramework/latest/node-embeddings/Package_Embeddings_FastRP_UMAP2D_Scatter.svg" width="600" alt="Communities and node embeddings of Java packages">

### Word Cloud of Code Names

<img src="./analysis-results/AxonFramework/latest/internal-dependencies/CodeNamesWordcloud.svg" width="600" alt="Word cloud of code names">

### Number of distinct commit authors

<img src="./analysis-results/AxonFramework/latest/git-history/NumberOfDistinctCommitAuthors.svg" width="600" alt="Number of distinct commit authors">

### Main Authors with highest number of commits

<img src="./analysis-results/AxonFramework/latest/git-history/MainAuthorsWithHighestNumberOfCommits.svg" width="600" alt="Main authors with highest number of commits">

### Clustering coefficient vs. Page Rank

The scatter plot below compares the importance of Java types to the density of their connections. The Y axis shows the [PageRank](https://en.wikipedia.org/wiki/PageRank) score (higher values indicate more important and frequently used types). The X axis shows the [clustering coefficient](https://en.wikipedia.org/wiki/Clustering_coefficient) (higher values indicate more densely connected neighborhoods). Important bridge or hub types appear toward the top-left; highly influential nodes in dense communities appear toward the top-right.

<img src="./analysis-results/AxonFramework/latest/anomaly-detection/Java_Type/ClusteringCoefficient_versus_PageRank.svg" width="600" alt="Clustering Coefficient vs. PageRank">

### Java Types that are surprisingly central or popular

<img src="./analysis-results/AxonFramework/latest/anomaly-detection/Java_Type/ClusterNoise_highly_central_and_popular.svg" width="600" alt="Surprisingly central or popular Java Types">

### Largest Java Type Clusters

<img src="./analysis-results/AxonFramework/latest/anomaly-detection/Java_Type/Clusters_largest_size.svg" width="600" alt="Largest Java Type Clusters">

### Java Type Anomalies

Based on a fully fledged anomaly detection model combining multiple graph-based features (centrality, clustering, node embeddings), the following visualization highlights various types of anomalous Java types in the codebase in contrast to some "very normal" types.

<img src="./analysis-results/AxonFramework/latest/anomaly-detection/Java_Type/Anomalies.svg" width="600" alt="Java Type Anomalies">

The following treemap shows the distribution of anomaly scores across the codebase:

<img src="./analysis-results/AxonFramework/latest/anomaly-detection/JavaTreemap1AverageAnomalyScorePerDirectory.svg" width="600" alt="Java Type Anomalies Treemap">

The full Markdown report describing all detected anomalies readable for humans and large language models can be found here: [Anomaly Detection Report](./analysis-results/AxonFramework/latest/anomaly-detection/anomaly_detection_report.md).

### Java Archetypes Treemap

The following treemap visualizes the distribution of Java archetypes (Authority, Bottleneck, Bridge, Hub, Outlier)  across different directories in the codebase. Each rectangle represents a directory. The color coding indicates the type and the strength of archetype, allowing for quick identification of architectural patterns and potential areas of concern within the project's structure.

<img src="./analysis-results/AxonFramework/latest/archetypes/JavaTreemap1ArchetypesOverviewPerDirectory.svg" width="600" alt="Java Archetypes Treemap">

### Java Type Top 1 Authority

An "Authority" is a code unit many important parts depend on: it has high global importance (PageRank) but low local support (ArticleRank). A large PageRank − ArticleRank gap flags widely used utilities or entry points that are central but not well supported locally.

<img src="./analysis-results/AxonFramework/latest/archetypes/Java_Type/GraphVisualizations/TopAuthority1.svg" width="600" alt="Top 1 Java Type Authority Graph Visualization">

### Java Type Top 1 Bottleneck

A "Bottleneck" is a code unit with exceptionally high Betweenness centrality — it lies on many shortest paths between other nodes, so it mediates a large fraction of dependency flows and is a potential single point of failure or architectural hotspot. This potentially indicates an unintended dependency concentration: if removed, communication between modules breaks.

<img src="./analysis-results/AxonFramework/latest/archetypes/Java_Type/GraphVisualizations/TopBottleneck1.svg" width="600" alt="Top 1 Java Type Bottleneck Graph Visualization">

### Java Type Top 1 Bridge

A "Bridge" is a code unit that connects different parts of the codebase. It is detected as an anomaly with a high contribution of node embedding features, which encode the structural position in the graph. It shows code that might integrate various layers or boundaries (e.g., API facades) or violates architecture (tangled dependencies).

<img src="./analysis-results/AxonFramework/latest/anomaly-detection/Java_Type/GraphVisualizations/TopBridge1.svg" width="600" alt="Top 1 Java Type Bridge Graph Visualization">

### Java Type Top 1 Hub

A "Hub" is a code unit with a high out-degree (many dependencies) but low clustering coefficient (its neighbors are not well connected). Hubs are central dependencies that many other parts rely on, making them potential fragile hotspots in the architecture. The low clustering coefficient indicates that these hubs may not be well integrated into the surrounding code, increasing the risk of failure if the hub encounters issues.

<img src="./analysis-results/AxonFramework/latest/archetypes/Java_Type/GraphVisualizations/TopHub1.svg" width="600" alt="Top 1 Java Type Hub Graph Visualization">

### Java Type Top 1 Outlier

A "Outlier" is a code unit that significantly deviates from typical patterns in the codebase. It has a low clustering probability and a high distance to the nearest cluster centroid in the node embedding space. This indicates that the outlier has a unique structural position in the dependency graph, potentially representing specialized functionality or an architectural anomaly.

<img src="./analysis-results/AxonFramework/latest/anomaly-detection/Java_Package/GraphVisualizations/TopOutlier1.svg" width="600" alt="Top 1 Java Type Outlier Graph Visualization">
