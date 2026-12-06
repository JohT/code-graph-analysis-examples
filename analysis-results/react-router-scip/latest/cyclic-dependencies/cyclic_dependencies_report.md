---
title: "Cyclic Dependencies Report"
generated: "2026-12-06"
model_version: "v6.0.4"
dataset: "react-router-scip-8.5.3"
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
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | false | 0.9722222222222222 | 213 | 3 | ["derive->createStaticHandler","server.ts->createStaticHandler","derive->InstrumentRequestHandlerFunction","server.ts->InstrumentRequestHandlerFunction","encodeViaTurboStream->ErrorResponseImpl","single-fetch.ts->ErrorResponseImpl","server.ts->ErrorResponseImpl","matchServerRoutes->StaticHandler#match()","createStaticHandlerDataRoutes->replace"] | ["instrumentHandler->RequestHandler","instrumentation.ts->RequestHandler","instrumentation.ts->server.ts"] |
| react-router-8.5.3 | packages/react-router | react-router-8.5.3 | packages/react-router/lib/rsc | true | 0.9523809523809523 | 41 | 1 | ["index.ts->LoadServerActionFunction","index-react-server.ts->LoadServerActionFunction","index.ts->RSCRouteManifest","index-react-server.ts->RSCRouteManifest","index-react-server.ts->redirectDocument","index-react-server.ts->Await","index.ts->matchRSCServerRequest","index-react-server.ts->matchRSCServerRequest","index.ts->RSCManifestPayload"] | ["server.rsc.ts->index-react-server-client.ts"] |
| react-router-8.5.3 | packages/react-router-dev/vite | react-router-8.5.3 | packages/react-router-dev | true | 0.9523809523809523 | 82 | 2 | ["reactRouterVitePlugin->typeLiteral0:index","getRouteMetadata->typeLiteral0:index","validateSsrFalsePrerenderExports->typeLiteral0:id","reactRouterVitePlugin->typeLiteral0:id","getRouteMetadata->typeLiteral0:id","validateSsrFalsePrerenderExports->typeLiteral0:parentId","reactRouterVitePlugin->typeLiteral0:parentId","getRouteMetadata->typeLiteral0:parentId","getVite->invariant"] | ["vite.ts->reactRouterVitePlugin","vite.ts->plugin.ts"] |
| react-router-8.5.3 | packages/react-router-dev/vite | react-router-8.5.3 | packages/react-router-dev/config | false | 0.898876404494382 | 169 | 9 | ["getBuildManifest->configRouteToBranchRoute","plugin.ts->configRouteToBranchRoute","getRoutesByServerBundleId->typeLiteral15:routes","getBuildManifest->typeLiteral15:routes","reactRouterVitePlugin->Readonly:typeLiteral62:subResourceIntegrity","reactRouterVitePlugin->Readonly:typeLiteral62:buildEnd","getRoutesByServerBundleId->BuildManifest","getBuildManifest->BuildManifest","ReactRouterPluginContext->BuildManifest"] | ["resolveConfig->Context","resolveConfig->vite-runner.ts","createConfigLoader->vite-runner.ts","config.ts->vite-runner.ts","createConfigLoader->createContext","createConfigLoader->typeLiteral0:devServer","resolveConfig->typeLiteral0:runner","createConfigLoader->typeLiteral0:runner","createConfigLoader->typeLiteral0:environment"] |
| react-router-8.5.3 | packages/react-router/lib | react-router-8.5.3 | packages/react-router/lib/router | true | 0.8148148148148148 | 49 | 5 | ["decodeRouteErrorResponseDigest->ErrorResponseImpl","errors.ts->ErrorResponseImpl","NavigateOptions->RelativeRoutingType","context.ts->RelativeRoutingType","context.ts->TrackedPromise","RouteContextObject->RouteMatch","context.ts->RouteMatch","href->encodePathParam","href.ts->encodePathParam"] | ["getNavigatorCurrentUrl->createHref","navigation.ts->context.ts","getNavigatorCurrentUrl->createURL","getNavigatorCurrentUrl->Navigator","navigation.ts->Navigator"] |
| react-router-8.5.3 | packages/react-router | react-router-8.5.3 | packages/react-router/lib/types | true | 0.7142857142857143 | 6 | 1 | ["index.ts->Register","index.ts->unstable_SerializesTo","index.ts->register.ts","index.ts->serializes-to.ts","index.ts->future.ts","index.ts->Future"] | ["internal.ts->index.ts"] |
| react-router-8.5.3 | playground/rsc-vite/src/routes/home | react-router-8.5.3 | playground/rsc-vite/src | true | 0.7142857142857143 | 6 | 1 | ["home.tsx->counter.tsx","home.client.tsx->counter.tsx","HomeRoute->Counter","home.tsx->Counter","Home->Counter","home.client.tsx->Counter"] | ["routes.ts->home.tsx"] |
| react-router-8.5.3 | playground/rsc-vite/src/routes/root | react-router-8.5.3 | playground/rsc-vite/src | true | 0.7142857142857143 | 6 | 1 | ["root.tsx->counter.tsx","root.client.tsx->counter.tsx","loader->Counter","root.tsx->Counter","Layout->Counter","root.client.tsx->Counter"] | ["routes.ts->root.tsx"] |
| react-router-8.5.3 | packages/react-router-dev/cli | react-router-8.5.3 | packages/react-router-dev/config | false | 0.6666666666666666 | 15 | 3 | ["commands.ts->format.ts","generateEntry->Readonly:typeLiteral62:future","generateEntry->Readonly:typeLiteral62:appDirectory","generateEntry->hasNodeDependency","commands.ts->hasNodeDependency","routes->loadConfig","generateEntry->loadConfig","commands.ts->loadConfig","generateEntry->unstable_enableNodeReadableStream"] | ["config.ts->detectPackageManager.ts","resolveEntryFiles->detectPackageManager","config.ts->detectPackageManager"] |
| react-router-8.5.3 | packages/react-router/lib/types | react-router-8.5.3 | packages/react-router/lib/router | false | 0.6 | 20 | 5 | ["route-module-annotations.ts->links.ts","route-data.ts->RouterContextProvider","ClientDataFunctionArgs->RouterContextProvider","ServerDataFunctionArgs->RouterContextProvider","route-module-annotations.ts->Location","CreateMetaArgs->Location","CreateClientMiddlewareFunction->DataStrategyResult","route-module-annotations.ts->DataStrategyResult","route-module-annotations.ts->history.ts"] | ["utils.ts->utils.ts","_tests->Expect","utils.ts->Expect","_tests->Equal","utils.ts->Equal"] |

