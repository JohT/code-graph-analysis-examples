---
title: "Cyclic Dependencies Report"
generated: "2026-12-05"
model_version: "v6.0.2"
dataset: "react-router-8.5.3"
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

| projectFileName | moduleName | dependentProjectFileName | dependentModulePathName | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward | forwardDependencyExamples | backwardDependencyExamples |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | false | 0.7560975609756098 | 36 | 5 | ["matchRSCServerRequest->isRouteErrorResponse","createStaticHandler->isRouteErrorResponse","MiddlewareFunction->MaybePromise","matchRoutes->matchRoutesImpl","createStaticHandler->createDataFunctionUrl","MiddlewareFunction->MiddlewareNextFunction","redirectDocument->redirectDocument","createStaticHandler->SuccessResult","replace->replace"] | ["MiddlewareFunction<-RouteObject","RouterContext<-RouterContextProvider","MiddlewareFunction<-BaseRouteObject","RouterContext<-createContext","MiddlewareNextFunction<-MiddlewareFunction"] |
| react-router | ./lib/server-runtime/routes.ts | react-router | ./index.ts | false | 0.75 | 7 | 1 | ["createStaticHandlerDataRoutes->redirect","createStaticHandlerDataRoutes->decodeViaTurboStream","createStaticHandlerDataRoutes->DataRouteObject","createStaticHandlerDataRoutes->MiddlewareFunction","createStaticHandlerDataRoutes->replace","createStaticHandlerDataRoutes->redirectDocument","createStaticHandlerDataRoutes->SingleFetchRedirectSymbol"] | ["ServerRouteManifest<-ServerBuild"] |
| react-router | ./lib/dom/ssr/route-discovery.ts | react-router | ./lib/dom/ssr/entry.ts | false | 0.6 | 4 | 1 | ["useRouteDiscovery->FutureConfig","useRouteDiscovery->FrameworkContextObject","useRouteDiscovery->AssetsManifest","RouteDiscoveryRuntime->AssetsManifest"] | ["RouteDiscoveryRuntime<-FrameworkContextObject"] |
| react-router | ./lib/server-runtime/sessions.ts | react-router | ./index-react-server.ts | false | 0.6 | 12 | 3 | ["createSessionStorage->SessionStorage","SessionStorage->Session","createSession->Session","CreateSessionFunction->Session","SessionIdStorageStrategy->Cookie","createSessionStorage->Cookie","warnOnceAboutSigningSessionCookie->Cookie","isSession->IsSessionFunction","createSessionStorage->createCookie"] | ["warnOnceAboutSigningSessionCookie<-createCookieSessionStorage","createSession<-createCookieSessionStorage","createSessionStorage<-createMemorySessionStorage"] |
| react-router | ./lib/server-runtime/sessions.ts | react-router | ./index.ts | false | 0.6 | 12 | 3 | ["SessionIdStorageStrategy->CookieSignatureOptions","SessionStorage->Session","createSession->Session","CreateSessionFunction->Session","createSessionStorage->SessionIdStorageStrategy","SessionIdStorageStrategy->Cookie","createSessionStorage->Cookie","warnOnceAboutSigningSessionCookie->Cookie","isSession->IsSessionFunction"] | ["createSessionStorage<-createMemorySessionStorage","warnOnceAboutSigningSessionCookie<-createCookieSessionStorage","createSession<-createCookieSessionStorage"] |
| react-router | ./index.ts | react-router | ./lib/router/navigation.ts | false | 0.5 | 3 | 1 | ["generatePath->validateDocumentNavigationTarget","redirect->validateDocumentNavigationTarget","createRouter->validateNavigationTarget"] | ["Navigator<-getNavigatorCurrentUrl"] |
| react-router-dev | ./vite/plugin.ts | react-router-dev | ./vite/styles.ts | false | 0.5 | 3 | 1 | ["reactRouterVitePlugin->getCssStringFromViteDevModuleCode","reactRouterVitePlugin->isCssModulesFile","reactRouterVitePlugin->getStylesForPathname"] | ["LoadCssContents<-getStylesForPathname"] |
| react-router | ./index.ts | react-router | ./lib/router/history.ts | false | 0.475 | 59 | 21 | ["generatePath->Path","resolvePath->Path","Router->Path","Location->Path","createRouter->Path","StaticHandler->Path","createMemoryHistory->MemoryHistoryOptions","createStaticHandler->createLocation","createRouter->createLocation"] | ["InitialEntry<-MemoryHistoryOptions","Path<-createLocation","parsePath<-createLocation","To<-createLocation","Location<-createLocation","createPath<-createBrowserHistory","Path<-History","To<-History","Action<-History"] |
| react-router | ./lib/rsc/server.rsc.ts | react-router | ./index.ts | false | 0.46938775510204084 | 36 | 13 | ["RSCActionPayload->RSCRenderPayload","RSCPayload->RSCRenderPayload","RSCRouteManifest->MetaFunction","matchRSCServerRequest->RouterContextProvider","redirect->redirect","RSCRouteManifest->LinksFunction","RSCRouteManifest->ShouldRevalidateFunction","RSCMatch->RSCPayload","RSCPayload->RSCManifestPayload"] | ["getRequest<-unstable_getRequest","RSCRouteMatch<-RSCRenderPayload","RouteDiscovery<-RSCRenderPayload","RSCRouteManifest<-RSCRenderPayload","matchRSCServerRequest<-unstable_matchRSCServerRequest","RSCRenderPayload<-RSCPayload","RSCManifestPayload<-RSCPayload","RSCActionPayload<-RSCPayload","RSCRedirectPayload<-RSCPayload"] |
| react-router | ./lib/router/router.ts | react-router | ./lib/router/instrumentation.ts | false | 0.45454545454545453 | 8 | 3 | ["createRouter->InstrumentRouterFunction","createRouter->instrumentClientSideRouter","createRouter->consumeInstrumentationClientResultMetaReceiver","createStaticHandler->getRouteInstrumentationUpdates","createRouter->getRouteInstrumentationUpdates","RouterInit->ClientInstrumentation","createStaticHandler->InstrumentRouteFunction","createRouter->InstrumentRouteFunction"] | ["Router<-instrumentClientSideRouter","Router<-setInstrumentationClientResultMetaReceiver","Router<-consumeInstrumentationClientResultMetaReceiver"] |

