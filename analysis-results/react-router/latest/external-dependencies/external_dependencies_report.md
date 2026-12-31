---
title: "External Dependencies Report"
generated: "2026-12-31"
model_version: "v6.1.0"
dataset: "react-router-8.5.5"
authors: ["JohT/code-graph-analysis-pipeline"]
---

# 📦 External Dependencies Report

## 1. Executive Overview

Analyzes which external packages, modules, and namespaces the codebase depends on, their spread, and per-artifact usage.

> **Who imports whom?**
> High spread (many internal modules referencing the same external package) = candidate for a **facade** or **anti-corruption layer**.

## 📚 Table of Contents

1. [Executive Overview](#1-executive-overview)
1. [Java External Dependencies](#2-java-external-dependencies)
1. [TypeScript External Dependencies](#3-typescript-external-dependencies)
1. [Package Management](#4-package-management)
1. [SCIP External Dependencies](#5-scip-external-dependencies)
1. [Glossary](#6-glossary)

---

## 2. Java External Dependencies

### 2.1 Most Used External Packages

External Java packages by internal caller type count. High `numberOfExternalCallerTypes` = deeply embedded.



### 2.2 Most Used External Packages - Second-Level Grouping

Second-level package names (e.g. `javax.xml` from `javax.xml.stream`) reveal **framework-level** coupling that is hidden when viewing full package names.



### 2.3 Most Spread External Packages

Packages referenced from the highest number of **different internal packages**.  
High spread indicates a pervasive cross-cutting dependency that is hard to replace.



### 2.4 External Package Usage per Artifact (Top)

Artifacts ranked by number of internal packages with external dependencies.



### 2.5 Aggregated External Package Usage per Artifact

Per-artifact: how many internal packages use external ones and their percentage.



### 2.6 Java Charts



---

## 3. TypeScript External Dependencies

### 3.1 Most Used External Modules

External npm modules ranked by how many internal TypeScript elements import them.

| externalModuleName | numberOfExternalCallerModules | numberOfExternalCallerElements | numberOfExternalDeclarationCalls | numberOfExternalDeclarationCallsWeighted | allModules | allInternalElements | exampleStories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| @types/path | 20 | 29 | 77 | 183 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <path.PlatformPath.dirname> from external module <path>","<reactRouterVitePlugin> of module <vite> imports <path.PlatformPath.relative> from external module <path>","<reactRouterVitePlugin> of module <vite> imports <path.PlatformPath.posix> from external module <path>","<reactRouterVitePlugin> of module <vite> imports <path.PlatformPath.join> from external module <path>"] |
| node | 20 | 32 | 261 | 420 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <PreviewServer> from external module <node>","<reactRouterVitePlugin> of module <vite> imports <ViteDevServer.config> from external module <node>","<reactRouterVitePlugin> of module <vite> imports <ResolvedConfig.mode> from external module <node>","<reactRouterVitePlugin> of module <vite> imports <ResolvedConfig.configFile> from external module <node>"] |
| @types/process | 19 | 23 | 62 | 126 | 147 | 707 | ["<resolveRestartSpawn> of module <restart-with-conditions> imports <global.NodeJS.ProcessEnv> from external module <process>","<restartWithMergedOptions> of module <restart-with-conditions> imports <global.NodeJS.Process.off> from external module <process>","<restartWithMergedOptions> of module <restart-with-conditions> imports <global.NodeJS.Process.env> from external module <process>","<restartWithMergedOptions> of module <restart-with-conditions> imports <global.NodeJS.Process.kill> from external module <process>"] |
| dist | 18 | 29 | 90 | 307 | 147 | 707 | ["<relative> of module <routes> imports <resolve> from external module <dist>","<relative> of module <routes> imports <resolve> from external module <dist>","<reactRouterRSCVitePlugin> of module <plugin> imports <resolve> from external module <dist>","<reactRouterRSCVitePlugin> of module <plugin> imports <join> from external module <dist>"] |
| node:fs | 11 | 13 | 26 | 61 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <existsSync> from external module <node:fs>","<reactRouterVitePlugin> of module <vite> imports <readdirSync> from external module <node:fs>","<reactRouterVitePlugin> of module <plugin> imports <existsSync> from external module <node:fs>","<reactRouterVitePlugin> of module <plugin> imports <readdirSync> from external module <node:fs>"] |
| picocolors | 10 | 11 | 13 | 77 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <picocolors> from external module <picocolors>","<reactRouterVitePlugin> of module <plugin> imports <picocolors> from external module <picocolors>","<reactRouterRSCVitePlugin> of module <plugin> imports <picocolors> from external module <picocolors>","<reactRouterRSCVitePlugin> of module <vite> imports <picocolors> from external module <picocolors>"] |
| promises | 10 | 14 | 52 | 76 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <readdir> from external module <promises>","<reactRouterVitePlugin> of module <vite> imports <rename> from external module <promises>","<reactRouterVitePlugin> of module <vite> imports <mkdir> from external module <promises>","<reactRouterVitePlugin> of module <vite> imports <cp> from external module <promises>"] |
| @types/react | 9 | 32 | 129 | 539 | 147 | 707 | ["<AwaitContextProvider> of module <react-router> imports <React.FunctionComponentElement> from external module <react>","<AwaitContextProvider> of module <react-router> imports <React.Context.Provider> from external module <react>","<AwaitContextProvider> of module <react-router> imports <React.ProviderProps> from external module <react>","<AwaitContextProvider> of module <react-router> imports <React.createElement> from external module <react>"] |
| fs | 8 | 7 | 19 | 29 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <Dirent.path> from external module <fs>","<reactRouterVitePlugin> of module <vite> imports <Dirent.parentPath> from external module <fs>","<reactRouterVitePlugin> of module <vite> imports <Dirent.name> from external module <fs>","<reactRouterVitePlugin> of module <vite> imports <Dirent.isFile> from external module <fs>"] |
| node:path | 8 | 12 | 12 | 29 | 147 | 707 | ["<createLock> of module <lock> imports <node:path> from external module <node:path>","<stop> of module <profiler> imports <node:path> from external module <node:path>","<prerender> of module <prerender> imports <node:path> from external module <node:path>","<normalizeSlashes> of module <normalizeSlashes> imports <node:path> from external module <node:path>"] |
| http | 7 | 6 | 19 | 29 | 147 | 707 | ["<createRemixHeaders> of module <server> imports <IncomingHttpHeaders> from external module <http>","<reactRouterVitePlugin> of module <vite> imports <ServerResponse.end> from external module <http>","<reactRouterVitePlugin> of module <vite> imports <ServerResponse.setHeader> from external module <http>","<reactRouterVitePlugin> of module <plugin> imports <ServerResponse.end> from external module <http>"] |
| @types/babel__generator | 6 | 8 | 15 | 18 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <GeneratorResult> from external module <babel__generator>","<reactRouterVitePlugin> of module <vite> imports <GeneratorResult.code> from external module <babel__generator>","<reactRouterVitePlugin> of module <plugin> imports <GeneratorResult> from external module <babel__generator>","<reactRouterVitePlugin> of module <plugin> imports <GeneratorResult.code> from external module <babel__generator>"] |
| @types/buffer | 6 | 5 | 13 | 13 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <global.NonSharedBuffer.toString> from external module <buffer>","<reactRouterVitePlugin> of module <plugin> imports <global.NonSharedBuffer.toString> from external module <buffer>","<sendReactRouterResponse> of module <server> imports <global.BufferConstructor.from> from external module <buffer>","<sendReactRouterResponse> of module <server> imports <global.Buffer.toString> from external module <buffer>"] |
| @types/module | 6 | 7 | 8 | 12 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <global.NodeJS.Require.resolve> from external module <module>","<reactRouterVitePlugin> of module <plugin> imports <global.NodeJS.Require.resolve> from external module <module>","<generateEntry> of module <commands> imports <global.NodeJS.Require.resolve> from external module <module>","<resolveEntryFiles> of module <config> imports <global.NodeJS.Require.resolve> from external module <module>"] |
| readline | 6 | 6 | 10 | 56 | 147 | 707 | ["<ConfirmPrompt> of module <prompts-confirm> imports <Key> from external module <readline>","<MultiSelectPrompt> of module <prompts-multi-select> imports <Key> from external module <readline>","<Prompt> of module <prompts-prompt-base> imports <Key> from external module <readline>","<Prompt> of module <prompts-prompt-base> imports <Interface.close> from external module <readline>"] |
| sisteransi | 6 | 6 | 27 | 116 | 147 | 707 | ["<ConfirmPrompt> of module <prompts-confirm> imports <erase.line> from external module <sisteransi>","<ConfirmPrompt> of module <prompts-confirm> imports <erase> from external module <sisteransi>","<ConfirmPrompt> of module <prompts-confirm> imports <cursor.hide> from external module <sisteransi>","<ConfirmPrompt> of module <prompts-confirm> imports <cursor.to> from external module <sisteransi>"] |
| @babel/lib | 5 | 7 | 73 | 161 | 147 | 707 | ["<transpile> of module <useJavascript> imports <lib> from external module <lib>","<transpile> of module <useJavascript> imports <lib> from external module <lib>","<removeExports> of module <remove-exports> imports <FunctionDeclaration.id> from external module <lib>","<removeExports> of module <remove-exports> imports <ExportSpecifier.local> from external module <lib>"] |
| @remix-run/dist | 5 | 3 | 5 | 7 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <sendResponse> from external module <dist>","<reactRouterVitePlugin> of module <plugin> imports <sendResponse> from external module <dist>","<fromNodeRequest> of module <node-adapter> imports <createRequest> from external module <dist>","<createRequestListener> of module <react-router-node> imports <createRequestListener> from external module <dist>"] |
| @types/pick | 5 | 5 | 9 | 9 | 147 | 707 | ["<index> of module <routes> imports <pick> from external module <pick>","<index> of module <routes> imports <pick> from external module <pick>","<layout> of module <routes> imports <pick> from external module <pick>","<layout> of module <routes> imports <pick> from external module <pick>"] |
| @types/babel__traverse | 4 | 4 | 23 | 67 | 147 | 707 | ["<traverse> of module <babel> imports <babel__traverse> from external module <babel__traverse>","<traverse> of module <babel> imports <traverse> from external module <babel__traverse>","<removeExports> of module <remove-exports> imports <NodePath.isProgram> from external module <babel__traverse>","<removeExports> of module <remove-exports> imports <NodePath.node> from external module <babel__traverse>"] |
| @types/client | 4 | 2 | 8 | 8 | 147 | 707 | ["<RSCRenderPayload> of module <react-router> imports <ReactFormState> from external module <client>","<RSCRenderPayload> of module <react-router> imports <ReactFormState> from external module <client>","<RSCRenderPayload> of module <dom-export> imports <ReactFormState> from external module <client>","<RSCRenderPayload> of module <server> imports <ReactFormState> from external module <client>"] |
| lexer | 4 | 3 | 6 | 6 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <init> from external module <lexer>","<reactRouterVitePlugin> of module <plugin> imports <init> from external module <lexer>","<reactRouterRSCVitePlugin> of module <plugin> imports <init> from external module <lexer>","<reactRouterRSCVitePlugin> of module <vite> imports <init> from external module <lexer>"] |
| module-runner | 4 | 3 | 4 | 4 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <ModuleRunner.import> from external module <module-runner>","<reactRouterVitePlugin> of module <plugin> imports <ModuleRunner.import> from external module <module-runner>","<createConfigLoader> of module <config> imports <ModuleRunner.clearCache> from external module <module-runner>","<Context> of module <vite-runner> imports <ModuleRunner> from external module <module-runner>"] |
| node:process | 4 | 8 | 8 | 67 | 147 | 707 | ["<restartWithMergedOptions> of module <restart-with-conditions> imports <node:process> from external module <node:process>","<Context> of module <create-react-router> imports <node:process> from external module <node:process>","<PromptOptions> of module <prompts-prompt-base> imports <node:process> from external module <node:process>","<Prompt> of module <prompts-prompt-base> imports <node:process> from external module <node:process>"] |
| rollup | 4 | 3 | 13 | 21 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <PluginContext.resolve> from external module <rollup>","<reactRouterVitePlugin> of module <vite> imports <SourceDescription> from external module <rollup>","<reactRouterVitePlugin> of module <vite> imports <PluginContext.environment> from external module <rollup>","<reactRouterVitePlugin> of module <vite> imports <TransformPluginContext.environment> from external module <rollup>"] |
| @cloudflare/workers-types | 3 | 5 | 52 | 68 | 147 | 707 | ["<createWorkersKVSessionStorage> of module <workersKVStorage> imports <KVNamespace.put> from external module <workers-types>","<createWorkersKVSessionStorage> of module <workersKVStorage> imports <Crypto.getRandomValues> from external module <workers-types>","<createWorkersKVSessionStorage> of module <workersKVStorage> imports <KVNamespace.delete> from external module <workers-types>","<createWorkersKVSessionStorage> of module <workersKVStorage> imports <KVNamespace.get> from external module <workers-types>"] |
| @types/babel__core | 3 | 2 | 8 | 9 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <BabelFileResult.map> from external module <babel__core>","<reactRouterVitePlugin> of module <vite> imports <transformAsync> from external module <babel__core>","<reactRouterVitePlugin> of module <vite> imports <BabelFileResult.code> from external module <babel__core>","<reactRouterVitePlugin> of module <plugin> imports <BabelFileResult.map> from external module <babel__core>"] |
| node:url | 3 | 2 | 4 | 6 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <.pathToFileURL> from external module <node:url>","<reactRouterVitePlugin> of module <plugin> imports <.pathToFileURL> from external module <node:url>","<copyTemplate> of module <copy-template> imports <node:url> from external module <node:url>","<copyTemplate> of module <copy-template> imports <.fileURLToPath> from external module <node:url>"] |
| @architect/functions | 2 | 1 | 4 | 4 | 147 | 707 | ["<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <functions> from external module <functions>","<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <tables> from external module <functions>","<createArcTableSessionStorage> of module <react-router-architect> imports <functions> from external module <functions>","<createArcTableSessionStorage> of module <react-router-architect> imports <tables> from external module <functions>"] |
| @architect/tables | 2 | 1 | 6 | 10 | 147 | 707 | ["<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <ArcTable.put> from external module <tables>","<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <ArcTable.get> from external module <tables>","<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <ArcTable.delete> from external module <tables>","<createArcTableSessionStorage> of module <react-router-architect> imports <ArcTable.put> from external module <tables>"] |
| @babel/babel-parser | 2 | 2 | 3 | 6 | 147 | 707 | ["<removeExports> of module <remove-exports> imports <ParseResult> from external module <babel-parser>","<decorateComponentExportsWithProps> of module <with-props> imports <ParseResult> from external module <babel-parser>","<decorateComponentExportsWithProps> of module <with-props> imports <ParseResult.program> from external module <babel-parser>"] |
| @remix-run/fetch-handler | 2 | 1 | 2 | 4 | 147 | 707 | ["<RequestListenerOptions> of module <server> imports <ClientAddress> from external module <fetch-handler>","<RequestListenerOptions> of module <react-router-node> imports <ClientAddress> from external module <fetch-handler>"] |
| @types/api-gateway-proxy | 2 | 5 | 24 | 29 | 147 | 707 | ["<GetLoadContextFunction> of module <react-router-architect> imports <APIGatewayEventRequestContextV2> from external module <api-gateway-proxy>","<GetLoadContextFunction> of module <react-router-architect> imports <APIGatewayProxyEventV2> from external module <api-gateway-proxy>","<GetLoadContextFunction> of module <server> imports <APIGatewayEventRequestContextV2> from external module <api-gateway-proxy>","<GetLoadContextFunction> of module <server> imports <APIGatewayProxyEventV2> from external module <api-gateway-proxy>"] |
| @types/express | 2 | 4 | 26 | 30 | 147 | 707 | ["<GetLoadContextFunction> of module <server> imports <e.Response> from external module <express>","<GetLoadContextFunction> of module <server> imports <e.Request> from external module <express>","<GetLoadContextFunction> of module <react-router-express> imports <e.Response> from external module <express>","<GetLoadContextFunction> of module <react-router-express> imports <e.Request> from external module <express>"] |
| @types/express-serve-static-core | 2 | 3 | 6 | 6 | 147 | 707 | ["<GetLoadContextFunction> of module <server> imports <ParamsDictionary> from external module <express-serve-static-core>","<GetLoadContextFunction> of module <react-router-express> imports <ParamsDictionary> from external module <express-serve-static-core>","<RequestHandler> of module <server> imports <ParamsDictionary> from external module <express-serve-static-core>","<RequestHandler> of module <react-router-express> imports <ParamsDictionary> from external module <express-serve-static-core>"] |
| @types/handler | 2 | 1 | 4 | 4 | 147 | 707 | ["<RequestHandler> of module <server> imports <Callback> from external module <handler>","<RequestHandler> of module <server> imports <Context> from external module <handler>","<RequestHandler> of module <react-router-architect> imports <Callback> from external module <handler>","<RequestHandler> of module <react-router-architect> imports <Context> from external module <handler>"] |
| @types/jsesc | 2 | 1 | 2 | 4 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <jsesc> from external module <jsesc>","<reactRouterVitePlugin> of module <plugin> imports <jsesc> from external module <jsesc>"] |
| @types/qs | 2 | 3 | 5 | 5 | 147 | 707 | ["<GetLoadContextFunction> of module <server> imports <QueryString.ParsedQs> from external module <qs>","<GetLoadContextFunction> of module <react-router-express> imports <QueryString.ParsedQs> from external module <qs>","<RequestHandler> of module <server> imports <QueryString.ParsedQs> from external module <qs>","<RequestHandler> of module <react-router-express> imports <QueryString.ParsedQs> from external module <qs>"] |
| @types/stream | 2 | 3 | 14 | 16 | 147 | 707 | ["<createReadableStreamFromReadable> of module <stream> imports <Stream.Readable> from external module <stream>","<createReadableStreamFromReadable> of module <react-router-node> imports <Stream.Readable> from external module <stream>","<writeReadableStreamToWritable> of module <stream> imports <Stream.Writable.end> from external module <stream>","<writeReadableStreamToWritable> of module <stream> imports <Stream.Writable> from external module <stream>"] |
| async_hooks | 2 | 5 | 10 | 10 | 147 | 707 | ["<matchRSCServerRequest> of module <react-router> imports <AsyncLocalStorage.run> from external module <async_hooks>","<matchRSCServerRequest> of module <server> imports <AsyncLocalStorage.run> from external module <async_hooks>","<getRequest> of module <react-router> imports <AsyncLocalStorage.getStore> from external module <async_hooks>","<getRequest> of module <server> imports <AsyncLocalStorage.getStore> from external module <async_hooks>"] |
| crypto | 2 | 1 | 4 | 4 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <Hash.digest> from external module <crypto>","<reactRouterVitePlugin> of module <vite> imports <Hash.update> from external module <crypto>","<reactRouterVitePlugin> of module <plugin> imports <Hash.digest> from external module <crypto>","<reactRouterVitePlugin> of module <plugin> imports <Hash.update> from external module <crypto>"] |
| net | 2 | 2 | 4 | 7 | 147 | 707 | ["<createRemixRequest> of module <server> imports <Socket.remoteAddress> from external module <net>","<getResolvedUrl> of module <prerender> imports <AddressInfo.address> from external module <net>","<getResolvedUrl> of module <prerender> imports <AddressInfo.port> from external module <net>","<getResolvedUrl> of module <prerender> imports <AddressInfo.family> from external module <net>"] |
| node:child_process | 2 | 2 | 2 | 2 | 147 | 707 | ["<restartWithMergedOptions> of module <restart-with-conditions> imports <spawn> from external module <node:child_process>","<resolveEntryFiles> of module <config> imports <execSync> from external module <node:child_process>"] |
| node:crypto | 2 | 1 | 2 | 2 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <createHash> from external module <node:crypto>","<reactRouterVitePlugin> of module <plugin> imports <createHash> from external module <node:crypto>"] |
| url | 2 | 1 | 2 | 4 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <URL.href> from external module <url>","<reactRouterVitePlugin> of module <plugin> imports <URL.href> from external module <url>"] |
| @remix-run/match | 1 | 1 | 2 | 40 | 147 | 707 | ["<RoutePatternDataRouteMatcher> of module <matcher-route-pattern> imports <createMultiMatcher> from external module <match>","<RoutePatternDataRouteMatcher> of module <matcher-route-pattern> imports <MultiMatcher.add> from external module <match>"] |
| @types/events | 1 | 1 | 1 | 1 | 147 | 707 | ["<Prompt> of module <prompts-prompt-base> imports <EventEmitter> from external module <events>"] |
| @types/globals | 1 | 1 | 1 | 1 | 147 | 707 | ["<createLock> of module <lock> imports <NodeJS.ErrnoException.code> from external module <globals>"] |
| @types/isEqual | 1 | 1 | 1 | 2 | 147 | 707 | ["<createConfigLoader> of module <config> imports <isEqual> from external module <isEqual>"] |
| @types/kebabCase | 1 | 1 | 1 | 1 | 147 | 707 | ["<getEnvironmentOptionsResolvers> of module <plugin> imports <kebabCase> from external module <kebabCase>"] |
| @types/semver | 1 | 1 | 2 | 2 | 147 | 707 | ["<run> of module <run> imports <semver> from external module <semver>","<run> of module <run> imports <lt> from external module <semver>"] |
| @types/timers | 1 | 1 | 1 | 5 | 147 | 707 | ["<SelectPrompt> of module <prompts-select> imports <global.NodeJS.Timeout> from external module <timers>"] |
| child_process | 1 | 1 | 2 | 3 | 147 | 707 | ["<restartWithMergedOptions> of module <restart-with-conditions> imports <ChildProcess.on> from external module <child_process>","<restartWithMergedOptions> of module <restart-with-conditions> imports <ChildProcess.kill> from external module <child_process>"] |
| chokidar | 1 | 1 | 5 | 6 | 147 | 707 | ["<createConfigLoader> of module <config> imports <FSWatcher.on> from external module <chokidar>","<createConfigLoader> of module <config> imports <FSWatcher.add> from external module <chokidar>","<createConfigLoader> of module <config> imports <_default.watch> from external module <chokidar>","<createConfigLoader> of module <config> imports <chokidar> from external module <chokidar>"] |
| esm | 1 | 1 | 1 | 1 | 147 | 707 | ["<flatRoutes> of module <flatRoutes> imports <makeRe> from external module <esm>"] |
| exit-hook | 1 | 1 | 1 | 1 | 147 | 707 | ["<dev> of module <commands> imports <exit-hook> from external module <exit-hook>"] |
| inspector | 1 | 3 | 4 | 6 | 147 | 707 | ["<getSession> of module <profiler> imports <Session> from external module <inspector>","<start> of module <profiler> imports <Session.connect> from external module <inspector>","<start> of module <profiler> imports <Session.post> from external module <inspector>","<stop> of module <profiler> imports <Session.post> from external module <inspector>"] |
| mjs | 1 | 1 | 2 | 2 | 147 | 707 | ["<createLock> of module <lock> imports <signals> from external module <mjs>","<createLock> of module <lock> imports <onExit> from external module <mjs>"] |
| node:inspector | 1 | 1 | 1 | 1 | 147 | 707 | ["<start> of module <profiler> imports <.Session> from external module <node:inspector>"] |
| node:readline | 1 | 1 | 3 | 20 | 147 | 707 | ["<Prompt> of module <prompts-prompt-base> imports <.emitKeypressEvents> from external module <node:readline>","<Prompt> of module <prompts-prompt-base> imports <.createInterface> from external module <node:readline>","<Prompt> of module <prompts-prompt-base> imports <node:readline> from external module <node:readline>"] |
| node:util | 1 | 1 | 1 | 1 | 147 | 707 | ["<run> of module <run> imports <parseArgs> from external module <node:util>"] |
| p-map | 1 | 1 | 1 | 1 | 147 | 707 | ["<prerender> of module <prerender> imports <p-map> from external module <p-map>"] |
| prettier | 1 | 1 | 2 | 2 | 147 | 707 | ["<transpile> of module <useJavascript> imports <format> from external module <prettier>","<transpile> of module <useJavascript> imports <prettier> from external module <prettier>"] |
| types | 1 | 1 | 1 | 2 | 147 | 707 | ["<color> of module <utils> imports <Formatter> from external module <types>"] |

### 3.2 Most Used External Namespaces

Groups by namespace to reveal declaration-level coupling within npm packages.

| externalNamespaceName | numberOfExternalCallerModules | numberOfExternalCallerElements | numberOfExternalDeclarationCalls | numberOfExternalDeclarationCallsWeighted | allModules | allInternalElements | exampleStories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| @types | 55 | 110 | 440 | 1090 | 147 | 707 | ["<GetLoadContextFunction> of module <server> imports <QueryString.ParsedQs> from external namespace <@types>","<GetLoadContextFunction> of module <server> imports <e.Response> from external namespace <@types>","<GetLoadContextFunction> of module <server> imports <ParamsDictionary> from external namespace <@types>","<GetLoadContextFunction> of module <server> imports <e.Request> from external namespace <@types>"] |
| no namespace | 53 | 102 | 612 | 1379 | 147 | 707 | ["<createRemixRequest> of module <server> imports <Socket.remoteAddress> from external namespace <>","<createRemixHeaders> of module <server> imports <IncomingHttpHeaders> from external namespace <>","<restartWithMergedOptions> of module <restart-with-conditions> imports <node:process> from external namespace <>","<restartWithMergedOptions> of module <restart-with-conditions> imports <ChildProcess.on> from external namespace <>"] |
| @remix-run | 6 | 5 | 9 | 51 | 147 | 707 | ["<reactRouterVitePlugin> of module <vite> imports <sendResponse> from external namespace <@remix-run>","<reactRouterVitePlugin> of module <plugin> imports <sendResponse> from external namespace <@remix-run>","<fromNodeRequest> of module <node-adapter> imports <createRequest> from external namespace <@remix-run>","<RoutePatternDataRouteMatcher> of module <matcher-route-pattern> imports <createMultiMatcher> from external namespace <@remix-run>"] |
| @babel | 5 | 7 | 76 | 167 | 147 | 707 | ["<transpile> of module <useJavascript> imports <lib> from external namespace <@babel>","<transpile> of module <useJavascript> imports <lib> from external namespace <@babel>","<removeExports> of module <remove-exports> imports <FunctionDeclaration.id> from external namespace <@babel>","<removeExports> of module <remove-exports> imports <ParseResult> from external namespace <@babel>"] |
| @cloudflare | 3 | 5 | 52 | 68 | 147 | 707 | ["<createWorkersKVSessionStorage> of module <workersKVStorage> imports <KVNamespace.put> from external namespace <@cloudflare>","<createWorkersKVSessionStorage> of module <workersKVStorage> imports <Crypto.getRandomValues> from external namespace <@cloudflare>","<createWorkersKVSessionStorage> of module <workersKVStorage> imports <KVNamespace.delete> from external namespace <@cloudflare>","<createWorkersKVSessionStorage> of module <workersKVStorage> imports <KVNamespace.get> from external namespace <@cloudflare>"] |
| @architect | 2 | 1 | 10 | 14 | 147 | 707 | ["<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <ArcTable.put> from external namespace <@architect>","<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <functions> from external namespace <@architect>","<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <ArcTable.get> from external namespace <@architect>","<createArcTableSessionStorage> of module <arcTableSessionStorage> imports <ArcTable.delete> from external namespace <@architect>"] |

### 3.3 Most Spread External Modules

External modules referenced from the highest number of **different internal TypeScript modules**.

| externalModuleName | numberOfInternalModules | sumNumberOfUsedExternalDeclarations | minNumberOfUsedExternalDeclarations | maxNumberOfUsedExternalDeclarations | medNumberOfUsedExternalDeclarations | avgNumberOfUsedExternalDeclarations | stdNumberOfUsedExternalDeclarations | sumNumberOfInternalElements | minNumberOfInternalElements | maxNumberOfInternalElements | medNumberOfInternalElements | avgNumberOfInternalElements | stdNumberOfInternalElements | minNumberOfInternalElementsPercentage | maxNumberOfInternalElementsPercentage | medNumberOfInternalElementsPercentage | avgNumberOfInternalElementsPercentage | stdNumberOfInternalElementsPercentage | internalModuleExamples |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| @types/path | 18 | 57 | 1 | 9 | 2.0 | 3.1666666666666665 | 2.50293944839921 | 32 | 1 | 6 | 1.0 | 1.7777777777777775 | 1.3527990831890464 | 0.14144271570014144 | 0.8486562942008486 | 0.14144271570014144 | 0.2514537168002514 | 0.19134357612292027 | ["vite","plugin","commands","config"] |
| node | 18 | 223 | 1 | 80 | 3.0 | 12.388888888888893 | 24.617399128853577 | 34 | 1 | 9 | 1.0 | 1.8888888888888888 | 2.138963159732493 | 0.14144271570014144 | 1.272984441301273 | 0.14144271570014144 | 0.26716957410026726 | 0.3025407580951192 | ["vite","plugin","commands","config"] |
| @types/process | 17 | 56 | 1 | 9 | 2 | 3.294117647058823 | 2.201269687088367 | 25 | 1 | 4 | 1 | 1.4705882352941178 | 0.7998161553463028 | 0.14144271570014144 | 0.5657708628005658 | 0.14144271570014144 | 0.20800399367667857 | 0.11312816907302728 | ["restart-with-conditions","vite","plugin","commands"] |
| dist | 15 | 69 | 1 | 27 | 2 | 4.6000000000000005 | 6.544354164359644 | 33 | 1 | 6 | 2 | 2.2 | 1.4735767952260146 | 0.14144271570014144 | 0.8486562942008486 | 0.2828854314002829 | 0.3111739745403112 | 0.20842670370947874 | ["routes","plugin","vite","commands"] |
| node:fs | 11 | 21 | 1 | 3 | 2 | 1.909090909090909 | 0.7006490497453707 | 15 | 1 | 3 | 1 | 1.3636363636363635 | 0.8090398349558905 | 0.14144271570014144 | 0.4243281471004243 | 0.14144271570014144 | 0.19287643050019285 | 0.11443279136575538 | ["vite","plugin","commands","config"] |
| picocolors | 9 | 9 | 1 | 1 | 1 | 1.0 | 0.0 | 13 | 1 | 3 | 1 | 1.4444444444444444 | 0.7264831572567788 | 0.14144271570014144 | 0.4243281471004243 | 0.14144271570014144 | 0.20430614490020432 | 0.10275575067281174 | ["vite","plugin","commands","run"] |
| promises | 9 | 46 | 2 | 9 | 5 | 5.111111111111111 | 2.9767618499152917 | 17 | 1 | 4 | 1 | 1.8888888888888888 | 1.2692955176439846 | 0.14144271570014144 | 0.5657708628005658 | 0.14144271570014144 | 0.26716957410026715 | 0.179532605041582 | ["vite","plugin","commands","typegen"] |
| @types/react | 7 | 52 | 1 | 19 | 6 | 7.428571428571428 | 6.078847008469694 | 51 | 1 | 19 | 3 | 7.285714285714286 | 7.761320457119087 | 0.14144271570014144 | 2.6874115983026874 | 0.4243281471004243 | 1.0305112143867448 | 1.097782242873987 | ["react-router","context","server","utils"] |
| fs | 7 | 19 | 1 | 5 | 2 | 2.714285714285714 | 1.7043362064926932 | 10 | 1 | 2 | 1 | 1.4285714285714286 | 0.5345224838248488 | 0.14144271570014144 | 0.2828854314002829 | 0.14144271570014144 | 0.2020610224287735 | 0.07560431171497153 | ["vite","plugin","config","utils"] |
| node:path | 7 | 7 | 1 | 1 | 1 | 1.0 | 0.0 | 12 | 1 | 3 | 1 | 1.7142857142857144 | 0.9511897312113419 | 0.14144271570014144 | 0.4243281471004243 | 0.14144271570014144 | 0.2424732269145282 | 0.1345388587286198 | ["lock","profiler","prerender","normalizeSlashes"] |
| @types/babel__generator | 6 | 10 | 1 | 2 | 2.0 | 1.6666666666666667 | 0.5163977794943223 | 9 | 1 | 3 | 1.0 | 1.5 | 0.8366600265340756 | 0.14144271570014144 | 0.4243281471004243 | 0.14144271570014144 | 0.21216407355021216 | 0.11833946627073204 | ["vite","plugin","generate","babel"] |
| @types/buffer | 6 | 11 | 1 | 3 | 2.0 | 1.8333333333333335 | 0.752772652709081 | 8 | 1 | 2 | 1.0 | 1.3333333333333333 | 0.5163977794943223 | 0.14144271570014144 | 0.2828854314002829 | 0.14144271570014144 | 0.1885902876001886 | 0.07304070431319976 | ["vite","plugin","server","stream"] |
| @types/module | 6 | 6 | 1 | 1 | 1.0 | 1.0 | 0.0 | 8 | 1 | 2 | 1.0 | 1.3333333333333333 | 0.5163977794943222 | 0.14144271570014144 | 0.2828854314002829 | 0.14144271570014144 | 0.1885902876001886 | 0.07304070431319976 | ["vite","plugin","commands","config"] |
| readline | 6 | 10 | 1 | 4 | 1.0 | 1.6666666666666665 | 1.2110601416389966 | 6 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["prompts-confirm","prompts-multi-select","prompts-prompt-base","prompts-select"] |
| sisteransi | 6 | 27 | 3 | 7 | 4.0 | 4.5 | 1.378404875209022 | 6 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["prompts-confirm","prompts-multi-select","prompts-prompt-base","prompts-select"] |
| @babel/lib | 5 | 57 | 2 | 18 | 15 | 11.4 | 7.368853370776216 | 7 | 1 | 3 | 1 | 1.4 | 0.8944271909999159 | 0.14144271570014144 | 0.4243281471004243 | 0.14144271570014144 | 0.19801980198019803 | 0.12651021089107722 | ["useJavascript","remove-exports","route-chunks","styles"] |
| @remix-run/dist | 5 | 5 | 1 | 1 | 1 | 1.0 | 0.0 | 5 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["vite","plugin","node-adapter","react-router-node"] |
| http | 5 | 14 | 1 | 5 | 3 | 2.8 | 1.4832396974191326 | 9 | 1 | 2 | 2 | 1.8 | 0.4472135954999579 | 0.14144271570014144 | 0.2828854314002829 | 0.2828854314002829 | 0.2545968882602546 | 0.06325510544553861 | ["server","vite","plugin","node-adapter"] |
| @types/babel__traverse | 4 | 23 | 2 | 15 | 3.0 | 5.75 | 6.238322424070968 | 4 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["babel","remove-exports","styles","with-props"] |
| @types/pick | 4 | 4 | 1 | 1 | 1.0 | 1.0 | 0.0 | 6 | 1 | 3 | 1.0 | 1.5 | 1.0 | 0.14144271570014144 | 0.4243281471004243 | 0.14144271570014144 | 0.21216407355021216 | 0.14144271570014144 | ["routes","vite","plugin","config"] |
| module-runner | 4 | 4 | 1 | 1 | 1.0 | 1.0 | 0.0 | 4 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["vite","plugin","config","vite-runner"] |
| node:process | 4 | 4 | 1 | 1 | 1.0 | 1.0 | 0.0 | 8 | 1 | 4 | 1.5 | 2.0 | 1.4142135623730951 | 0.14144271570014144 | 0.5657708628005658 | 0.21216407355021216 | 0.2828854314002829 | 0.20003020684202194 | ["restart-with-conditions","create-react-router","prompts-prompt-base","utils"] |
| @cloudflare/workers-types | 3 | 44 | 4 | 22 | 18 | 14.666666666666666 | 9.451631252505218 | 10 | 1 | 5 | 4 | 3.3333333333333335 | 2.0816659994661326 | 0.14144271570014144 | 0.7072135785007072 | 0.5657708628005658 | 0.47147571900047147 | 0.294436492145139 | ["workersKVStorage","react-router-cloudflare","worker"] |
| @types/babel__core | 3 | 8 | 2 | 3 | 3 | 2.6666666666666665 | 0.5773502691896257 | 3 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["vite","plugin","useJavascript"] |
| @types/client | 3 | 3 | 1 | 1 | 1 | 1.0 | 0.0 | 6 | 2 | 2 | 2 | 2.0 | 0.0 | 0.2828854314002829 | 0.2828854314002829 | 0.2828854314002829 | 0.2828854314002829 | 0.0 | ["react-router","dom-export","server"] |
| lexer | 3 | 4 | 1 | 2 | 1 | 1.3333333333333333 | 0.5773502691896258 | 5 | 1 | 2 | 2 | 1.6666666666666667 | 0.5773502691896258 | 0.14144271570014144 | 0.2828854314002829 | 0.2828854314002829 | 0.23573785950023574 | 0.08166198998438837 | ["vite","plugin","virtual-route-modules"] |
| node:url | 3 | 4 | 1 | 2 | 1 | 1.3333333333333333 | 0.5773502691896258 | 3 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["vite","plugin","copy-template"] |
| @architect/functions | 2 | 4 | 2 | 2 | 2.0 | 2.0 | 0.0 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["arcTableSessionStorage","react-router-architect"] |
| @architect/tables | 2 | 6 | 3 | 3 | 3.0 | 3.0 | 0.0 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["arcTableSessionStorage","react-router-architect"] |
| @babel/babel-parser | 2 | 3 | 1 | 2 | 1.5 | 1.5 | 0.7071067811865476 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["remove-exports","with-props"] |
| @remix-run/fetch-handler | 2 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["server","react-router-node"] |
| @types/api-gateway-proxy | 2 | 18 | 3 | 15 | 9.0 | 9.0 | 8.48528137423857 | 7 | 2 | 5 | 3.5 | 3.5 | 2.1213203435596424 | 0.2828854314002829 | 0.7072135785007072 | 0.49504950495049505 | 0.49504950495049505 | 0.3000453102630329 | ["react-router-architect","server"] |
| @types/express | 2 | 19 | 3 | 16 | 9.5 | 9.5 | 9.192388155425117 | 6 | 2 | 4 | 3.0 | 3.0 | 1.4142135623730951 | 0.2828854314002829 | 0.5657708628005658 | 0.4243281471004243 | 0.4243281471004243 | 0.20003020684202194 | ["server","react-router-express"] |
| @types/express-serve-static-core | 2 | 3 | 1 | 2 | 1.5 | 1.5 | 0.7071067811865476 | 5 | 2 | 3 | 2.5 | 2.5 | 0.7071067811865476 | 0.2828854314002829 | 0.4243281471004243 | 0.3536067892503536 | 0.3536067892503536 | 0.10001510342101097 | ["server","react-router-express"] |
| @types/handler | 2 | 4 | 2 | 2 | 2.0 | 2.0 | 0.0 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["server","react-router-architect"] |
| @types/jsesc | 2 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["vite","plugin"] |
| @types/qs | 2 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 5 | 2 | 3 | 2.5 | 2.5 | 0.7071067811865476 | 0.2828854314002829 | 0.4243281471004243 | 0.3536067892503536 | 0.3536067892503536 | 0.10001510342101097 | ["server","react-router-express"] |
| @types/stream | 2 | 8 | 4 | 4 | 4.0 | 4.0 | 0.0 | 6 | 3 | 3 | 3.0 | 3.0 | 0.0 | 0.4243281471004243 | 0.4243281471004243 | 0.4243281471004243 | 0.4243281471004243 | 0.0 | ["stream","react-router-node"] |
| async_hooks | 2 | 4 | 2 | 2 | 2.0 | 2.0 | 0.0 | 10 | 5 | 5 | 5.0 | 5.0 | 0.0 | 0.7072135785007072 | 0.7072135785007072 | 0.7072135785007072 | 0.7072135785007072 | 0.0 | ["react-router","server"] |
| crypto | 2 | 4 | 2 | 2 | 2.0 | 2.0 | 0.0 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["vite","plugin"] |
| net | 2 | 4 | 1 | 3 | 2.0 | 2.0 | 1.4142135623730951 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["server","prerender"] |
| node:child_process | 2 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["restart-with-conditions","config"] |
| node:crypto | 2 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["vite","plugin"] |
| rollup | 2 | 11 | 5 | 6 | 5.5 | 5.5 | 0.7071067811865476 | 5 | 2 | 3 | 2.5 | 2.5 | 0.7071067811865476 | 0.2828854314002829 | 0.4243281471004243 | 0.3536067892503536 | 0.3536067892503536 | 0.10001510342101097 | ["vite","plugin"] |
| url | 2 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 2 | 1 | 1 | 1.0 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["vite","plugin"] |
| @remix-run/match | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["matcher-route-pattern"] |
| @types/events | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["prompts-prompt-base"] |
| @types/globals | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["lock"] |
| @types/isEqual | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["config"] |
| @types/kebabCase | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["plugin"] |
| @types/semver | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["run"] |
| @types/timers | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["prompts-select"] |
| child_process | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["restart-with-conditions"] |
| chokidar | 1 | 5 | 5 | 5 | 5 | 5.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["config"] |
| esm | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["flatRoutes"] |
| exit-hook | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["commands"] |
| inspector | 1 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 0.4243281471004243 | 0.4243281471004243 | 0.4243281471004243 | 0.4243281471004243 | 0.0 | ["profiler"] |
| mjs | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["lock"] |
| node:inspector | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["profiler"] |
| node:readline | 1 | 3 | 3 | 3 | 3 | 3.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["prompts-prompt-base"] |
| node:util | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["run"] |
| p-map | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["prerender"] |
| prettier | 1 | 2 | 2 | 2 | 2 | 2.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["useJavascript"] |
| types | 1 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 1 | 1 | 1 | 1 | 1.0 | 0.0 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.14144271570014144 | 0.0 | ["utils"] |

### 3.4 External Module Usage per Internal Module (Sorted)

Which internal TypeScript modules depend on the most external modules?

| internalModuleName | externalModuleName | numberOfExternalDeclarationCaller | numberOfExternalDeclarationCalls | numberOfAllElementsInInternalModule | numberOfAllExternalDeclarationsUsedInInternalModule | numberOfAllExternalModulesUsedInInternalModule | externalDeclarationRate | externalDeclarationNames |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| with-props | @babel/lib | 18 | 35 | 1 | 35 | 4 | 3500.0 | ["importDefaultSpecifier","importSpecifier","stringLiteral","ExportSpecifier.local","ExportNamedDeclaration.specifiers","importDeclaration","variableDeclarator","variableDeclaration","isIdentifier","identifier","ExportSpecifier.exported","exportNamedDeclaration","callExpression","exportSpecifier","StringLiteral.value","Identifier.name","ExportNamedDeclaration.source","Program.body"] |
| with-props | @types/babel__traverse | 15 | 39 | 1 | 35 | 4 | 3500.0 | ["NodePath.isExportNamedDeclaration","Scope.generateUidIdentifier","NodePath.insertAfter","NodePath.isExportDefaultDeclaration","NodePath.get","NodePath.node","NodePath.remove","NodePath.isVariableDeclaration","NodePath.isIdentifier","NodePath.isFunctionDeclaration","NodePath.replaceWith","NodePath.isExpression","NodePath.isExportSpecifier","NodePath.scope","NodePath.replaceWithMultiple"] |
| with-props | @babel/babel-parser | 2 | 4 | 1 | 35 | 4 | 3500.0 | ["ParseResult","ParseResult.program"] |
| remove-exports | @babel/lib | 15 | 54 | 1 | 22 | 4 | 2200.0 | ["FunctionDeclaration.id","ExportSpecifier.local","ExportNamedDeclaration.declaration","AssignmentExpression.left","ExportSpecifier.exported","ClassDeclaration.id","ExpressionStatement.expression","MemberExpression.object","VariableDeclarator.id","Identifier.name","ExportDefaultDeclaration.declaration","VariableDeclaration.declarations","Expression.type","ExportDeclaration.type","ExportNamedDeclaration.specifiers"] |
| remove-exports | @types/babel__traverse | 4 | 24 | 1 | 22 | 4 | 2200.0 | ["NodePath.isProgram","NodePath.node","NodePath.parentPath","NodePath.remove"] |
| remove-exports | dist | 2 | 2 | 1 | 22 | 4 | 2200.0 | ["deadCodeElimination","findReferencedIdentifiers"] |
| remove-exports | @babel/babel-parser | 1 | 2 | 1 | 22 | 4 | 2200.0 | ["ParseResult"] |
| vite | node | 93 | 165 | 7 | 138 | 26 | 1971.4285714285716 | ["PreviewServer","ViteDevServer.config","ResolvedConfig.mode","ResolvedConfig.configFile","Plugin","ResolvedConfig.logger","ManifestChunk.css","ResolvedBuildOptions.assetsDir","ViteDevServer.pluginContainer","NormalizedHotChannel.send","EnvironmentOptions.optimizeDeps","RunnableDevEnvironment.runner","ViteDevServer.hot","ResolvedConfig.command","ViteDevServer.transformRequest","ModuleNode.file","ViteBuilder","ManifestChunk.assets","Connect.Server.use","ResolvedConfig","Connect.IncomingMessage.originalUrl","ViteDevServer.environments","UserConfig.environments","Logger.warn","PluginContainer.buildStart","ViteDevServer","ViteDevServer.middlewares","ViteBuilder.environments","ConfigEnv.mode","Connect.IncomingMessage.url","UserConfig.server","ConfigEnv.isPreview","ResolvedServerOptions.middlewareMode","UserConfig.root","ViteDevServer.ssrFixStacktrace","ResolvedConfig.server","UserConfig.logLevel","Environment.config","defaultClientConditions","ResolvedConfig.build","ResolvedServerOptions.watch","Logger.info","Logger.error","isRunnableDevEnvironment","Plugin.name","normalizePath","ViteBuilder.build","Environment.name","UserConfig.build","EnvironmentOptions.resolve","UserConfig.plugins","DevEnvironment.moduleGraph","ManifestChunk.file","PreviewServer.config","createServer","createLogger","ConfigEnv.command","Environment.getTopLevelConfig","DevEnvironment.reloadModule","ResolvedConfig.root","UserConfig.base","EnvironmentOptions","loadConfigFromFile","PreviewServer.middlewares","UserConfig","ModuleNode.url","ResolvedConfig.plugins","ResolvedBuildEnvironmentOptions.outDir","ResolvedConfig.environments","PluginOption","transformWithEsbuild","ResolvedConfig.base","ResolvedEnvironmentOptions.build","node","BuildEnvironmentOptions","EnvironmentOptions.build","BuildEnvironmentOptions.rollupOptions","ESBuildOptions","version"] |
| vite | @types/path | 9 | 40 | 7 | 138 | 26 | 1971.4285714285716 | ["path.PlatformPath.dirname","path.PlatformPath.relative","path.PlatformPath.posix","path.PlatformPath.join","path.PlatformPath.basename","path.PlatformPath.resolve","path.PlatformPath.extname","path.PlatformPath.normalize"] |
| vite | @types/process | 8 | 19 | 7 | 138 | 26 | 1971.4285714285716 | ["global.NodeJS.ProcessEnv.IS_RR_BUILD_REQUEST","global.NodeJS.ProcessEnv.hasOwnProperty","global.NodeJS.Process.exit","global.NodeJS.Process.cwd","global.NodeJS.ProcessEnv.REACT_ROUTER_ROOT","global.NodeJS.Process.env"] |
| vite | promises | 7 | 15 | 7 | 138 | 26 | 1971.4285714285716 | ["readdir","rename","mkdir","cp","readFile","rm"] |
| vite | rollup | 7 | 11 | 7 | 138 | 26 | 1971.4285714285716 | ["PluginContext.resolve","SourceDescription","PluginContext.environment","TransformPluginContext.environment","ResolvedId.id","RollupOptions"] |
| vite | fs | 5 | 10 | 7 | 138 | 26 | 1971.4285714285716 | ["Dirent.path","Dirent.parentPath","Dirent.name","Dirent.isFile","existsSync"] |
| vite | http | 5 | 10 | 7 | 138 | 26 | 1971.4285714285716 | ["ServerResponse.end","ServerResponse.setHeader","ServerResponse.statusCode"] |
| vite | dist | 4 | 16 | 7 | 138 | 26 | 1971.4285714285716 | ["resolve","join","relative","dist"] |
| vite | @types/babel__core | 3 | 3 | 7 | 138 | 26 | 1971.4285714285716 | ["BabelFileResult.map","transformAsync","BabelFileResult.code"] |
| vite | @types/babel__generator | 2 | 2 | 7 | 138 | 26 | 1971.4285714285716 | ["GeneratorResult","GeneratorResult.code"] |
| vite | crypto | 2 | 2 | 7 | 138 | 26 | 1971.4285714285716 | ["Hash.digest","Hash.update"] |
| vite | lexer | 2 | 2 | 7 | 138 | 26 | 1971.4285714285716 | ["init"] |
| vite | node:fs | 2 | 8 | 7 | 138 | 26 | 1971.4285714285716 | ["existsSync","readdirSync"] |
| vite | picocolors | 2 | 12 | 7 | 138 | 26 | 1971.4285714285716 | ["picocolors"] |
| vite | @remix-run/dist | 1 | 2 | 7 | 138 | 26 | 1971.4285714285716 | ["sendResponse"] |
| vite | @types/buffer | 1 | 1 | 7 | 138 | 26 | 1971.4285714285716 | ["global.NonSharedBuffer.toString"] |
| vite | @types/jsesc | 1 | 2 | 7 | 138 | 26 | 1971.4285714285716 | ["jsesc"] |
| vite | @types/module | 1 | 3 | 7 | 138 | 26 | 1971.4285714285716 | ["global.NodeJS.Require.resolve"] |
| vite | @types/pick | 1 | 1 | 7 | 138 | 26 | 1971.4285714285716 | ["pick"] |
| vite | module-runner | 1 | 1 | 7 | 138 | 26 | 1971.4285714285716 | ["ModuleRunner.import"] |
| vite | node:crypto | 1 | 1 | 7 | 138 | 26 | 1971.4285714285716 | ["createHash"] |
| vite | node:url | 1 | 2 | 7 | 138 | 26 | 1971.4285714285716 | [".pathToFileURL"] |
| vite | url | 1 | 2 | 7 | 138 | 26 | 1971.4285714285716 | ["URL.href"] |
| lock | promises | 5 | 6 | 1 | 16 | 8 | 1600.0 | ["promises","FileHandle.write",".mkdir",".open","FileHandle.close"] |
| lock | @types/process | 4 | 5 | 1 | 16 | 8 | 1600.0 | ["global.NodeJS.Process.listeners","global.NodeJS.Process.off","global.NodeJS.Process.pid","global.NodeJS.Process.prependListener"] |
| lock | mjs | 2 | 2 | 1 | 16 | 8 | 1600.0 | ["signals","onExit"] |
| lock | node:fs | 2 | 2 | 1 | 16 | 8 | 1600.0 | [".rmSync","node:fs"] |
| lock | @types/globals | 1 | 1 | 1 | 16 | 8 | 1600.0 | ["NodeJS.ErrnoException.code"] |
| lock | @types/path | 1 | 1 | 1 | 16 | 8 | 1600.0 | ["path.PlatformPath.dirname"] |
| lock | node:path | 1 | 1 | 1 | 16 | 8 | 1600.0 | ["node:path"] |
| warn-on-client-source-maps | node | 11 | 12 | 1 | 12 | 2 | 1200.0 | ["ResolvedConfig.logger","ConfigEnv.command","ResolvedConfig.build","ResolvedConfig.environments","Plugin","ResolvedEnvironmentOptions.build","Logger.warn","ResolvedBuildOptions.ssr","ResolvedConfig.mode","ResolvedBuildOptions.sourcemap","ResolvedBuildEnvironmentOptions.sourcemap"] |
| warn-on-client-source-maps | picocolors | 1 | 2 | 1 | 12 | 2 | 1200.0 | ["picocolors"] |
| plugin | node | 103 | 175 | 17 | 143 | 28 | 841.1764705882354 | ["UserConfig","ResolvedBuildOptions.emptyOutDir","ResolvedConfig.build","ResolvedConfig","defaultExternalConditions","UserConfig.build","UserConfig.environments","defaultServerConditions","BuildEnvironment","resolveConfig","ResolvedBuildOptions.manifest","Plugin","ViteDevServer","ModuleNode","PreviewServer","ViteDevServer.config","ResolvedConfig.mode","ResolvedConfig.configFile","ResolvedConfig.logger","ManifestChunk.css","ResolvedBuildOptions.assetsDir","ViteDevServer.pluginContainer","NormalizedHotChannel.send","EnvironmentOptions.optimizeDeps","RunnableDevEnvironment.runner","ViteDevServer.hot","ResolvedConfig.command","ViteDevServer.transformRequest","ModuleNode.file","ViteBuilder","ManifestChunk.assets","Connect.Server.use","Connect.IncomingMessage.originalUrl","ViteDevServer.environments","Logger.warn","PluginContainer.buildStart","ViteDevServer.middlewares","ViteBuilder.environments","ConfigEnv.mode","Connect.IncomingMessage.url","UserConfig.server","ConfigEnv.isPreview","ResolvedServerOptions.middlewareMode","UserConfig.root","ViteDevServer.ssrFixStacktrace","ResolvedConfig.server","UserConfig.logLevel","Environment.config","defaultClientConditions","ResolvedServerOptions.watch","Logger.info","Logger.error","isRunnableDevEnvironment","Plugin.name","normalizePath","ViteBuilder.build","Environment.name","EnvironmentOptions.resolve","UserConfig.plugins","DevEnvironment.moduleGraph","ManifestChunk.file","PreviewServer.config","createServer","createLogger","ConfigEnv.command","Environment.getTopLevelConfig","DevEnvironment.reloadModule","ResolvedConfig.root","UserConfig.base","EnvironmentOptions","loadConfigFromFile","PreviewServer.middlewares","ModuleNode.url","ResolvedConfig.plugins","ResolvedBuildEnvironmentOptions.outDir","ResolvedConfig.environments","PluginOption","transformWithEsbuild","ResolvedConfig.base","ResolvedEnvironmentOptions.build"] |
| plugin | @types/path | 20 | 56 | 17 | 143 | 28 | 841.1764705882354 | ["path.PlatformPath.relative","path.PlatformPath.isAbsolute","path.PlatformPath.resolve","path.PlatformPath.dirname","path.PlatformPath.join","path.PlatformPath.posix","path.PlatformPath.basename","path.PlatformPath.extname","path.PlatformPath.normalize"] |
| plugin | promises | 10 | 19 | 17 | 143 | 28 | 841.1764705882354 | ["rm","readdir","rename","mkdir","cp","readFile"] |
| plugin | @types/process | 8 | 19 | 17 | 143 | 28 | 841.1764705882354 | ["global.NodeJS.ProcessEnv.IS_RR_BUILD_REQUEST","global.NodeJS.ProcessEnv.hasOwnProperty","global.NodeJS.Process.exit","global.NodeJS.Process.cwd","global.NodeJS.ProcessEnv.REACT_ROUTER_ROOT","global.NodeJS.Process.env"] |
| plugin | dist | 6 | 18 | 17 | 143 | 28 | 841.1764705882354 | ["PackageJson.dependencies","readPackageJSON","resolve","join","relative","dist"] |
| plugin | rollup | 6 | 10 | 17 | 143 | 28 | 841.1764705882354 | ["PluginContext.resolve","SourceDescription","PluginContext.environment","TransformPluginContext.environment","ResolvedId.id"] |
| plugin | fs | 5 | 10 | 17 | 143 | 28 | 841.1764705882354 | ["Dirent.path","Dirent.parentPath","Dirent.name","Dirent.isFile","existsSync"] |
| plugin | http | 5 | 10 | 17 | 143 | 28 | 841.1764705882354 | ["ServerResponse.end","ServerResponse.setHeader","ServerResponse.statusCode"] |
| plugin | node:fs | 4 | 10 | 17 | 143 | 28 | 841.1764705882354 | ["readFileSync","existsSync","readdirSync"] |
| plugin | @types/babel__core | 3 | 3 | 17 | 143 | 28 | 841.1764705882354 | ["BabelFileResult.map","transformAsync","BabelFileResult.code"] |
| plugin | picocolors | 3 | 13 | 17 | 143 | 28 | 841.1764705882354 | ["picocolors"] |
| plugin | @types/babel__generator | 2 | 2 | 17 | 143 | 28 | 841.1764705882354 | ["GeneratorResult","GeneratorResult.code"] |
| plugin | @types/module | 2 | 4 | 17 | 143 | 28 | 841.1764705882354 | ["global.NodeJS.Require.resolve"] |
| plugin | crypto | 2 | 2 | 17 | 143 | 28 | 841.1764705882354 | ["Hash.digest","Hash.update"] |
| plugin | lexer | 2 | 2 | 17 | 143 | 28 | 841.1764705882354 | ["init"] |
| plugin | @remix-run/dist | 1 | 2 | 17 | 143 | 28 | 841.1764705882354 | ["sendResponse"] |
| plugin | @types/buffer | 1 | 1 | 17 | 143 | 28 | 841.1764705882354 | ["global.NonSharedBuffer.toString"] |
| plugin | @types/jsesc | 1 | 2 | 17 | 143 | 28 | 841.1764705882354 | ["jsesc"] |
| plugin | @types/kebabCase | 1 | 1 | 17 | 143 | 28 | 841.1764705882354 | ["kebabCase"] |
| plugin | @types/pick | 1 | 1 | 17 | 143 | 28 | 841.1764705882354 | ["pick"] |
| plugin | module-runner | 1 | 1 | 17 | 143 | 28 | 841.1764705882354 | ["ModuleRunner.import"] |
| plugin | node:crypto | 1 | 1 | 17 | 143 | 28 | 841.1764705882354 | ["createHash"] |
| plugin | node:url | 1 | 2 | 17 | 143 | 28 | 841.1764705882354 | [".pathToFileURL"] |
| plugin | url | 1 | 2 | 17 | 143 | 28 | 841.1764705882354 | ["URL.href"] |
| fileStorage | promises | 9 | 12 | 2 | 15 | 6 | 750.0 | [".rename",".unlink",".mkdir",".writeFile",".stat",".mkdtemp",".readFile",".chmod",".rm"] |
| fileStorage | @types/path | 3 | 6 | 2 | 15 | 6 | 750.0 | ["path.PlatformPath.join","path.PlatformPath.dirname"] |
| fileStorage | @types/buffer | 2 | 2 | 2 | 15 | 6 | 750.0 | ["global.BufferConstructor.from","global.Buffer.toString"] |
| fileStorage | fs | 1 | 1 | 2 | 15 | 6 | 750.0 | ["Stats.mode"] |
| fileStorage | node:fs | 1 | 12 | 2 | 15 | 6 | 750.0 | ["promises"] |
| prompts-prompt-base | @types/process | 4 | 20 | 2 | 14 | 6 | 700.0 | ["global.NodeJS.WriteStream","global.NodeJS.ReadStream","global.NodeJS.Process.stdin","global.NodeJS.Process.stdout"] |
| prompts-prompt-base | node:readline | 3 | 20 | 2 | 14 | 6 | 700.0 | [".emitKeypressEvents",".createInterface","node:readline"] |
| prompts-prompt-base | sisteransi | 3 | 15 | 2 | 14 | 6 | 700.0 | ["cursor.show","cursor","beep"] |
| prompts-prompt-base | node:process | 2 | 30 | 2 | 14 | 6 | 700.0 | ["node:process"] |
| prompts-prompt-base | readline | 2 | 10 | 2 | 14 | 6 | 700.0 | ["Key","Interface.close"] |
| prompts-prompt-base | @types/events | 1 | 1 | 2 | 14 | 6 | 700.0 | ["EventEmitter"] |
| restart-with-conditions | @types/process | 9 | 12 | 2 | 13 | 4 | 650.0 | ["global.NodeJS.ProcessEnv","global.NodeJS.Process.off","global.NodeJS.Process.env","global.NodeJS.Process.kill","global.NodeJS.Process.exit","global.NodeJS.Process.argv","global.NodeJS.Process.on","global.NodeJS.Process.pid","global.NodeJS.ProcessEnv.REACT_ROUTER_DEV_RESTARTED"] |
| restart-with-conditions | child_process | 2 | 3 | 2 | 13 | 4 | 650.0 | ["ChildProcess.on","ChildProcess.kill"] |
| restart-with-conditions | node:child_process | 1 | 1 | 2 | 13 | 4 | 650.0 | ["spawn"] |
| restart-with-conditions | node:process | 1 | 9 | 2 | 13 | 4 | 650.0 | ["node:process"] |
| run | @types/process | 2 | 4 | 1 | 6 | 4 | 600.0 | ["global.NodeJS.Process.versions","global.NodeJS.ProcessVersions.node"] |
| run | @types/semver | 2 | 2 | 1 | 6 | 4 | 600.0 | ["semver","lt"] |
| run | node:util | 1 | 1 | 1 | 6 | 4 | 600.0 | ["parseArgs"] |
| run | picocolors | 1 | 1 | 1 | 6 | 4 | 600.0 | ["picocolors"] |
| useJavascript | @babel/lib | 2 | 2 | 1 | 6 | 5 | 600.0 | ["lib"] |
| useJavascript | @types/babel__core | 2 | 3 | 1 | 6 | 5 | 600.0 | ["transformSync","BabelFileResult.code"] |
| useJavascript | prettier | 2 | 2 | 1 | 6 | 5 | 600.0 | ["format","prettier"] |
| arcTableSessionStorage | @architect/tables | 3 | 5 | 1 | 5 | 2 | 500.0 | ["ArcTable.put","ArcTable.get","ArcTable.delete"] |
| arcTableSessionStorage | @architect/functions | 2 | 2 | 1 | 5 | 2 | 500.0 | ["functions","tables"] |
| is-react-router-repo | @types/path | 3 | 3 | 1 | 5 | 3 | 500.0 | ["path.PlatformPath.dirname","path.PlatformPath.basename","path.PlatformPath.resolve"] |
| is-react-router-repo | @types/module | 1 | 1 | 1 | 5 | 3 | 500.0 | ["global.NodeJS.Require.resolve"] |
| is-react-router-repo | dist | 1 | 3 | 1 | 5 | 3 | 500.0 | ["dist"] |
| load-dotenv | node | 3 | 3 | 1 | 5 | 2 | 500.0 | ["loadEnv","UserConfig.envDir","UserConfig"] |
| load-dotenv | @types/process | 2 | 7 | 1 | 5 | 2 | 500.0 | ["global.NodeJS.Process.env","global.NodeJS.ProcessEnv.key"] |
| react-router-fs-routes | @types/path | 2 | 2 | 1 | 5 | 3 | 500.0 | ["path.PlatformPath.resolve","path.PlatformPath.relative"] |
| react-router-fs-routes | node:fs | 2 | 2 | 1 | 5 | 3 | 500.0 | ["node:fs",".existsSync"] |
| react-router-fs-routes | node:path | 1 | 2 | 1 | 5 | 3 | 500.0 | ["node:path"] |
| resolve-file-url | @types/path | 4 | 6 | 1 | 5 | 2 | 500.0 | ["path.PlatformPath.join","path.PlatformPath.relative","path.PlatformPath.isAbsolute","path.PlatformPath.posix"] |
| resolve-file-url | node | 1 | 3 | 1 | 5 | 2 | 500.0 | ["normalizePath"] |
| vite-runner | node | 9 | 9 | 2 | 10 | 3 | 500.0 | ["ViteDevServer.close","ViteDevServer.environments","Logger","RunnableDevEnvironment.runner","createRunnableDevEnvironment","isRunnableDevEnvironment","createServer","ViteDevServer","RunnableDevEnvironment"] |
| vite-runner | module-runner | 1 | 1 | 2 | 10 | 3 | 500.0 | ["ModuleRunner"] |
| node-adapter | http | 6 | 6 | 2 | 9 | 3 | 450.0 | ["ServerResponse","IncomingMessage","ServerResponse.end","ServerResponse.statusCode","ServerResponse.setHeader"] |
| node-adapter | node | 4 | 6 | 2 | 9 | 3 | 450.0 | ["Connect.IncomingMessage","Connect.IncomingMessage.url","Connect.IncomingMessage.originalUrl"] |
| node-adapter | @remix-run/dist | 1 | 1 | 2 | 9 | 3 | 450.0 | ["createRequest"] |
| prompts-text | sisteransi | 7 | 35 | 2 | 8 | 2 | 400.0 | ["cursor.move","cursor.restore","cursor.save","erase.line","cursor.to","erase","cursor.down"] |
| prompts-text | readline | 1 | 5 | 2 | 8 | 2 | 400.0 | ["Key"] |
| workersKVStorage | @cloudflare/workers-types | 4 | 6 | 1 | 4 | 1 | 400.0 | ["KVNamespace.put","Crypto.getRandomValues","KVNamespace.delete","KVNamespace.get"] |
| react-router-cloudflare | @cloudflare/workers-types | 26 | 34 | 6 | 22 | 2 | 366.6666666666667 | ["KVNamespace.put","Crypto.getRandomValues","KVNamespace.delete","KVNamespace.get","Response","EventContext","CfProperties","Request","CacheStorage","IncomingRequestCfProperties","Request.clone","Headers.delete","Request.headers","EventContext.request","Response.status","EventContext.env","Request.url","Console.error","Response.body","EventContext.waitUntil","EventContext.passThroughOnException","Request.cf"] |
| worker | @cloudflare/workers-types | 22 | 28 | 5 | 18 | 2 | 360.0 | ["Request.clone","Headers.delete","Request.headers","Response","EventContext","EventContext.request","Response.status","EventContext.env","Request.url","Console.error","Response.body","CfProperties","Request","CacheStorage","IncomingRequestCfProperties","EventContext.waitUntil","EventContext.passThroughOnException","Request.cf"] |
| react-router-node | promises | 9 | 12 | 7 | 23 | 10 | 328.5714285714286 | [".rename",".unlink",".mkdir",".writeFile",".stat",".mkdtemp",".readFile",".chmod",".rm"] |
| react-router-node | @types/stream | 7 | 8 | 7 | 23 | 10 | 328.5714285714286 | ["Stream.Readable","Stream.Writable.end","Stream.Writable","Stream.Writable.write"] |
| react-router-node | @types/buffer | 4 | 4 | 7 | 23 | 10 | 328.5714285714286 | ["global.Buffer.toString","global.BufferConstructor.concat","global.BufferConstructor.from"] |
| react-router-node | @types/path | 2 | 5 | 7 | 23 | 10 | 328.5714285714286 | ["path.PlatformPath.join","path.PlatformPath.dirname"] |
| react-router-node | @remix-run/dist | 1 | 1 | 7 | 23 | 10 | 328.5714285714286 | ["createRequestListener"] |
| react-router-node | @remix-run/fetch-handler | 1 | 2 | 7 | 23 | 10 | 328.5714285714286 | ["ClientAddress"] |
| react-router-node | fs | 1 | 1 | 7 | 23 | 10 | 328.5714285714286 | ["Stats.mode"] |
| react-router-node | http | 1 | 1 | 7 | 23 | 10 | 328.5714285714286 | ["RequestListener"] |
| react-router-node | node:fs | 1 | 12 | 7 | 23 | 10 | 328.5714285714286 | ["promises"] |
| has-rsc-plugin | node | 3 | 3 | 1 | 3 | 2 | 300.0 | ["resolveConfig","Plugin.name","ResolvedConfig.plugins"] |
| profiler | inspector | 4 | 6 | 3 | 9 | 6 | 300.0 | ["Session","Session.connect","Session.post"] |
| profiler | node:fs | 2 | 2 | 3 | 9 | 6 | 300.0 | [".writeFileSync","node:fs"] |
| profiler | @types/path | 1 | 1 | 3 | 9 | 6 | 300.0 | ["path.PlatformPath.resolve"] |
| profiler | node:inspector | 1 | 1 | 3 | 9 | 6 | 300.0 | [".Session"] |
| profiler | node:path | 1 | 1 | 3 | 9 | 6 | 300.0 | ["node:path"] |
| profiler | picocolors | 1 | 3 | 3 | 9 | 6 | 300.0 | ["picocolors"] |
| resolve-relative-route-file-path | @types/path | 1 | 1 | 1 | 3 | 3 | 300.0 | ["path.PlatformPath.resolve"] |
| resolve-relative-route-file-path | dist | 1 | 1 | 1 | 3 | 3 | 300.0 | ["dist"] |
| resolve-relative-route-file-path | node | 1 | 1 | 1 | 3 | 3 | 300.0 | ["normalizePath"] |
| validate-plugin-order | node | 3 | 3 | 1 | 3 | 1 | 300.0 | ["ResolvedConfig.plugins","Plugin.name","Plugin"] |
| dev | node | 9 | 14 | 5 | 14 | 4 | 280.0 | ["Plugin.name","ViteDevServer.printUrls","Logger.info","ResolvedConfig.logger","createServer","ViteDevServer.listen","ViteDevServer.bindCLIShortcuts","ResolvedConfig.plugins","ViteDevServer.config"] |
| dev | @types/process | 4 | 5 | 5 | 14 | 4 | 280.0 | ["global.NodeJS.Process.exit","global.NodeJS.ProcessEnv.IS_RR_BUILD_REQUEST","global.NodeJS.Process.env","global.NodeJS.ProcessEnv.hasOwnProperty"] |
| dev | picocolors | 1 | 1 | 5 | 14 | 4 | 280.0 | ["picocolors"] |
| styles | @babel/lib | 5 | 7 | 4 | 11 | 5 | 275.0 | ["VariableDeclarator.id","VariableDeclarator.init","VariableDeclaration.declarations","Identifier.name","StringLiteral.value"] |
| styles | @types/babel__traverse | 2 | 2 | 4 | 11 | 5 | 275.0 | ["NodePath.node","NodePath.stop"] |
| styles | @types/path | 2 | 3 | 4 | 11 | 5 | 275.0 | ["path.PlatformPath.relative","path.PlatformPath.resolve"] |
| styles | @types/process | 1 | 1 | 4 | 11 | 5 | 275.0 | ["global.NodeJS.Process.cwd"] |
| styles | node | 1 | 2 | 4 | 11 | 5 | 275.0 | ["ViteDevServer"] |
| prerender | node | 7 | 7 | 7 | 19 | 7 | 271.42857142857144 | ["HttpServer.address","PreviewServer.httpServer","PreviewServer","PreviewServer.resolvedUrls","ResolvedConfig.root","PreviewServer.close","Plugin"] |
| prerender | @types/path | 3 | 3 | 7 | 19 | 7 | 271.42857142857144 | ["path.PlatformPath.relative","path.PlatformPath.join","path.PlatformPath.dirname"] |
| prerender | net | 3 | 6 | 7 | 19 | 7 | 271.42857142857144 | ["AddressInfo.address","AddressInfo.port","AddressInfo.family"] |
| prerender | @types/process | 2 | 6 | 7 | 19 | 7 | 271.42857142857144 | ["global.NodeJS.Process.env","global.NodeJS.ProcessEnv.IS_RR_BUILD_REQUEST"] |
| prerender | promises | 2 | 2 | 7 | 19 | 7 | 271.42857142857144 | ["writeFile","mkdir"] |
| prerender | node:path | 1 | 3 | 7 | 19 | 7 | 271.42857142857144 | ["node:path"] |
| prerender | p-map | 1 | 1 | 7 | 19 | 7 | 271.42857142857144 | ["p-map"] |
| commands | @types/path | 3 | 9 | 5 | 13 | 9 | 260.0 | ["path.PlatformPath.dirname","path.PlatformPath.relative","path.PlatformPath.resolve"] |
| commands | dist | 2 | 2 | 5 | 13 | 9 | 260.0 | ["PackageJson.dependencies","readPackageJSON"] |
| commands | picocolors | 2 | 5 | 5 | 13 | 9 | 260.0 | ["picocolors"] |
| commands | promises | 2 | 2 | 5 | 13 | 9 | 260.0 | ["copyFile","writeFile"] |
| commands | @types/module | 1 | 1 | 5 | 13 | 9 | 260.0 | ["global.NodeJS.Require.resolve"] |
| commands | @types/process | 1 | 1 | 5 | 13 | 9 | 260.0 | ["global.NodeJS.Process.exit"] |
| commands | exit-hook | 1 | 1 | 5 | 13 | 9 | 260.0 | ["exit-hook"] |
| commands | node | 1 | 1 | 5 | 13 | 9 | 260.0 | ["createLogger"] |
| commands | node:fs | 1 | 1 | 5 | 13 | 9 | 260.0 | ["existsSync"] |
| prompts-multi-select | sisteransi | 4 | 20 | 2 | 5 | 2 | 250.0 | ["erase.line","erase","cursor.hide","cursor.to"] |
| prompts-multi-select | readline | 1 | 5 | 2 | 5 | 2 | 250.0 | ["Key"] |
| react-router-architect | @types/api-gateway-proxy | 5 | 5 | 4 | 10 | 4 | 250.0 | ["APIGatewayEventRequestContextV2","APIGatewayProxyEventV2","APIGatewayProxyResultV2"] |
| react-router-architect | @architect/tables | 3 | 5 | 4 | 10 | 4 | 250.0 | ["ArcTable.put","ArcTable.get","ArcTable.delete"] |
| react-router-architect | @architect/functions | 2 | 2 | 4 | 10 | 4 | 250.0 | ["functions","tables"] |
| react-router-architect | @types/handler | 2 | 2 | 4 | 10 | 4 | 250.0 | ["Callback","Context"] |
| config | @types/path | 8 | 19 | 14 | 33 | 16 | 235.71428571428572 | ["path.PlatformPath.dirname","path.PlatformPath.relative","path.PlatformPath.normalize","path.PlatformPath.resolve","path.PlatformPath.join"] |
| config | dist | 8 | 25 | 14 | 33 | 16 | 235.71428571428572 | ["dist","readPackageJSON","PackageJson.dependencies","updatePackage","sortPackage"] |
| config | chokidar | 5 | 6 | 14 | 33 | 16 | 235.71428571428572 | ["FSWatcher.on","FSWatcher.add","_default.watch","chokidar","FSWatcher.unwatch"] |
| config | node | 5 | 8 | 14 | 33 | 16 | 235.71428571428572 | ["ViteDevServer.close","EnvironmentModuleGraph.getModuleById","EnvironmentModuleGraph.invalidateAll","RunnableDevEnvironment.moduleGraph","createLogger"] |
| config | @types/process | 3 | 3 | 14 | 33 | 16 | 235.71428571428572 | ["global.NodeJS.Process.env","global.NodeJS.Process.cwd","global.NodeJS.ProcessEnv.REACT_ROUTER_ROOT"] |
| config | @types/module | 2 | 2 | 14 | 33 | 16 | 235.71428571428572 | ["global.NodeJS.Require.resolve"] |
| config | fs | 2 | 2 | 14 | 33 | 16 | 235.71428571428572 | ["Stats.isDirectory","Stats.isFile"] |
| config | node:fs | 2 | 2 | 14 | 33 | 16 | 235.71428571428572 | ["node:fs",".statSync"] |
| config | @types/isEqual | 1 | 2 | 14 | 33 | 16 | 235.71428571428572 | ["isEqual"] |
| config | @types/pick | 1 | 1 | 14 | 33 | 16 | 235.71428571428572 | ["pick"] |
| config | module-runner | 1 | 1 | 14 | 33 | 16 | 235.71428571428572 | ["ModuleRunner.clearCache"] |
| config | node:child_process | 1 | 1 | 14 | 33 | 16 | 235.71428571428572 | ["execSync"] |
| config | picocolors | 1 | 1 | 14 | 33 | 16 | 235.71428571428572 | ["picocolors"] |
| loading-indicator | @types/process | 2 | 2 | 1 | 2 | 1 | 200.0 | ["global.NodeJS.ReadStream","global.NodeJS.WriteStream"] |
| optimize-deps-entries | dist | 1 | 1 | 1 | 2 | 2 | 200.0 | ["escapePath"] |
| optimize-deps-entries | node | 1 | 1 | 1 | 2 | 2 | 200.0 | ["normalizePath"] |
| prompts-select | sisteransi | 4 | 20 | 3 | 6 | 3 | 200.0 | ["erase.line","cursor.to","cursor.hide","erase"] |
| prompts-select | @types/timers | 1 | 5 | 3 | 6 | 3 | 200.0 | ["global.NodeJS.Timeout"] |
| prompts-select | readline | 1 | 5 | 3 | 6 | 3 | 200.0 | ["Key"] |
| virtual-route-config | @types/path | 1 | 1 | 1 | 2 | 2 | 200.0 | ["path.PlatformPath.resolve"] |
| virtual-route-config | dist | 1 | 1 | 1 | 2 | 2 | 200.0 | ["dist"] |
| prompts-confirm | sisteransi | 4 | 20 | 3 | 5 | 2 | 166.66666666666669 | ["erase.line","erase","cursor.hide","cursor.to"] |
| prompts-confirm | readline | 1 | 5 | 3 | 5 | 2 | 166.66666666666669 | ["Key"] |
| react-router-express | @types/express | 5 | 5 | 3 | 5 | 3 | 166.66666666666669 | ["e.Response","e.Request","e.NextFunction"] |
| react-router-express | @types/express-serve-static-core | 2 | 2 | 3 | 5 | 3 | 166.66666666666669 | ["ParamsDictionary"] |
| react-router-express | @types/qs | 2 | 2 | 3 | 5 | 3 | 166.66666666666669 | ["QueryString.ParsedQs"] |
| create-react-router | @types/process | 2 | 10 | 2 | 3 | 2 | 150.0 | ["global.NodeJS.WriteStream","global.NodeJS.ReadStream"] |
| create-react-router | node:process | 1 | 20 | 2 | 3 | 2 | 150.0 | ["node:process"] |
| normalizeSlashes | @types/path | 4 | 4 | 2 | 3 | 2 | 150.0 | ["path.PlatformPath.win32","path.PlatformPath.sep"] |
| normalizeSlashes | node:path | 2 | 2 | 2 | 3 | 2 | 150.0 | ["node:path"] |
| stream | @types/stream | 7 | 8 | 4 | 6 | 3 | 150.0 | ["Stream.Writable.end","Stream.Writable","Stream.Writable.write","Stream.Readable"] |
| stream | @types/buffer | 2 | 2 | 4 | 6 | 3 | 150.0 | ["global.Buffer.toString","global.BufferConstructor.concat"] |
| routes | dist | 31 | 97 | 19 | 28 | 4 | 147.3684210526316 | ["resolve","BaseSchema","LazySchema","optional","ObjectSchema","pipe","SchemaWithPipe","CustomSchema","ArraySchema","array","BooleanSchema","object","lazy","string","BaseIssue","boolean","StringSchema","notValue","OptionalSchema","NotValueAction","custom","CustomIssue","normalize","isAbsolute","relative","flatten","safeParse"] |
| routes | @types/pick | 3 | 3 | 19 | 28 | 4 | 147.3684210526316 | ["pick"] |
| route-chunks | @babel/lib | 33 | 63 | 13 | 19 | 3 | 146.15384615384616 | ["isExportNamedDeclaration","ExportNamedDeclaration.specifiers","isFunctionDeclaration","File.program","isClassDeclaration","VariableDeclaration.declarations","ImportDeclaration.specifiers","isExportAllDeclaration","isVariableDeclaration","Identifier.name","isNodesEquivalent","isExportDeclaration","Program.body","ExportNamedDeclaration.declaration","isExportDefaultDeclaration","isImportDeclaration","File"] |
| route-chunks | @types/babel__generator | 6 | 6 | 13 | 19 | 3 | 146.15384615384616 | ["GeneratorResult","GeneratorOptions"] |
| babel | @types/babel__generator | 2 | 3 | 3 | 4 | 2 | 133.33333333333334 | ["generate","babel__generator"] |
| babel | @types/babel__traverse | 2 | 2 | 3 | 4 | 2 | 133.33333333333334 | ["babel__traverse","traverse"] |
| typegen | promises | 4 | 4 | 3 | 4 | 3 | 133.33333333333334 | [".rm","promises"] |
| typegen | dist | 2 | 2 | 3 | 4 | 3 | 133.33333333333334 | ["join"] |
| typegen | node | 1 | 1 | 3 | 4 | 3 | 133.33333333333334 | ["Logger"] |
| server | @types/express | 21 | 25 | 43 | 56 | 15 | 130.2325581395349 | ["e.Request.socket","e.Request.headers","e.Request","e.Request.app","e.Request.originalUrl","e.Request.method","e.Response","e.Response.on","e.Request.hostname","e.Request.get","e.Response.status","e.Response.statusMessage","e.Response.append","e.Response.flushHeaders","e.Response.end","e.NextFunction"] |
| server | @types/api-gateway-proxy | 19 | 24 | 43 | 56 | 15 | 130.2325581395349 | ["APIGatewayEventRequestContextV2","APIGatewayProxyEventV2","APIGatewayProxyStructuredResultV2","APIGatewayProxyEventV2.isBase64Encoded","APIGatewayProxyEventV2.rawPath","APIGatewayEventRequestContextV2.domainName","APIGatewayProxyEventHeaders.host","APIGatewayProxyEventV2.body","APIGatewayEventRequestContextV2.http","APIGatewayProxyEventV2.rawQueryString","APIGatewayProxyEventV2.headers","APIGatewayProxyEventV2.requestContext","APIGatewayProxyEventV2.cookies","APIGatewayProxyEventHeaders","APIGatewayProxyResultV2"] |
| server | @types/react | 8 | 40 | 43 | 56 | 15 | 130.2325581395349 | ["React.Fragment","React.createElement","React.ReactElement","AwaitedReactNode","React.ReactNode","React.ReactPortal","React.ComponentClass","React.FunctionComponent"] |
| server | async_hooks | 5 | 5 | 43 | 56 | 15 | 130.2325581395349 | ["AsyncLocalStorage.getStore","AsyncLocalStorage.run"] |
| server | @types/express-serve-static-core | 4 | 4 | 43 | 56 | 15 | 130.2325581395349 | ["Application.get","ParamsDictionary"] |
| server | @types/buffer | 3 | 3 | 43 | 56 | 15 | 130.2325581395349 | ["global.BufferConstructor.from","global.Buffer.toString"] |
| server | @types/qs | 3 | 3 | 43 | 56 | 15 | 130.2325581395349 | ["QueryString.ParsedQs"] |
| server | @types/client | 2 | 2 | 43 | 56 | 15 | 130.2325581395349 | ["ReactFormState"] |
| server | @types/handler | 2 | 2 | 43 | 56 | 15 | 130.2325581395349 | ["Callback","Context"] |
| server | @types/process | 2 | 2 | 43 | 56 | 15 | 130.2325581395349 | ["global.NodeJS.ProcessEnv.ARC_SANDBOX","global.NodeJS.Process.env"] |
| server | http | 2 | 2 | 43 | 56 | 15 | 130.2325581395349 | ["IncomingHttpHeaders","RequestListener"] |
| server | @remix-run/dist | 1 | 1 | 43 | 56 | 15 | 130.2325581395349 | ["createRequestListener"] |
| server | @remix-run/fetch-handler | 1 | 2 | 43 | 56 | 15 | 130.2325581395349 | ["ClientAddress"] |
| server | net | 1 | 1 | 43 | 56 | 15 | 130.2325581395349 | ["Socket.remoteAddress"] |
| flatRoutes | @types/path | 8 | 18 | 13 | 15 | 5 | 115.38461538461539 | ["path.PlatformPath.win32","path.PlatformPath.sep","path.PlatformPath.join","path.PlatformPath.posix","path.PlatformPath.relative","path.PlatformPath.dirname","path.PlatformPath.extname"] |
| flatRoutes | fs | 3 | 3 | 13 | 15 | 5 | 115.38461538461539 | ["Dirent.isDirectory","Dirent.isFile","Dirent.name"] |
| flatRoutes | node:fs | 3 | 4 | 13 | 15 | 5 | 115.38461538461539 | [".existsSync","node:fs",".readdirSync"] |
| flatRoutes | node:path | 3 | 13 | 13 | 15 | 5 | 115.38461538461539 | ["node:path"] |
| flatRoutes | esm | 1 | 1 | 13 | 15 | 5 | 115.38461538461539 | ["makeRe"] |
| cookies | dist | 7 | 27 | 6 | 6 | 1 | 100.0 | ["parse","serialize","Cookies.name","CookieStringifyOptions","CookieParseOptions","CookieSerializeOptions"] |
| copy-template | node:url | 2 | 2 | 2 | 2 | 1 | 100.0 | ["node:url",".fileURLToPath"] |
| detectPackageManager | @types/process | 1 | 1 | 1 | 1 | 1 | 100.0 | ["global.NodeJS.Process.env"] |
| has-dependency | @types/module | 1 | 1 | 1 | 1 | 1 | 100.0 | ["global.NodeJS.Require.resolve"] |
| route-discovery | @types/react | 7 | 10 | 8 | 6 | 1 | 75.0 | ["React.useLayoutEffect","React.startTransition","React.useState","React.useEffect","React.RefObject.current","React.useRef"] |
| virtual-route-modules | @types/babel__generator | 2 | 2 | 4 | 3 | 2 | 75.0 | ["GeneratorResult"] |
| virtual-route-modules | lexer | 2 | 2 | 4 | 3 | 2 | 75.0 | ["parse","init"] |
| matcher-route-pattern | @remix-run/match | 2 | 40 | 3 | 2 | 2 | 66.66666666666667 | ["createMultiMatcher","MultiMatcher.add"] |
| build | node | 5 | 6 | 8 | 5 | 2 | 62.5 | ["ResolvedConfig.plugins","ViteBuilder.buildApp","ViteBuilder.config","Plugin.name","createBuilder"] |
| generate | dist | 3 | 3 | 4 | 2 | 2 | 50.0 | ["join"] |
| generate | @types/babel__generator | 1 | 3 | 4 | 2 | 2 | 50.0 | ["GeneratorResult.code"] |
| sessions | dist | 6 | 52 | 11 | 5 | 1 | 45.45454545454546 | ["CookieParseOptions","CookieStringifyOptions","CookieSerializeOptions","CookieSerializeOptions.maxAge","CookieSerializeOptions.expires"] |
| context | @types/react | 39 | 164 | 28 | 11 | 1 | 39.285714285714285 | ["React.createContext","React.Context","React.useContext","React.ReactPortal","AwaitedReactNode","React.ReactNode","React.ReactElement","React.FunctionComponentElement","React.Context.Provider","React.ProviderProps","React.createElement"] |
| utils | @types/process | 7 | 9 | 160 | 30 | 12 | 18.75 | ["global.NodeJS.WriteStream","global.NodeJS.Process.stderr","global.NodeJS.Process.env","global.NodeJS.Process.stdout","global.NodeJS.ProcessEnv.TERM"] |
| utils | @types/react | 7 | 30 | 160 | 30 | 12 | 18.75 | ["React.FunctionComponent","React.ComponentClass","React.ReactNode","React.createElement"] |
| utils | node:fs | 6 | 6 | 160 | 30 | 12 | 18.75 | ["node:fs",".promises"] |
| utils | sisteransi | 5 | 6 | 160 | 30 | 12 | 18.75 | ["cursor","cursor.to","erase.line","erase","erase.lines"] |
| utils | node:process | 4 | 8 | 160 | 30 | 12 | 18.75 | ["node:process"] |
| utils | promises | 4 | 4 | 160 | 30 | 12 | 18.75 | [".stat","readdir",".mkdir"] |
| utils | readline | 4 | 26 | 160 | 30 | 12 | 18.75 | ["Key.name","Key","Key.ctrl","Key.meta"] |
| utils | node:path | 3 | 7 | 160 | 30 | 12 | 18.75 | ["node:path"] |
| utils | @types/path | 2 | 5 | 160 | 30 | 12 | 18.75 | ["path.PlatformPath.sep"] |
| utils | fs | 2 | 2 | 160 | 30 | 12 | 18.75 | ["Stats.isFile","Stats.isDirectory"] |
| utils | picocolors | 1 | 39 | 160 | 30 | 12 | 18.75 | ["picocolors"] |
| utils | types | 1 | 2 | 160 | 30 | 12 | 18.75 | ["Formatter"] |
| react-router | @types/react | 45 | 116 | 193 | 28 | 4 | 14.507772020725387 | ["React.FunctionComponentElement","React.Context.Provider","React.ProviderProps","React.createElement","React.ReactElement","AwaitedReactNode","React.ReactNode","React.ReactPortal","React.ComponentClass","React.FunctionComponent","React.Fragment","React.Context","React.createContext","React.useEffect","React.RefObject.current","React.useLayoutEffect","React.useRef","React.startTransition","React.useState"] |
| react-router | dist | 7 | 27 | 193 | 28 | 4 | 14.507772020725387 | ["parse","serialize","Cookies.name","CookieParseOptions","CookieSerializeOptions","CookieStringifyOptions"] |
| react-router | async_hooks | 5 | 5 | 193 | 28 | 4 | 14.507772020725387 | ["AsyncLocalStorage.run","AsyncLocalStorage.getStore"] |
| react-router | @types/client | 2 | 2 | 193 | 28 | 4 | 14.507772020725387 | ["ReactFormState"] |
| routeModules | @types/react | 12 | 134 | 21 | 3 | 1 | 14.285714285714285 | ["React.FunctionComponent","React.ReactElement","React.ComponentClass"] |
| dom-export | @types/client | 2 | 2 | 8 | 1 | 1 | 12.5 | ["ReactFormState"] |
| fog-of-war | @types/react | 1 | 1 | 13 | 1 | 1 | 7.6923076923076925 | ["React.useEffect"] |

### 3.5 TypeScript Charts


![Typescript_Top_external_modules_by_elements_above_threshold](./Typescript_Top_external_modules_by_elements_above_threshold.svg)

![Typescript_Top_external_modules_by_elements_others_drilldown](./Typescript_Top_external_modules_by_elements_others_drilldown.svg)

![Typescript_Top_external_modules_by_modules_above_threshold](./Typescript_Top_external_modules_by_modules_above_threshold.svg)

![Typescript_Top_external_namespaces_by_elements_above_threshold](./Typescript_Top_external_namespaces_by_elements_above_threshold.svg)

![Typescript_Top_external_namespaces_by_modules_above_threshold](./Typescript_Top_external_namespaces_by_modules_above_threshold.svg)

![Typescript_Most_spread_modules_by_declarations_above_threshold](./Typescript_Most_spread_modules_by_declarations_above_threshold.svg)

![Typescript_Most_spread_modules_by_modules_above_threshold](./Typescript_Most_spread_modules_by_modules_above_threshold.svg)

![Typescript_Most_spread_namespaces_by_declarations_above_threshold](./Typescript_Most_spread_namespaces_by_declarations_above_threshold.svg)

![Typescript_Most_spread_namespaces_by_modules_above_threshold](./Typescript_Most_spread_namespaces_by_modules_above_threshold.svg)

---

## 4. Package Management

### 4.1 Maven POM Declared Dependencies

Java dependencies declared in Maven `pom.xml` files.



### 4.2 package.json Declared Dependencies

Node.js dependencies declared in `package.json` files, ranked by occurrence across repository packages.

| dependencyName | usingPackageCount | dependencyVersionCount | packageNameExamples | dependencyVersionExamples | packageDirectory |
| --- | --- | --- | --- | --- | --- |
| react-router | 23 | 0 | ["@playground/split-route-modules","@playground/perf-routes","@playground/rsc-vite","@playground/split-route-modules-spa","integration-rsc-vite-framework","integration-vite-8-template","integration-vite-plugin-cloudflare-template","integration-rsc-vite","integration-vite-7-template"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/split-route-modules","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/performance","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/split-route-modules-spa"] |
| react-dom | 22 | 0 | ["@playground/split-route-modules","@playground/perf-routes","@playground/rsc-vite","@playground/split-route-modules-spa","integration-rsc-vite-framework","integration-vite-8-template","integration-vite-plugin-cloudflare-template","integration-rsc-vite","integration-vite-7-template"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/split-route-modules","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/performance","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/split-route-modules-spa"] |
| react | 22 | 0 | ["@playground/split-route-modules","@playground/perf-routes","@playground/rsc-vite","@playground/split-route-modules-spa","integration-rsc-vite-framework","integration-vite-8-template","integration-vite-plugin-cloudflare-template","integration-rsc-vite","integration-vite-7-template"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/split-route-modules","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/performance","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/split-route-modules-spa"] |
| isbot | 17 | 0 | ["@playground/split-route-modules","@playground/perf-routes","@playground/split-route-modules-spa","integration-vite-8-template","integration-vite-plugin-cloudflare-template","integration-vite-7-template","integration","@playground/middleware","@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/split-route-modules","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/performance","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/split-route-modules-spa","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-8-template"] |
| @react-router/node | 17 | 0 | ["@playground/split-route-modules","@playground/perf-routes","@playground/split-route-modules-spa","integration-vite-8-template","integration-vite-7-template","integration","@playground/middleware","@react-router/express","@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/split-route-modules","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/performance","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/split-route-modules-spa","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-8-template"] |
| express | 13 | 0 | ["@playground/rsc-vite","integration-rsc-vite-framework","integration-vite-8-template","integration-vite-plugin-cloudflare-template","integration-rsc-vite","integration-vite-7-template","integration","@playground/middleware","@react-router/serve"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/rsc-vite-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-8-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-plugin-cloudflare-template"] |
| @react-router/serve | 9 | 0 | ["@playground/split-route-modules","@playground/perf-routes","integration-rsc-vite-framework","integration-vite-8-template","integration-vite-7-template","@playground/framework","@playground/framework-vite-7"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/split-route-modules","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/performance","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/rsc-vite-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-8-template"] |
| @remix-run/node-fetch-server | 8 | 0 | ["@playground/rsc-vite","integration-rsc-vite-framework","integration-rsc-vite","@react-router/dev","@react-router/serve","@react-router/node","@playground/rsc-vite-7-framework","@playground/rsc-vite-framework"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/rsc-vite-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| compression | 8 | 0 | ["@playground/rsc-vite","integration-rsc-vite-framework","integration-rsc-vite","@playground/middleware","@react-router/serve","@playground/framework-express","@playground/rsc-vite-7-framework","@playground/rsc-vite-framework"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/rsc-vite-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/middleware"] |
| react-server-dom-webpack | 6 | 0 | ["@playground/rsc-vite","integration-rsc-vite-framework","integration-rsc-vite","integration","@playground/rsc-vite-7-framework","@playground/rsc-vite-framework"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/rsc-vite-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| @react-router/express | 6 | 0 | ["integration-vite-8-template","integration-vite-7-template","integration","@playground/middleware","@react-router/serve","@playground/framework-express"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-8-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-7-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/middleware"] |
| serialize-javascript | 5 | 0 | ["integration-vite-8-template","integration-vite-plugin-cloudflare-template","integration-vite-7-template","integration","@playground/vite-plugin-cloudflare"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-8-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-plugin-cloudflare-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-7-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| semver | 4 | 0 | ["integration","@react-router/dev","create-react-router","react-router-scripts"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/create-react-router","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/scripts"] |
| @vanilla-extract/vite-plugin | 3 | 0 | ["integration-vite-8-template","integration-vite-7-template","integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-8-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-7-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| @vanilla-extract/css | 3 | 0 | ["integration-vite-8-template","integration-vite-7-template","integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-8-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/vite-7-template","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| morgan | 3 | 0 | ["@playground/middleware","@react-router/serve","@playground/framework-express"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/middleware","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-serve","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/framework-express"] |
| picocolors | 3 | 0 | ["@react-router/dev","create-react-router","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/create-react-router","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| cross-env | 2 | 0 | ["integration-rsc-vite","@playground/middleware"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration/helpers/rsc-vite","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/middleware"] |
| @playwright/test | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| typescript | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| dedent | 2 | 0 | ["integration","@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| vite | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| prettier | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| pathe | 2 | 0 | ["integration","@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| @mdx-js/rollup | 2 | 0 | ["integration","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| @babel/core | 2 | 0 | ["@react-router/dev","@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| remix-utils | 2 | 0 | ["@playground/rsc-vite-7-framework","@playground/rsc-vite-framework"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/rsc-vite-7-framework","/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/playground/rsc-vite-framework"] |
| @types/wait-on | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| @types/shelljs | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| @types/semver | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| shelljs | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| @types/dedent | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| strip-ansi | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| cheerio | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| @types/express | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| @types/cross-spawn | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| postcss | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| execa | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| @react-router/dev | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| get-port | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| @types/node | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| vite-env-only | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| vite-tsconfig-paths | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| wait-on | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| strip-indent | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| postcss-import | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| type-fest | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| cross-spawn | 1 | 0 | ["integration"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/integration"] |
| @babel/parser | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| tinyglobby | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| es-module-lexer | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| valibot | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| jsesc | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| react-refresh | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| @babel/generator | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| signal-exit | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| chokidar | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| babel-dead-code-elimination | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| pkg-types | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| @babel/traverse | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| lodash | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| exit-hook | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| @babel/types | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| p-map | 1 | 0 | ["@react-router/dev"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-dev"] |
| cookie-es | 1 | 0 | ["react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router"] |
| @remix-run/route-pattern | 1 | 0 | ["react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router"] |
| @architect/functions | 1 | 0 | ["@react-router/architect"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-architect"] |
| @types/aws-lambda | 1 | 0 | ["@react-router/architect"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-architect"] |
| source-map-support | 1 | 0 | ["@react-router/serve"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-serve"] |
| sort-package-json | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/create-react-router"] |
| log-update | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/create-react-router"] |
| tar-fs | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/create-react-router"] |
| sisteransi | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/create-react-router"] |
| gunzip-maybe | 1 | 0 | ["create-react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/create-react-router"] |
| not-react-router | 1 | 0 | [] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/create-react-router/__tests__/fixtures/basic"] |
| minimatch | 1 | 0 | ["@react-router/fs-routes"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/packages/react-router-fs-routes"] |
| eslint-plugin-import | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| @types/jsdom | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| dox | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| eslint-plugin-jsdoc | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| prompts | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| eslint-plugin-jest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| fast-glob | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| babel-plugin-dev-expression | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| typedoc | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| eslint-plugin-jsx-a11y | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| eslint-plugin-react | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| jest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| @babel/preset-env | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| @types/react-test-renderer | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| @babel/preset-react | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| @types/react | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| @babel/preset-typescript | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| eslint-plugin-flowtype | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| @types/react-dom | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| @typescript-eslint/parser | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| vitest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| @types/jest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| jsdom | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| eslint-plugin-react-hooks | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| eslint | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| eslint-config-react-app | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| babel-jest | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| @eslint/compat | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| globals | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| @typescript-eslint/eslint-plugin | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| jest-environment-jsdom | 1 | 0 | ["@remix-run/react-router"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5"] |
| match-sorter | 1 | 0 | [] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/tutorials/address-book"] |
| tiny-invariant | 1 | 0 | [] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/tutorials/address-book"] |
| sort-by | 1 | 0 | [] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/tutorials/address-book"] |
| @octokit/request | 1 | 0 | ["react-router-scripts"] | [] | ["/home/runner/work/code-graph-analysis-examples/code-graph-analysis-examples/temp/react-router-8.5.5/./source/react-router-8.5.5/scripts"] |

---

## 5. SCIP External Dependencies

Language-agnostic external dependency analysis based on SCIP index data. Groups by external artifact (`module` property). Applicable to any language with a SCIP indexer.

### 5.1 Most Used External Artifacts

External artifacts ranked by the number of distinct internal caller modules.



#### 5.1.1 Most Used External Artifacts - Excluding Tests



#### 5.1.2 Most Used External Artifacts - Normalized Names

Groups by `packageId` (slashes replaced with dots) instead of `module`. Resolves ambiguous single-segment names such as `core` → `reactor.core`.



### 5.2 Most Spread External Artifacts

External artifacts referenced from the highest number of distinct internal artifacts. High spread is a candidate for an Anti-Corruption Layer.



#### 5.2.1 Most Spread External Artifacts - Excluding Tests



#### 5.2.2 Most Spread External Artifacts - Normalized Names



### 5.3 External Artifact Usage per Internal Artifact (Top)

Internal artifacts ranked by the rate of modules with external dependencies.



### 5.4 External Artifact Usage per Internal Module

Internal modules ranked by the number of distinct external artifacts they depend on.



### 5.5 SCIP Charts



---

## 6. Glossary

| Term | Definition |
|------|-----------|
| **Second-level package** | First two dot-separated segments of a package name (e.g. `org.springframework`). Used to group variant packages under one framework name. |
| **numberOfExternalCallerTypes** | Count of *internal Java types* that directly reference the external package. |
| **numberOfExternalCallerPackages** | Count of *internal Java packages* containing at least one type referencing the external package. |
| **numberOfExternalCallerElements** | Count of *internal TypeScript elements* that import from the external module. |
| **numberOfExternalCallerModules** | Count of *internal TypeScript modules* that import from the external module. |
| **sumNumberOfTypes / sumNumberOfPackages** | Sum across all artifacts of internal types/packages dependent on the external package. Measures total spread. |
| **sumNumberOfUsedExternalDeclarations** | Total distinct external declarations imported from the module across all internal modules. |
| **packagesCallingExternalRate** | Ratio of internal packages with external references to total artifact packages. |
| **typesCallingExternalRate** | Ratio of internal types with external references to total artifact types. |
| **Anti-Corruption Layer (ACL)** | Isolates the internal domain from external library APIs by wrapping them behind an internal interface. |
| **Façade** | Simplified interface hiding external library complexity. Useful when many internal modules call the same external package. |
| **Hexagonal Architecture** | Ports & Adapters style that pushes all external dependencies to the outer ring, preventing them from leaking into the core domain. |