[Full data](./SCIP_Semantic_Index_Module/Cyclic_Dependencies_for_SCIP_Module.csv)

### 4.2 SCIP Module Cyclic Dependencies (Breakdown)

Individual SCIP module dependency pairs per cycle group.

| projectName | moduleName | dependentProjectName | dependentModuleName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | RequestHandler<-instrumentHandler | false | 0.9722222222222222 | 213 | 3 |
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | RequestHandler<-instrumentation.ts | false | 0.9722222222222222 | 213 | 3 |
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | server.ts<-instrumentation.ts | false | 0.9722222222222222 | 213 | 3 |
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | derive->createStaticHandler | false | 0.9722222222222222 | 213 | 3 |
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | server.ts->createStaticHandler | false | 0.9722222222222222 | 213 | 3 |
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | derive->InstrumentRequestHandlerFunction | false | 0.9722222222222222 | 213 | 3 |
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | server.ts->InstrumentRequestHandlerFunction | false | 0.9722222222222222 | 213 | 3 |
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | encodeViaTurboStream->ErrorResponseImpl | false | 0.9722222222222222 | 213 | 3 |
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | single-fetch.ts->ErrorResponseImpl | false | 0.9722222222222222 | 213 | 3 |
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | server.ts->ErrorResponseImpl | false | 0.9722222222222222 | 213 | 3 |

[Full data](./SCIP_Semantic_Index_Module/Cyclic_Dependencies_Breakdown_for_SCIP_Module.csv)

### 4.3 SCIP Module Cyclic Dependencies (Backward Only)

Backward SCIP module dependencies — highest-value cycle breakers.