[Full data](./Typescript_Module/Cyclic_Dependencies_for_Typescript.csv)

### 3.2 TypeScript Module Cyclic Dependencies (Breakdown)

Individual TypeScript module dependency pairs per cycle group.

| projectFileName | moduleName | dependentProjectFileName | dependentModulePathName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | MiddlewareFunction<-RouteObject | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | RouterContext<-RouterContextProvider | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | MiddlewareFunction<-BaseRouteObject | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | RouterContext<-createContext | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | MiddlewareNextFunction<-MiddlewareFunction | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | matchRSCServerRequest->isRouteErrorResponse | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | createStaticHandler->isRouteErrorResponse | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | MiddlewareFunction->MaybePromise | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | matchRoutes->matchRoutesImpl | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | createStaticHandler->createDataFunctionUrl | false | 0.7560975609756098 | 36 | 5 |

[Full data](./Typescript_Module/Cyclic_Dependencies_Breakdown_for_Typescript.csv)

### 3.3 TypeScript Module Cyclic Dependencies (Backward Only)

Backward TypeScript dependencies — highest-value cycle breakers.

| projectFileName | moduleName | dependentProjectFileName | dependentModulePathName | dependency | parentChildCycle | forwardToBackwardBalance | numberForward | numberBackward |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | MiddlewareFunction<-RouteObject | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | RouterContext<-RouterContextProvider | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | MiddlewareFunction<-BaseRouteObject | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | RouterContext<-createContext | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./index-react-server.ts | react-router | ./lib/router/utils.ts | MiddlewareNextFunction<-MiddlewareFunction | false | 0.7560975609756098 | 36 | 5 |
| react-router | ./lib/server-runtime/routes.ts | react-router | ./index.ts | ServerRouteManifest<-ServerBuild | false | 0.75 | 7 | 1 |
| react-router | ./lib/dom/ssr/route-discovery.ts | react-router | ./lib/dom/ssr/entry.ts | RouteDiscoveryRuntime<-FrameworkContextObject | false | 0.6 | 4 | 1 |
| react-router | ./lib/server-runtime/sessions.ts | react-router | ./index-react-server.ts | warnOnceAboutSigningSessionCookie<-createCookieSessionStorage | false | 0.6 | 12 | 3 |
| react-router | ./lib/server-runtime/sessions.ts | react-router | ./index-react-server.ts | createSession<-createCookieSessionStorage | false | 0.6 | 12 | 3 |
| react-router | ./lib/server-runtime/sessions.ts | react-router | ./index-react-server.ts | createSessionStorage<-createMemorySessionStorage | false | 0.6 | 12 | 3 |