| projectName | moduleName | dependentProjectName | dependentModuleName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | RequestHandler<-instrumentHandler | false | 0.9722222222222222 | 213 | 3 |
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | RequestHandler<-instrumentation.ts | false | 0.9722222222222222 | 213 | 3 |
| react-router-8.5.3 | packages/react-router/lib/server-runtime | react-router-8.5.3 | packages/react-router/lib/router | server.ts<-instrumentation.ts | false | 0.9722222222222222 | 213 | 3 |
| react-router-8.5.3 | packages/react-router | react-router-8.5.3 | packages/react-router/lib/rsc | index-react-server-client.ts<-server.rsc.ts | true | 0.9523809523809523 | 41 | 1 |
| react-router-8.5.3 | packages/react-router-dev/vite | react-router-8.5.3 | packages/react-router-dev | reactRouterVitePlugin<-vite.ts | true | 0.9523809523809523 | 82 | 2 |
| react-router-8.5.3 | packages/react-router-dev/vite | react-router-8.5.3 | packages/react-router-dev | plugin.ts<-vite.ts | true | 0.9523809523809523 | 82 | 2 |
| react-router-8.5.3 | packages/react-router-dev/vite | react-router-8.5.3 | packages/react-router-dev/config | Context<-resolveConfig | false | 0.898876404494382 | 169 | 9 |
| react-router-8.5.3 | packages/react-router-dev/vite | react-router-8.5.3 | packages/react-router-dev/config | vite-runner.ts<-resolveConfig | false | 0.898876404494382 | 169 | 9 |
| react-router-8.5.3 | packages/react-router-dev/vite | react-router-8.5.3 | packages/react-router-dev/config | vite-runner.ts<-createConfigLoader | false | 0.898876404494382 | 169 | 9 |
| react-router-8.5.3 | packages/react-router-dev/vite | react-router-8.5.3 | packages/react-router-dev/config | vite-runner.ts<-config.ts | false | 0.898876404494382 | 169 | 9 |

[Full data](./SCIP_Semantic_Index_Module/Cyclic_Dependencies_Breakdown_Backward_Only_for_SCIP_Module.csv)

### 4.4 SCIP Module Cyclic Dependencies (Graph Visualizations)

Top SCIP module cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by module. [Source GraphViz files](./graphviz/) available for editing.

#### Graph Visualizations

##### Cycle 1: `packages/react-router/lib/server-runtime` ↔ `packages/react-router/lib/router`

![Cycle 1](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleCyclicDependencies1.svg)

##### Cycle 2: `packages/react-router` ↔ `packages/react-router/lib/rsc`

![Cycle 2](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleCyclicDependencies2.svg)

##### Cycle 3: `packages/react-router-dev/vite` ↔ `packages/react-router-dev`

![Cycle 3](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleCyclicDependencies3.svg)

##### Cycle 4: `packages/react-router-dev/vite` ↔ `packages/react-router-dev/config`

![Cycle 4](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleCyclicDependencies4.svg)

##### Cycle 5: `packages/react-router/lib` ↔ `packages/react-router/lib/router`

![Cycle 5](./SCIP_Semantic_Index_Module/Graph_Visualizations/ScipModuleCyclicDependencies5.svg)


### 4.5 SCIP Module Minimum Feedback Arc Set (MFAS) Analysis

Identify minimal edge set whose removal breaks all cycles. Blue = DAG edges (keep). Red = feedback arcs (remove candidates).

#### Minimum Feedback Arc Set Analysis

Identify edge removals (feedback arc set) to break cycles with minimal edge count.

##### Top 5 Strongly Connected Components

| Component | Size | Classification | Total Edges | Feedback Arcs | Pattern |
|-----------|------|-----------------|-------------|---------------|----------|
| Cycle group react-router-dev | 7 | Intermediate | 23 | 7 | Hub Module |
| Cycle group router | 11 | Complex | 38 | 11 | Hub Module |
| Cycle group src | 4 | Intermediate | 6 | 3 | Hub Module |

##### Adjacency Matrix Heatmaps

![Minimum_Feedback_Arc_Set_Heatmap_1_SCC_14.svg](./SCIP_Semantic_Index_Module/Graph_Visualizations/Minimum_Feedback_Arc_Set_Heatmap_1_SCC_14.svg)

![Minimum_Feedback_Arc_Set_Heatmap_2_SCC_11.svg](./SCIP_Semantic_Index_Module/Graph_Visualizations/Minimum_Feedback_Arc_Set_Heatmap_2_SCC_11.svg)

![Minimum_Feedback_Arc_Set_Heatmap_3_SCC_24.svg](./SCIP_Semantic_Index_Module/Graph_Visualizations/Minimum_Feedback_Arc_Set_Heatmap_3_SCC_24.svg)

##### Component Graphs

![Minimum_Feedback_Arc_Set_1_SCC_14](./SCIP_Semantic_Index_Module/Graph_Visualizations/Minimum_Feedback_Arc_Set_1_SCC_14.svg)
[source](./graphviz/Minimum_Feedback_Arc_Set_1_SCC_14.gv)

![Minimum_Feedback_Arc_Set_2_SCC_11](./SCIP_Semantic_Index_Module/Graph_Visualizations/Minimum_Feedback_Arc_Set_2_SCC_11.svg)
[source](./graphviz/Minimum_Feedback_Arc_Set_2_SCC_11.gv)

![Minimum_Feedback_Arc_Set_3_SCC_24](./SCIP_Semantic_Index_Module/Graph_Visualizations/Minimum_Feedback_Arc_Set_3_SCC_24.svg)
[source](./graphviz/Minimum_Feedback_Arc_Set_3_SCC_24.gv)


### 4.6 SCIP Directory Cyclic Dependencies (Overview)

SCIP Semantic Index directory cycles — cyclic dependencies between directories and their contained files. Sorted by `forwardToBackwardBalance` descending (easiest fixes first).

| directoryName | dependentDirectoryName | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward | someForwardDependencies | backwardDependencies |
| --- | --- | --- | --- | --- | --- | --- | --- |
| packages/react-router/lib/server-runtime | packages/react-router/lib/router | false | 0.8947368421052632 | 18 | 1 | ["build.ts->instrumentation.ts","build.ts->utils.ts","data.ts->router.ts","data.ts->utils.ts","errors.ts->utils.ts","errors.ts->router.ts","headers.ts->router.ts","headers.ts->utils.ts","routeMatching.ts->utils.ts"] | ["server.ts<-instrumentation.ts"] |
| packages/react-router-dev/vite | packages/react-router-dev/config | false | 0.8 | 9 | 1 | ["optimize-deps-entries.ts->config.ts","plugin.ts->routes.ts","plugin.ts->config.ts","resolve-relative-route-file-path.ts->routes.ts","resolve-relative-route-file-path.ts->config.ts","ssr-externals.ts->is-react-router-repo.ts","styles.ts->routes.ts","styles.ts->config.ts","vite.ts->is-react-router-repo.ts"] | ["vite-runner.ts<-config.ts"] |
| packages/react-router/lib | packages/react-router/lib/router | true | 0.7142857142857143 | 6 | 1 | ["context.ts->router.ts","context.ts->utils.ts","context.ts->history.ts","errors.ts->router.ts","errors.ts->utils.ts","href.ts->utils.ts"] | ["context.ts<-navigation.ts"] |
| packages/react-router/lib/types | packages/react-router/lib/router | false | 0.6 | 4 | 1 | ["route-data.ts->utils.ts","route-module-annotations.ts->links.ts","route-module-annotations.ts->utils.ts","route-module-annotations.ts->history.ts"] | ["utils.ts<-utils.ts"] |
| packages/react-router-dev/vite | packages/react-router-dev | true | 0.6666666666666666 | 5 | 1 | ["node-adapter.ts->invariant.ts","plugin.ts->invariant.ts","plugin.ts->manifest.ts","route-chunks.ts->invariant.ts","vite.ts->invariant.ts"] | ["plugin.ts<-vite.ts"] |
| packages/react-router | packages/react-router/lib/rsc | true | 0.5 | 3 | 1 | ["dom-export.ts->server.rsc.ts","index-react-server.ts->server.rsc.ts","index.ts->server.rsc.ts"] | ["index-react-server-client.ts<-server.rsc.ts"] |
| packages/react-router | packages/react-router/lib/types | true | 0.5 | 3 | 1 | ["index.ts->serializes-to.ts","index.ts->future.ts","index.ts->register.ts"] | ["index.ts<-internal.ts"] |
| packages/react-router-dev/cli | packages/react-router-dev/config | false | 0.3333333333333333 | 2 | 1 | ["commands.ts->config.ts","commands.ts->format.ts"] | ["detectPackageManager.ts<-config.ts"] |
| packages/react-router/lib/types | packages/react-router/lib/dom/ssr | false | 0.3333333333333333 | 2 | 1 | ["route-data.ts->routeModules.ts","route-module-annotations.ts->routeModules.ts"] | ["route-data.ts<-routeModules.ts"] |
| packages/react-router-dev | packages/react-router-dev/config | true | 0.3333333333333333 | 2 | 1 | ["config.ts->config.ts","routes.ts->routes.ts"] | ["invariant.ts<-routes.ts"] |

[Full data](./SCIP_Semantic_Index_Directory/Cyclic_Dependencies_for_SCIP_Directory.csv)

### 4.7 SCIP Directory Cyclic Dependencies (Breakdown)

Individual SCIP directory dependency pairs per cycle group: concrete files involved.