[Full data](./Typescript_Module/Cyclic_Dependencies_Breakdown_Backward_Only_for_Typescript.csv)

### 3.4 TypeScript Module Cyclic Dependencies (Graph Visualizations)

Top TypeScript cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by module.

#### Graph Visualizations

##### Cycle 1: `./index-react-server.ts` ↔ `./lib/router/utils.ts`

![Cycle 1](./Typescript_Module/Graph_Visualizations/TypescriptModuleCyclicDependencies1.svg)

##### Cycle 2: `./lib/server-runtime/routes.ts` ↔ `./index.ts`

![Cycle 2](./Typescript_Module/Graph_Visualizations/TypescriptModuleCyclicDependencies2.svg)

##### Cycle 3: `./lib/dom/ssr/route-discovery.ts` ↔ `./lib/dom/ssr/entry.ts`

![Cycle 3](./Typescript_Module/Graph_Visualizations/TypescriptModuleCyclicDependencies3.svg)

##### Cycle 4: `./lib/server-runtime/sessions.ts` ↔ `./index-react-server.ts`

![Cycle 4](./Typescript_Module/Graph_Visualizations/TypescriptModuleCyclicDependencies4.svg)

##### Cycle 5: `./lib/server-runtime/sessions.ts` ↔ `./index.ts`

![Cycle 5](./Typescript_Module/Graph_Visualizations/TypescriptModuleCyclicDependencies5.svg)


---

## 4. SCIP Semantic Index Cyclic Dependencies

### 4.1 SCIP Module Cyclic Dependencies (Overview)

SCIP Semantic Index module cycles. Sorted by `forwardToBackwardBalance` descending (easiest fixes first).

⚠️ _No data available — no SCIP Semantic Index data detected._

### 4.2 SCIP Module Cyclic Dependencies (Breakdown)

Individual SCIP module dependency pairs per cycle group.

⚠️ _No data available — no SCIP Semantic Index data detected._

### 4.3 SCIP Module Cyclic Dependencies (Backward Only)

Backward SCIP module dependencies — highest-value cycle breakers.

⚠️ _No data available — no SCIP Semantic Index data detected._

### 4.4 SCIP Module Cyclic Dependencies (Graph Visualizations)

Top SCIP module cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by module. [Source GraphViz files](./graphviz/) available for editing.



### 4.5 SCIP Module Minimum Feedback Arc Set (MFAS) Analysis

Identify minimal edge set whose removal breaks all cycles. Blue = DAG edges (keep). Red = feedback arcs (remove candidates).



### 4.6 SCIP Directory Cyclic Dependencies (Overview)

SCIP Semantic Index directory cycles — cyclic dependencies between directories and their contained files. Sorted by `forwardToBackwardBalance` descending (easiest fixes first).

⚠️ _No data available — no SCIP Semantic Index data detected._

### 4.7 SCIP Directory Cyclic Dependencies (Breakdown)

Individual SCIP directory dependency pairs per cycle group: concrete files involved.

⚠️ _No data available — no SCIP Semantic Index data detected._

### 4.8 SCIP Directory Cyclic Dependencies (Backward Only)

Backward SCIP directory dependencies — highest-value cycle breakers. Removal targets to untangle directory-level cycles.

⚠️ _No data available — no SCIP Semantic Index data detected._

### 4.9 SCIP Directory Cyclic Dependencies (Graph Visualizations)

Top SCIP directory cycle pairs visualized as graphs. Blue solid arrows: forward dependencies. Red dashed arrows: backward dependencies (removal candidates). Nodes are grouped by directory.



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