| directoryName | dependentDirectoryName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- |
| packages/react-router/lib/server-runtime | packages/react-router/lib/router | server.ts<-instrumentation.ts | false | 0.8947368421052632 | 18 | 1 |
| packages/react-router/lib/server-runtime | packages/react-router/lib/router | build.ts->instrumentation.ts | false | 0.8947368421052632 | 18 | 1 |
| packages/react-router/lib/server-runtime | packages/react-router/lib/router | build.ts->utils.ts | false | 0.8947368421052632 | 18 | 1 |
| packages/react-router/lib/server-runtime | packages/react-router/lib/router | data.ts->router.ts | false | 0.8947368421052632 | 18 | 1 |
| packages/react-router/lib/server-runtime | packages/react-router/lib/router | data.ts->utils.ts | false | 0.8947368421052632 | 18 | 1 |
| packages/react-router/lib/server-runtime | packages/react-router/lib/router | errors.ts->utils.ts | false | 0.8947368421052632 | 18 | 1 |
| packages/react-router/lib/server-runtime | packages/react-router/lib/router | errors.ts->router.ts | false | 0.8947368421052632 | 18 | 1 |
| packages/react-router/lib/server-runtime | packages/react-router/lib/router | headers.ts->router.ts | false | 0.8947368421052632 | 18 | 1 |
| packages/react-router/lib/server-runtime | packages/react-router/lib/router | headers.ts->utils.ts | false | 0.8947368421052632 | 18 | 1 |
| packages/react-router/lib/server-runtime | packages/react-router/lib/router | routeMatching.ts->utils.ts | false | 0.8947368421052632 | 18 | 1 |

[Full data](./SCIP_Semantic_Index_Directory/Cyclic_Dependencies_Breakdown_for_SCIP_Directory.csv)

### 4.8 SCIP Directory Cyclic Dependencies (Backward Only)

Backward SCIP directory dependencies — highest-value cycle breakers. Removal targets to untangle directory-level cycles.

| directoryName | dependentDirectoryName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- |
| packages/react-router/lib/server-runtime | packages/react-router/lib/router | server.ts<-instrumentation.ts | false | 0.8947368421052632 | 18 | 1 |
| packages/react-router-dev/vite | packages/react-router-dev/config | vite-runner.ts<-config.ts | false | 0.8 | 9 | 1 |
| packages/react-router/lib | packages/react-router/lib/router | context.ts<-navigation.ts | true | 0.7142857142857143 | 6 | 1 |
| packages/react-router/lib/types | packages/react-router/lib/router | utils.ts<-utils.ts | false | 0.6 | 4 | 1 |
| packages/react-router-dev/vite | packages/react-router-dev | plugin.ts<-vite.ts | true | 0.6666666666666666 | 5 | 1 |
| packages/react-router | packages/react-router/lib/rsc | index-react-server-client.ts<-server.rsc.ts | true | 0.5 | 3 | 1 |
| packages/react-router | packages/react-router/lib/types | index.ts<-internal.ts | true | 0.5 | 3 | 1 |
| packages/react-router-dev/cli | packages/react-router-dev/config | detectPackageManager.ts<-config.ts | false | 0.3333333333333333 | 2 | 1 |
| packages/react-router/lib/types | packages/react-router/lib/dom/ssr | route-data.ts<-routeModules.ts | false | 0.3333333333333333 | 2 | 1 |
| packages/react-router-dev | packages/react-router-dev/config | invariant.ts<-routes.ts | true | 0.3333333333333333 | 2 | 1 |

[Full data](./SCIP_Semantic_Index_Directory/Cyclic_Dependencies_Breakdown_Backward_Only_for_SCIP_Directory.csv)

### 4.9 SCIP Directory Cyclic Dependencies (Graph Visualizations)

Top SCIP directory cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by directory.

#### Graph Visualizations

##### Cycle 1: `packages/react-router/lib/server-runtime` ↔ `packages/react-router/lib/router`

![Cycle 1](./SCIP_Semantic_Index_Directory/Graph_Visualizations/ScipDirectoryCyclicDependencies1.svg)

##### Cycle 2: `packages/react-router-dev/vite` ↔ `packages/react-router-dev/config`

![Cycle 2](./SCIP_Semantic_Index_Directory/Graph_Visualizations/ScipDirectoryCyclicDependencies2.svg)

##### Cycle 3: `packages/react-router/lib` ↔ `packages/react-router/lib/router`

![Cycle 3](./SCIP_Semantic_Index_Directory/Graph_Visualizations/ScipDirectoryCyclicDependencies3.svg)

##### Cycle 4: `packages/react-router/lib/types` ↔ `packages/react-router/lib/router`

![Cycle 4](./SCIP_Semantic_Index_Directory/Graph_Visualizations/ScipDirectoryCyclicDependencies4.svg)

##### Cycle 5: `packages/react-router-dev/vite` ↔ `packages/react-router-dev`

![Cycle 5](./SCIP_Semantic_Index_Directory/Graph_Visualizations/ScipDirectoryCyclicDependencies5.svg)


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
